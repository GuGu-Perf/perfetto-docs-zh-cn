# TrackEvent 配置与 SQL schema 参考

## {#matching-rules} 类别与 tag 匹配规则

当一个 tracing session 以 `track_event` 启动时，C、Java 与 Rust（`src/shared_lib/track_event/category_utils.cc`）会按以下顺序依据 `TrackEventConfig` 检查类别（首个匹配生效）：

1. 在 `enabled_categories` 中精确匹配 -> **启用**
2. 在 `enabled_tags` 中精确匹配 -> **启用**
3. 在 `disabled_categories` 中精确匹配 -> **禁用**
4. 在 `disabled_tags` 中精确匹配（空列表默认为 `["slow", "debug"]`）-> **禁用**
5. 在 `enabled_categories` 中模式匹配 -> **启用**
6. 在 `enabled_tags` 中模式匹配 -> **启用**
7. 在 `disabled_categories` 中模式匹配 -> **禁用**
8. 在 `disabled_tags` 中模式匹配（空列表默认为 `["slow", "debug"]`）-> **禁用**

WARNING: `NameMatchesPattern()` 只检查**第一个 `'*'`** 之前的前缀，并忽略其后的所有内容。形如 `"net.*"` 的尾部通配符按预期工作，而 `"*net*"` 会匹配每个类别（与 `"*"` 相同），`"a.*.b"` 的行为则等同于 `"a.*"`。请避免在类别和 tag 中使用前置或位于字符串中间的 `'*'` 模式。

若 8 条规则都不匹配，C/Java/Rust 与 C++ SDK 的回退与轮次行为并不相同：

| 行为 | C / Java / Rust 与 C++ SDK 的差异 |
| --- | --- |
| 未匹配类别的默认行为 | 在 C、Java 和 Rust 中**禁用**。在 C++ SDK 中**启用**。 |
| 默认 `disabled_tags` | 在 C、Java 和 Rust 中，空的 `disabled_tags` 默认为 `["slow", "debug"]`。在 C++ SDK 中，空的 `disabled_tags` 与 `enabled_tags` 给出相同的默认值。 |
| 通配符模式语法 | C、Java 和 Rust 仅使用第一个 `*` 之前的前缀（其后的字符被忽略）。C++ SDK 的 debug 构建会用 `PERFETTO_DCHECK` 检查 `*` 是否位于末尾，release 构建则忽略其后的字符。 |
| 轮次结构与优先级 | C、Java 和 Rust 跑 2 轮（`exact`，然后是包含 `"*"` 的 `pattern`），且先检查 `enabled_tags` 再检查 `disabled_*`。C++ SDK 跑 3 轮（`exact`、前缀 `pattern`、全局 `"*"`），且先检查 `disabled_*` 再检查 `enabled_tags`。 |

TIP: 要让各 SDK 行为一致，请显式设置 `enabled_categories` 与 `disabled_categories: "*"`。如果需要 `"slow"` 或 `"debug"` 类别，还应列出 `enabled_tags`。

## {#config-fields} TrackEventConfig 字段支持

字段定义见
[`protos/perfetto/config/track_event/track_event_config.proto`](/protos/perfetto/config/track_event/track_event_config.proto)：

| 字段 | 支持情况与说明 |
| --- | --- |
| `enabled_categories` (`repeated string`) | 所有 SDK 均支持（仅第一个 `*` 之前的前缀）。要启用的类别。 |
| `disabled_categories` (`repeated string`) | 所有 SDK 均支持（仅第一个 `*` 之前的前缀）。要禁用的类别。 |
| `enabled_tags` (`repeated string`) | 所有 SDK 均支持（仅第一个 `*` 之前的前缀）。要启用的类别 tag。 |
| `disabled_tags` (`repeated string`) | 所有 SDK 均支持（仅第一个 `*` 之前的前缀）。空列表默认为 `["slow", "debug"]`。 |
| `disable_incremental_timestamps` (`bool`) | 所有 SDK 均支持。在每个 packet 上发射完整时间戳而非增量。 |
| `timestamp_unit_multiplier` (`uint64`) | 所有 SDK 均支持。缩放 packet 时间戳（默认 1 = 纳秒）。 |
| `experimental_raw_proto_events` (`bool`) | 仅 Java SDK（v60+）。选择 Java 侧的预编码 proto 发射（正在成为 Java 默认传输格式）。 |
| `filter_debug_annotations` (`bool`) | 目前仅 C++ SDK（在 C、Java 和 Rust 中被**忽略**）。C SDK 的对等支持即将推出。 |
| `filter_dynamic_event_names` (`bool`) | 目前仅 C++ SDK（在 C、Java 和 Rust 中被**忽略**）。C SDK 的对等支持即将推出。 |
| `enable_thread_time_sampling` (`bool`) | 仅 C++ SDK（在 C、Java 和 Rust 中被**忽略**）。按 slice 的线程 CPU 时间采样。 |
| `thread_time_subsampling_ns` (`uint64`) | 仅 C++ SDK（在 C、Java 和 Rust 中被**忽略**）。线程时间的子采样阈值。 |

WARNING: 在 C、Java 或 Rust 中，暂不要依赖 `filter_debug_annotations` 或 `filter_dynamic_event_names` 做 trace 脱敏。这些字段目前会被忽略，C SDK 支持计划在未来几个月内推出。

<!-- TODO(sashwinbalaji): add support for filter_debug_annotations, filter_dynamic_event_names, and enable_thread_time_sampling in src/shared_lib/track_event/. -->

## {#ftrace-interop} ATrace 互操作（FtraceConfig）

将 Android 组件从 ATrace 迁移到 Perfetto C 或 Java SDK 时，请在 `FtraceConfig` 中把 `atrace_categories_prefer_sdk` 与 `atrace_categories` 一起设置，并在 `track_event_config` 中启用匹配的类别。`traced_probes` 仍会启用所有请求的 `atrace_categories`，因此未迁移的进程可以继续工作。当每个活跃 session 都在 `atrace_categories_prefer_sdk` 中列出某个类别时，`FtraceConfigMuxer` 会运行 `atrace --prefer_sdk <categories>`。于是双重插桩的进程会抑制 ATrace 写入，改通过 `track_event` 发射。如果有并发的 session 在未选择加入的情况下请求了该类别，muxer 会把它从 `--prefer_sdk` 中去掉，使双重插桩的进程回退到 ATrace：

```protobuf
data_sources {
  config {
    name: "linux.ftrace"
    ftrace_config {
      atrace_categories: "gfx"
      atrace_categories_prefer_sdk: "gfx"
    }
  }
}
```

## {#sql-schema} Trace Processor SQL schema 映射

Trace Processor 会把来自所有 SDK 的 `TrackEvent` packet 导入相同的表和视图：

| SDK 原语 | 表 / 视图与关键列 |
| --- | --- |
| Slice（`SLICE_BEGIN` / `END`、作用域式） | `slice`（`id`、`ts`、`dur`、`track_id`、`category`、`name`、`depth`、`parent_id`、`arg_set_id`）。在 `slice.track_id = track.id` 上 join `track`（或 `thread_track` -> `thread` -> `process`）。 |
| 瞬时事件（`INSTANT`） | `dur = 0` 的 `slice`。 |
| 调试注解（`ARG_*`、`addArg`） | `args`（`arg_set_id`、`key`、`int_value`、`real_value`、`string_value`、`display_value`）。键带有 `debug.` 前缀（例如 `EXTRACT_ARG(s.arg_set_id, 'debug.frame_id')`）。 |
| 类型化 proto 扩展字段 | 描述符加载后，`args` 会带有 `<message>.<field>` 键。参见 [TrackEvent 扩展](/docs/instrumentation/extensions.md)。 |
| 源码位置 | `args` 的键为 `source_location.file_name`、`source_location.function_name`、`source_location.line_number`。 |
| Counter 样本（`COUNTER`） | `counter`（`ts`、`track_id`、`value`、`arg_set_id`）与 `counter_track`（`id`、`name`、`unit`、`description`）join。`unit_multiplier` 缩放在导入时应用。 |
| State track（`STATE`） | `state`（`id`、`ts`、`dur`、`track_id`、`category`、`value`、`arg_set_id`）与 `track`（或 `state_track`）join。连续相同的状态会合并（连同其 args），`NULL` 或 `""` 会结束当前活跃状态。 |
| 因果 flow（`FLOW` / `TERMINATING_FLOW`） | `flow`（`id`、`slice_out`、`slice_in`、`arg_set_id`）。join `slice s_out ON f.slice_out = s_out.id` 与 `slice s_in ON f.slice_in = s_in.id`。 |
| 关联 ID | `args` 中键为 `'correlation_id'`。整数 ID 格式化为 `'tp:#<uint64>'`，字符串 ID 原样存储。 |
| 内联/加权调用栈 | `__intrinsic_track_event_callstacks`（`slice_id`、`track_id`、`callsite_id`、`end_callsite_id`、`weight`）与 `slice`、`stack_profile_callsite`、`stack_profile_frame` join。 |

### 常用验证查询

```sql
-- 1. 按 category 和 name 汇总 slice
SELECT
  category,
  name,
  COUNT(*) AS calls,
  ROUND(AVG(dur) / 1e6, 2) AS avg_ms,
  ROUND(MAX(dur) / 1e6, 2) AS max_ms
FROM slice
GROUP BY category, name
ORDER BY avg_ms DESC;

-- 2. 带单位的 Counter 统计
SELECT
  t.name,
  t.unit,
  COUNT(*) AS samples,
  MIN(c.value) AS min_val,
  MAX(c.value) AS max_val
FROM counter c
JOIN counter_track t ON c.track_id = t.id
GROUP BY t.id;

-- 3. State track 状态变迁
SELECT
  t.name AS track_name,
  s.value AS state_val,
  ROUND(s.dur / 1e6, 2) AS dur_ms
FROM state s
JOIN track t ON s.track_id = t.id
WHERE s.value != ''
ORDER BY s.ts;

-- 4. 因果 flow 边
SELECT
  s_out.name AS from_slice,
  s_in.name AS to_slice
FROM flow f
JOIN slice s_out ON f.slice_out = s_out.id
JOIN slice s_in ON f.slice_in = s_in.id;
```
