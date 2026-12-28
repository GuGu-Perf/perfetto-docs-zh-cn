# 使用 C SDK 采集 trace

在本教程中，你将使用双文件 amalgamated 版的 Perfetto C SDK 构建一个小型 C 程序。该程序对一个模拟的 3 帧游戏循环进行插桩。完成后，你会得到一个 `.pftrace` 文件，其中包含 Slice、debug 参数、计数器、状态轨道和跨线程 flow：

![Perfetto UI 中的 C SDK trace，展示游戏循环 track](/docs/images/sdk/c-sdk-tutorial-ui.png)

## 前置条件

- 一个 C11 编译器（`clang` 或 `gcc`）和一个 C++17 编译器（`clang++` 或 `g++`），用于编译 `perfetto_c.cc`
- CMake 3.16 或更高版本（可选，直接使用编译器命令也可以）
- Linux 或 macOS（在 Windows 上，由于 MSVC 缺少 C11 atomics，需要将 C 代码按 C++17 编译）

## 第 1 步：获取 amalgamated C SDK

下载 `perfetto-c-sdk-src.zip`，来源为最新的 [Perfetto GitHub release](https://github.com/google/perfetto/releases/latest)。将其解压到新项目目录内的 `sdk/` 文件夹中。

TIP: 如果你从 Perfetto git checkout 构建，可以运行 `tools/gen_amalgamated --sdk c --output sdk/perfetto` 生成同样的两个文件。

你的项目目录必须包含：

```text
c-sdk-example/
├── sdk/
│   ├── perfetto_c.h
│   └── perfetto_c.cc
└── game_loop.c
```

`perfetto_c.h` 提供公开的 C API、宏，以及生成的配置和 trace proto 辅助工具。`perfetto_c.cc` 是一个自包含的 C++17 实现。它会被编译成静态库，在 POSIX 系统上只依赖 pthreads。

## 第 2 步：声明 category、初始化 Perfetto 并注册 track

新建一个 `game_loop.c` 文件并包含 `perfetto_c.h`。使用 X-macro 列表声明你的 tracing category。`InitTracing` 会初始化进程内后端，同时注册 `Framerate` 计数器轨道（单位 `"fps"`）和 `GameState` 状态轨道。

```c
#include <pthread.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#include "perfetto_c.h"

// 使用 X-macro 列表声明 tracing category。
// 格式：C(variable_name, "category_name", "description"[, "tag1", ...])
#define GAME_CATEGORIES(C)                            \
  C(rendering, "rendering", "Frame rendering events") \
  C(physics, "physics", "Physics simulation", "sim")

PERFETTO_TE_CATEGORIES_DEFINE(GAME_CATEGORIES)

static struct PerfettoTeRegisteredTrack framerate_track;
static struct PerfettoTeRegisteredTrack game_state_track;

static void InitTracing(void) {
  struct PerfettoProducerInitArgs init_args = PERFETTO_PRODUCER_INIT_ARGS_INIT();
  init_args.backends = PERFETTO_BACKEND_IN_PROCESS;
  PerfettoProducerInit(init_args);
  PerfettoTeInit();
  PERFETTO_TE_REGISTER_CATEGORIES(GAME_CATEGORIES);

  struct PerfettoTeCounterTrackParams fps_params =
      PerfettoTeCounterTrackParamsDefault();
  fps_params.track.is_name_static = true;
  fps_params.unit_name = "fps";
  PerfettoTeCounterTrackRegister(&framerate_track, "Framerate",
                                 PerfettoTeProcessTrackUuid(), fps_params);

  struct PerfettoTeStateTrackParams state_params =
      PerfettoTeStateTrackParamsDefault();
  state_params.track.is_name_static = true;
  PerfettoTeStateTrackRegister(&game_state_track, "GameState",
                               PerfettoTeProcessTrackUuid(), state_params);
}
```

## 第 3 步：发出 Slice、debug 参数、计数器和 flow

将插桩后的游戏函数追加到 `game_loop.c` 中。`DrawPlayer` 会记录一个带有类型化 debug 参数的嵌套 Slice。`PhysicsWorker` 在工作线程上启动一个跨线程 flow。`DrawGame` 在主线程上终止该 flow，并绘制一个 `Framerate` 计数器采样值。

```c
static void SleepMs(long ms) {
  struct timespec ts = {ms / 1000, (ms % 1000) * 1000000L};
  nanosleep(&ts, NULL);
}

static void DrawPlayer(uint64_t player_number, const char* name) {
  PERFETTO_TE(rendering, PERFETTO_TE_SLICE_BEGIN("DrawPlayer"),
              PERFETTO_TE_ARG_UINT64("player_number", player_number),
              PERFETTO_TE_ARG_STRING("player_name", name));
  SleepMs(3);
  PERFETTO_TE(rendering, PERFETTO_TE_SLICE_END());
}

struct PhysicsJob {
  uint64_t frame_id;
  uint64_t flow_id;
};

static void* PhysicsWorker(void* arg) {
  struct PhysicsJob* job = (struct PhysicsJob*)arg;
  PERFETTO_TE(physics, PERFETTO_TE_SLICE_BEGIN("UpdatePhysics"),
              PERFETTO_TE_ARG_UINT64("frame_id", job->frame_id),
              PERFETTO_TE_FLOW(PerfettoTeProcessScopedFlow(job->flow_id)));
  SleepMs(5);
  PERFETTO_TE(physics, PERFETTO_TE_SLICE_END());
  return NULL;
}

static void DrawGame(uint64_t frame_id, uint64_t flow_id, double fps) {
  PERFETTO_TE(
      rendering, PERFETTO_TE_SLICE_BEGIN("DrawGame"),
      PERFETTO_TE_ARG_UINT64("frame_id", frame_id),
      PERFETTO_TE_TERMINATING_FLOW(PerfettoTeProcessScopedFlow(flow_id)));
  DrawPlayer(1, "Alice");
  DrawPlayer(2, "Bob");
  PERFETTO_TE(rendering, PERFETTO_TE_COUNTER(),
              PERFETTO_TE_REGISTERED_TRACK(&framerate_track),
              PERFETTO_TE_DOUBLE_COUNTER(fps));
  PERFETTO_TE(rendering, PERFETTO_TE_SLICE_END());
}
```

TIP: 在 C++17 代码中，你可以把线程 track 上成对出现的 `PERFETTO_TE_SLICE_BEGIN` 和 `PERFETTO_TE_SLICE_END` 调用替换为 `PERFETTO_TE_SCOPED(rendering, PERFETTO_TE_SLICE("DrawPlayer"), ...)`。

## 第 4 步：配置并保存进程内 tracing session

向 `game_loop.c` 追加两个 session 辅助函数。`StartTracingSession` 会编码一个带有 1 MiB 缓冲区的 `TraceConfig` protobuf。该配置会启用 `"rendering"` 和 `"physics"`。`StopAndSaveTrace` 会停止 session 并将这些字节写入磁盘。

```c
static void WriteTraceChunk(struct PerfettoTracingSessionImpl* session,
                            const void* data,
                            size_t size,
                            bool has_more,
                            void* user_arg) {
  (void)session;
  (void)has_more;
  FILE* f = (FILE*)user_arg;
  if (size > 0) {
    fwrite(data, 1, size, f);
  }
}

static struct PerfettoTracingSessionImpl* StartTracingSession(void) {
  struct PerfettoPbMsgWriter writer;
  struct PerfettoHeapBuffer* hb = PerfettoHeapBufferCreate(&writer);
  struct perfetto_protos_TraceConfig cfg;
  PerfettoPbMsgInit(&cfg.msg, &writer);
  {
    struct perfetto_protos_TraceConfig_BufferConfig buf;
    perfetto_protos_TraceConfig_begin_buffers(&cfg, &buf);
    perfetto_protos_TraceConfig_BufferConfig_set_size_kb(&buf, 1024);
    perfetto_protos_TraceConfig_end_buffers(&cfg, &buf);
  }
  {
    struct perfetto_protos_TraceConfig_DataSource ds;
    perfetto_protos_TraceConfig_begin_data_sources(&cfg, &ds);
    {
      struct perfetto_protos_DataSourceConfig ds_cfg;
      perfetto_protos_TraceConfig_DataSource_begin_config(&ds, &ds_cfg);
      perfetto_protos_DataSourceConfig_set_cstr_name(&ds_cfg, "track_event");
      {
        struct perfetto_protos_TrackEventConfig te_cfg;
        perfetto_protos_DataSourceConfig_begin_track_event_config(&ds_cfg,
                                                                  &te_cfg);
        perfetto_protos_TrackEventConfig_set_cstr_enabled_categories(
            &te_cfg, "rendering");
        perfetto_protos_TrackEventConfig_set_cstr_enabled_categories(&te_cfg,
                                                                     "physics");
        perfetto_protos_DataSourceConfig_end_track_event_config(&ds_cfg,
                                                                &te_cfg);
      }
      perfetto_protos_TraceConfig_DataSource_end_config(&ds, &ds_cfg);
    }
    perfetto_protos_TraceConfig_end_data_sources(&cfg, &ds);
  }
  size_t cfg_size = PerfettoPbMsgWriterGetWrittenSize(&writer);
  uint8_t* cfg_buf = (uint8_t*)malloc(cfg_size);
  PerfettoHeapBufferCopyInto(hb, &writer, cfg_buf, cfg_size);
  PerfettoHeapBufferDestroy(hb, &writer);

  struct PerfettoTracingSessionImpl* session =
      PerfettoTracingSessionCreate(PERFETTO_BACKEND_IN_PROCESS);
  PerfettoTracingSessionSetup(session, cfg_buf, cfg_size);
  free(cfg_buf);
  PerfettoTracingSessionStartBlocking(session);
  return session;
}

static int StopAndSaveTrace(struct PerfettoTracingSessionImpl* session,
                            const char* out_path) {
  PerfettoTracingSessionStopBlocking(session);
  FILE* f = fopen(out_path, "wb");
  if (!f) {
    perror("fopen");
    PerfettoTracingSessionDestroy(session);
    return 1;
  }
  PerfettoTracingSessionReadTraceBlocking(session, WriteTraceChunk, f);
  long total = ftell(f);
  fclose(f);
  PerfettoTracingSessionDestroy(session);
  printf("Wrote %ld bytes to %s\n", total, out_path);
  return 0;
}
```

## 第 5 步：在 `main()` 中运行游戏循环

用 `main()` 完成 `game_loop.c`。它会在三个模拟帧前后于 `GameState` 上记录 `LOADING`、`RUNNING` 和 `PAUSED` 状态转换。随后它会传入 `NULL` 并配合 `PERFETTO_TE_FLUSH()`，以清除状态轨道并刷新线程缓冲区。最后，它会保存 `example.pftrace` 并注销这些 track。

```c
int main(int argc, char** argv) {
  const char* out_path = argc > 1 ? argv[1] : "example.pftrace";
  InitTracing();
  struct PerfettoTracingSessionImpl* session = StartTracingSession();

  PERFETTO_TE(rendering, PERFETTO_TE_STATE("LOADING"),
              PERFETTO_TE_REGISTERED_TRACK(&game_state_track));
  SleepMs(8);

  PERFETTO_TE(rendering, PERFETTO_TE_STATE("RUNNING"),
              PERFETTO_TE_REGISTERED_TRACK(&game_state_track));
  const double fps_values[3] = {58.5, 60.0, 59.2};
  for (uint64_t frame = 1; frame <= 3; frame++) {
    uint64_t flow_id = 1000 + frame;
    struct PhysicsJob job = {frame, flow_id};
    pthread_t worker;
    pthread_create(&worker, NULL, PhysicsWorker, &job);
    pthread_join(worker, NULL);
    SleepMs(2);
    DrawGame(frame, flow_id, fps_values[frame - 1]);
    SleepMs(4);
  }

  PERFETTO_TE(rendering, PERFETTO_TE_STATE("PAUSED"),
              PERFETTO_TE_REGISTERED_TRACK(&game_state_track));
  SleepMs(6);
  PERFETTO_TE(rendering, PERFETTO_TE_STATE(NULL),
              PERFETTO_TE_REGISTERED_TRACK(&game_state_track),
              PERFETTO_TE_FLUSH());

  int rc = StopAndSaveTrace(session, out_path);
  PerfettoTeRegisteredTrackUnregister(&framerate_track);
  PerfettoTeRegisteredTrackUnregister(&game_state_track);
  return rc;
}
```

## 第 6 步：构建并运行

使用 C++17 编译器编译 `perfetto_c.cc`，使用 C11 编译器编译 `game_loop.c`，然后将它们链接到一起。

NOTE: 在 Linux 上使用 glibc 编译包含 `perfetto_c.h` 的 C 文件时，请传入 `-std=gnu11` 或 `-std=c11 -D_GNU_SOURCE`。此标志会在 `<unistd.h>` 中暴露 `syscall(__NR_gettid)`。

<?tabs>

TAB: 直接使用编译器命令

```bash
clang++ -std=c++17 -O2 -Isdk -c sdk/perfetto_c.cc -o perfetto_c.o
clang -std=gnu11 -Wall -Wextra -O2 -Isdk -c game_loop.c -o game_loop.o
clang++ game_loop.o perfetto_c.o -lpthread -o game_loop
./game_loop example.pftrace
```

TAB: CMake

在 `game_loop.c` 旁边创建 `CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.16)
project(PerfettoCSdkTutorial LANGUAGES C CXX)

find_package(Threads REQUIRED)

add_library(perfetto_c STATIC sdk/perfetto_c.cc)
target_include_directories(perfetto_c PUBLIC sdk)
target_compile_features(perfetto_c PRIVATE cxx_std_17)

add_executable(game_loop game_loop.c)
target_link_libraries(game_loop PRIVATE perfetto_c Threads::Threads)
if(UNIX AND NOT APPLE)
  target_compile_definitions(game_loop PRIVATE _GNU_SOURCE)
endif()
set_target_properties(game_loop PROPERTIES C_STANDARD 11)
```

然后构建并运行：

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/game_loop example.pftrace
```

</tabs?>

当 `./game_loop` 运行结束时，你会看到类似下面的输出：

```text
Wrote 3656 bytes to example.pftrace
```

## 第 7 步：在 Perfetto UI 中探索 trace

在浏览器中打开 [https://ui.perfetto.dev](https://ui.perfetto.dev)，并把 `example.pftrace` 拖到页面上。展开 `./game_loop` 进程组即可看到全部六个 track：

- 主线程 track 包含三个 `DrawGame` Slice，每个 Slice 之中各有两个 `DrawPlayer` Slice。
- 三个工作线程 track 各自在 `DrawGame` 之前运行一个 `UpdatePhysics` Slice。每次 `pthread_create` 调用都会创建一个新线程。
- `Framerate` 计数器轨道（`60 fps`）绘制了三个帧率采样值（`58.5`、`60.0`、`59.2`）。
- `GameState` track 显示 `LOADING`、`RUNNING` 和 `PAUSED`。传入 `NULL` 可将其清除回空闲状态。

点击 `UpdatePhysics` 或 `DrawGame`，可以看到线程之间的红色因果 flow 箭头。点击 `DrawPlayer`，可以在底部详情面板中查看 `debug.player_number` 和 `debug.player_name`：

![Perfetto UI 演练：点击 Slice 与状态轨道](/docs/images/sdk/c-sdk-tutorial-walkthrough.gif)

## 第 8 步：使用 Trace Processor 查询 trace

你可以使用 `trace_processor_shell` 或 Perfetto UI 中的 **Query (SQL)** 页面查询 trace。

查看 Slice 与 debug 注解：

```bash
trace_processor_shell -Q "
SELECT
  s.name,
  s.category,
  ROUND(s.dur / 1e6, 2) AS dur_ms,
  EXTRACT_ARG(s.arg_set_id, 'debug.player_number') AS player_number,
  EXTRACT_ARG(s.arg_set_id, 'debug.player_name') AS player_name
FROM slice s
ORDER BY s.ts;
" example.pftrace
```

运行 `./game_loop` 的示例输出：

```text
name           category   dur_ms  player_number  player_name
UpdatePhysics  physics    5.16    [NULL]         [NULL]
DrawGame       rendering  6.25    [NULL]         [NULL]
DrawPlayer     rendering  3.10    1              Alice
DrawPlayer     rendering  3.11    2              Bob
UpdatePhysics  physics    5.15    [NULL]         [NULL]
DrawGame       rendering  6.23    [NULL]         [NULL]
DrawPlayer     rendering  3.10    1              Alice
DrawPlayer     rendering  3.11    2              Bob
UpdatePhysics  physics    5.13    [NULL]         [NULL]
DrawGame       rendering  6.26    [NULL]         [NULL]
DrawPlayer     rendering  3.10    1              Alice
DrawPlayer     rendering  3.13    2              Bob
```

查询 `Framerate` 计数器轨道、`GameState` 状态轨道以及跨线程 flow：

```sql
-- 计数器值与单位
SELECT t.name, t.unit, c.value
FROM counter c
JOIN counter_track t ON c.track_id = t.id
ORDER BY c.ts;

-- 状态转换与持续时间
SELECT t.name AS track_name, s.value, s.category, ROUND(s.dur / 1e6, 2) AS dur_ms
FROM state s
JOIN track t ON s.track_id = t.id
ORDER BY s.ts;

-- 因果 flow 链接
SELECT s_out.name AS from_slice, s_in.name AS to_slice
FROM flow f
JOIN slice s_out ON f.slice_out = s_out.id
JOIN slice s_in ON f.slice_in = s_in.id;
```

示例输出：

```text
name       unit  value
Framerate  fps   58.500000
Framerate  fps   60.000000
Framerate  fps   59.200000

track_name  value    category   dur_ms
GameState   LOADING  rendering  8.24
GameState   RUNNING  rendering  53.88
GameState   PAUSED   rendering  6.15

from_slice     to_slice
UpdatePhysics  DrawGame
UpdatePhysics  DrawGame
UpdatePhysics  DrawGame
```

## 后续步骤

- 在[使用 C SDK 采集应用与系统 trace](/docs/getting-started/c-sdk-system-tracing.md) 中，将你的应用事件叠加到 OS 计数器和调度数据之上。
- 浏览 [Slice 与注解](/docs/instrumentation/slices-and-annotations.md)、[计数器与状态轨道](/docs/instrumentation/counters-and-states.md)以及[自定义轨道与 flow](/docs/instrumentation/tracks-flows-and-correlation.md) 的复制粘贴配方。
- 在 [C SDK API 与宏参考](/docs/reference/c-sdk-api.md) 中查阅每一个 C 宏和结构体。
