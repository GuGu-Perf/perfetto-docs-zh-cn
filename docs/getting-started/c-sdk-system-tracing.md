# 使用 C SDK 采集应用与系统 trace

进程内 tracing 只记录来自你自己进程的事件。系统后端通过 UNIX socket 将 C SDK 应用连接到 OS tracing 守护进程（`traced`）。这样，你的 Slice 就与内核调度（ftrace）、CPU 使用率和进程内存计数器处于同一条时间线上。

```mermaid
flowchart LR
    App["Instrumented App (PERFETTO_BACKEND_SYSTEM)"] -- "TrackEvent packets (UNIX socket + shmem)" --> Traced["traced daemon"]
    Probes["traced_probes (ftrace, /proc, /sys)"] -- "OS events" --> Traced
    CLI["perfetto CLI / tracebox"] -- "TraceConfig & readback" --> Traced
    Traced --> File["combined.pftrace"]
```

## 前置条件

- 已完成[使用 C SDK 采集 trace](/docs/getting-started/c-sdk.md)，并准备好 `sdk/perfetto_c.h` 和 `sdk/perfetto_c.cc`。
- Perfetto 系统 tracing 工具（`tracebox`，或在 Linux 上使用 `traced`、`traced_probes` 和 `perfetto`）。Android 9+ 预装了 `traced` 和 `perfetto`。安装选项请参阅[使用 Perfetto 采集 system traces](/docs/getting-started/system-tracing.md)。

## 第 1 步：切换到系统后端

与进程内教程相比，应用代码只有两处变化：

1. 设置 `args.backends = PERFETTO_BACKEND_SYSTEM`。
2. 删除 `PerfettoTracingSession*` 相关代码。tracing 的启动和停止由外部的 `perfetto` CLI（或 `tracebox`）控制。

当没有处于活动状态的 tracing session 时，trace 点只会执行一次 relaxed 原子加载。二进制程序几乎不带开销地继续运行。

创建 `system_app.c`：

```c
#include <signal.h>
#include <stdint.h>
#include <stdio.h>
#include <time.h>

#include "perfetto_c.h"

#define APP_CATEGORIES(C) \
  C(rendering, "rendering", "Rendering events")

PERFETTO_TE_CATEGORIES_DEFINE(APP_CATEGORIES)

static volatile sig_atomic_t keep_running = 1;

static void HandleSig(int sig) {
  (void)sig;
  keep_running = 0;
}

static void SleepMs(long ms) {
  struct timespec ts = {ms / 1000, (ms % 1000) * 1000000L};
  nanosleep(&ts, NULL);
}

static void BusyWork(int iters) {
  volatile uint64_t acc = 0;
  for (int i = 0; i < iters; i++) {
    acc += (uint64_t)i * 2654435761u;
  }
}

int main(void) {
  signal(SIGINT, HandleSig);
  signal(SIGTERM, HandleSig);

  struct PerfettoProducerInitArgs args = PERFETTO_PRODUCER_INIT_ARGS_INIT();
  args.backends = PERFETTO_BACKEND_SYSTEM;
  PerfettoProducerInit(args);
  PerfettoTeInit();
  PERFETTO_TE_REGISTER_CATEGORIES(APP_CATEGORIES);

  uint64_t frame = 0;
  while (keep_running) {
    frame++;
    PERFETTO_TE(rendering, PERFETTO_TE_SLICE_BEGIN("RenderFrame"),
                PERFETTO_TE_ARG_UINT64("frame_id", frame));
    BusyWork(2000000);
    SleepMs(12);
    BusyWork(1000000);
    PERFETTO_TE(rendering, PERFETTO_TE_SLICE_END());
    SleepMs(20);
  }
  return 0;
}
```

TIP: 同样的一行后端切换也适用于 Java（`PerfettoTrace.register(/* isBackendInProcess= */ false)`）和 Rust（`ProducerInitArgsBuilder::new().backends(Backends::SYSTEM)`）。

编译 `system_app.c`：

```bash
clang++ -std=c++17 -O2 -Isdk -c sdk/perfetto_c.cc -o perfetto_c.o
clang -std=gnu11 -Wall -Wextra -O2 -Isdk -c system_app.c -o system_app.o
clang++ system_app.o perfetto_c.o -lpthread -o system_app
```

## 第 2 步：编写组合 trace 配置

创建 `combined.pbtx`。它除了为 `"rendering"` category 启用 `track_event` 之外，还启用系统数据源。

```protobuf
buffers {
  size_kb: 8192
}
data_sources {
  config {
    name: "linux.process_stats"
    process_stats_config {
      scan_all_processes_on_start: true
      proc_stats_poll_ms: 40
    }
  }
}
data_sources {
  config {
    name: "linux.sys_stats"
    sys_stats_config {
      stat_period_ms: 40
      stat_counters: STAT_CPU_TIMES
      meminfo_period_ms: 40
      meminfo_counters: MEMINFO_MEM_TOTAL
      meminfo_counters: MEMINFO_MEM_FREE
      meminfo_counters: MEMINFO_MEM_AVAILABLE
    }
  }
}
# 可选：在 Linux 上需要 root（在 Android 上通过 adb 开箱即用）。
# data_sources {
#   config {
#     name: "linux.ftrace"
#     ftrace_config {
#       ftrace_events: "sched/sched_switch"
#       ftrace_events: "sched/sched_waking"
#     }
#   }
# }
data_sources {
  config {
    name: "track_event"
    track_event_config {
      enabled_categories: "rendering"
    }
  }
}
duration_ms: 2000
```

NOTE: 与 C++ SDK 不同，C、Java 和 Rust SDK 默认会禁用未匹配的 category。请务必在 `track_event_config` 中列出 `enabled_categories`。你也可以将其设置为 `"*"` 来启用所有非 slow、非 debug 的 category，因为省略 `disabled_tags` 时的默认值为 `["slow", "debug"]`。

## 第 3 步：采集组合 trace

<?tabs>

TAB: Linux（本地 traced 或 tracebox）

启动 `traced` 和 `traced_probes`（或让 `tracebox` 托管它们），在另一个终端启动 `./system_app`，然后运行 `perfetto`：

```bash
# 终端 1：启动 tracing 守护进程和系统探针
traced &
traced_probes &

# 终端 2：启动你的插桩应用
./system_app &
APP_PID=$!

# 终端 3：采集 2 秒
perfetto --txt -c combined.pbtx -o combined.pftrace

kill "$APP_PID"
```

如果不想改动默认的系统 socket 路径，可以创建一个临时目录。在启动 `traced`、`traced_probes`、`./system_app` 和 `perfetto` 之前，先在每个终端中导出两个不同的 UNIX socket 路径。在 Linux 上，每个路径要保持在 108 字节以内：

```bash
mkdir -p /tmp/pf_socks
export PERFETTO_PRODUCER_SOCK_NAME=/tmp/pf_socks/producer
export PERFETTO_CONSUMER_SOCK_NAME=/tmp/pf_socks/consumer
```

TAB: Android（adb shell perfetto）

在 Android 9+ 上，`traced` 和 `traced_probes` 已经在运行。推送你的配置并直接采集：

```bash
adb shell perfetto --txt -c - -o /data/misc/perfetto-traces/combined.pftrace < combined.pbtx
adb pull /data/misc/perfetto-traces/combined.pftrace .
```

在 Android 上，或在 Linux 上以 root 身份运行时，取消 `combined.pbtx` 中 `linux.ftrace` 的注释，即可纳入 `sched_switch` 和 `sched_waking`。

</tabs?>

## 第 4 步：在系统 track 旁边检查应用 Slice

打开 `combined.pftrace`（在 [https://ui.perfetto.dev](https://ui.perfetto.dev) 中）。在 `./system_app` 下，你的 `RenderFrame` Slice 直接显示在进程内存计数器（`mem.rss`、`mem.rss.anon`、`mem.rss.file`、`mem.rss.shmem`）上方。它们还与全系统范围的 `CPU` 和 `Memory` 分组并排：

![Perfetto UI 中的系统与应用组合 trace，显示 ./system_app 的 RenderFrame Slice 位于 OS 内存计数器上方](/docs/images/sdk/system-app-combined-ui.png)

当启用 `linux.ftrace` 调度事件时，每个线程都会在你的 Slice track 上方显示一行内核调度状态（`Running`、`Runnable`、`Sleeping`）。你可以看出缓慢的 `RenderFrame` 是在消耗 CPU 还是在等待运行：

![Perfetto UI 中应用 Slice 与内核线程调度状态上下对齐](/docs/images/track-timeline.png)

## 第 5 步：在 SQL 中同时查询应用与系统数据

在单个 `trace_processor_shell` session 中同时检查应用的 `RenderFrame` Slice 与 OS 计数器：

```bash
trace_processor_shell -Q "
SELECT
  p.name AS process_name,
  s.name AS slice_name,
  COUNT(*) AS frames,
  ROUND(AVG(s.dur) / 1e6, 2) AS avg_ms
FROM slice s
JOIN thread_track tt ON s.track_id = tt.id
JOIN thread th ON tt.utid = th.utid
JOIN process p ON th.upid = p.upid
GROUP BY p.name, s.name;
" combined.pftrace
```

示例输出：

```text
process_name  slice_name   frames  avg_ms
./system_app  RenderFrame  13      23.55
```

当启用 `linux.ftrace`（`sched/sched_switch`）时，可以使用 `slices.cpu_time` 模块（`thread_slice_cpu_time`）。它会把 Slice 的墙上时钟持续时间（`s.dur`）与 on-CPU 执行时间（`c.cpu_time`）进行对比：

```sql
INCLUDE PERFETTO MODULE slices.cpu_time;

SELECT
  c.name,
  ROUND(s.dur / 1e6, 2) AS wall_ms,
  ROUND(c.cpu_time / 1e6, 2) AS cpu_ms
FROM thread_slice_cpu_time c
JOIN slice s ON c.id = s.id
WHERE c.name = 'RenderFrame'
ORDER BY s.ts;
```

## 后续步骤

- 在[配置、测试、发布与迁移](/docs/instrumentation/production-and-migration.md#flush-triggers)中配置后台环形缓冲区 trace 与应用内触发器。
- 在[tracing SDK 的工作原理](/docs/instrumentation/sdk-architecture.md#producers-and-backends)中了解 producer socket 与共享内存缓冲区的工作方式。
