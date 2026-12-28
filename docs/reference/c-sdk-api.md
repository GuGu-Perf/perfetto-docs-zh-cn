# C SDK API 与宏参考

NOTE: C SDK 将其运行时隐藏在位于 `include/perfetto/public/abi/` 的 C ABI 之后。我们会尽量避免有意的破坏性变更，但在 27Q1 年底达成完整 ABI 稳定之前，仍可能偶尔出现编译期或 ABI 层面的破坏性变更。

## {#distribution} 分发方式、构建目标与编译标志

### 使用 C SDK 的方式

- 合并发布归档（在 Perfetto 之外使用时推荐）。下载 `perfetto-c-sdk-src.zip`——从最新的 [GitHub release](https://github.com/google/perfetto/releases/latest) 获取，或在代码 checkout 中运行 `tools/gen_amalgamated --sdk c --output sdk/perfetto`，将 `perfetto_c.cc` 加入你的构建，并 `#include "perfetto_c.h"`。
- GN（仓库内）。依赖 `//src/shared_lib:libperfetto_c` 与 `//include/perfetto/public`，并 include `perfetto/public/` 下的头文件。
- Bazel。在根 `BUILD` 文件中依赖 `//:libperfetto_c`（或仅需要头文件时使用 `//:libperfetto_c_headers`）。
- Android Soong。在 `Android.bp` 中依赖 `libperfetto_c`（共享或静态库）。

### 构建与平台标志

- 编译用于构建共享库版 `libperfetto_c` 的目标文件时，定义 `PERFETTO_SDK_SHLIB_IMPLEMENTATION`（在合并版 `perfetto_c.cc` 中定义 `PERFETTO_SDK_SHLIB` 会自动设置它）。在动态链接的调用方上定义 `PERFETTO_SDK_SHLIB`，使 `PERFETTO_SDK_EXPORT` 在 Windows 上展开为 `dllimport`。
- 在 Linux 上，为纯 `.c` 文件传入 `-std=gnu11`（或 `-std=c11 -D_GNU_SOURCE`），使 glibc 的 `<unistd.h>` 为 PerfettoGetThreadId 声明 `syscall()`。
- 在 Windows 上，调用方文件需按 C++17 编译，因为 MSVC 的纯 C 编译缺少 C11 `<stdatomic.h>`。
- 对于可选编解码器，将定义了 `PERFETTO_SDK_ENABLE_ZLIB`、`PERFETTO_SDK_ENABLE_ZSTD` 或 `PERFETTO_SDK_ENABLE_RE2` 的 `perfetto_sdk_config.h` 放到 include 路径上，并链接 `-lz`、`-lzstd` 或 `-lre2`。参见[可选编解码器](/docs/instrumentation/production-and-migration.md#packaging)。

## {#producer} Producer API

头文件：`producer.h`、`abi/producer_abi.h`、`abi/backend_type.h`。

| 符号 | 说明 |
| --- | --- |
| `PERFETTO_BACKEND_IN_PROCESS` / `PERFETTO_BACKEND_SYSTEM` | 后端位标志（`1 << 0` 表示进程内服务，`1 << 1` 表示系统 `traced` daemon）。用按位 OR 组合。 |
| `struct PerfettoProducerInitArgs` | 持有 `backends` 与 `shmem_size_hint_kb`（4 KiB 的整数倍，最大 32 MiB）。用 `PERFETTO_PRODUCER_INIT_ARGS_INIT()` 初始化。 |
| `PerfettoProducerInit` | 接受 `args` 并初始化所请求的后端。之后可以再次调用以添加另一个后端，已初始化的后端保持不变并忽略其参数。 |
| `PerfettoProducerActivateTrigger` | 接受 `(name, ttl_ms)`，在所有已初始化的后端上激活一个命名触发器。对以 NULL 结尾的数组，请配合 `(names, ttl_ms)` 使用 `PerfettoProducerActivateTriggers`。 |
| `PerfettoProducerBackendInitArgs*` | 传递给 `PerfettoProducerInProcessInit` 或 `PerfettoProducerSystemInit` 的底层 ABI 参数（`Create`、`Destroy`、`SetShmemSizeHintKb`、`SetMachineId`）。对已初始化的后端，每次 init 调用都是 no-op，但仍允许之后添加另一个后端。在多机器合并（`trace_all_machines: true`）场景下设置 `machine_id`。 |

<!-- TODO(sashwinbalaji): add support for machine_id directly on struct PerfettoProducerInitArgs in producer.h. -->

## {#categories} 类别

头文件：`te_category_macros.h`、`track_event.h`、`abi/track_event_abi.h`。

| 符号 | 说明 |
| --- | --- |
| `PerfettoTeInit()` | 注册 `track_event` 数据源。幂等且线程安全。在 PerfettoProducerInit 之后调用。 |
| `PERFETTO_TE_CATEGORIES_DECLARE` | 接受 `(MACRO)`。在头文件中为 X-macro 列表 `C(var, "name", "desc"[, "tag1", ...])`（每个类别 0 到 4 个 tag）声明 `extern struct PerfettoTeCategory` 全局变量。 |
| `PERFETTO_TE_CATEGORIES_DEFINE` | 接受 `(MACRO)`。定义类别结构体。放在一个 `.c` 或 `.cc` 翻译单元中。 |
| `PERFETTO_TE_REGISTER_CATEGORIES` | 接受 `(MACRO)`。注册 `MACRO` 中的所有类别，并用 PerfettoTePublishCategories 发布元数据。在 PerfettoTeInit 之后调用一次。 |
| `PERFETTO_TE_UNREGISTER_CATEGORIES` | 接受 `(MACRO)`。注销所有类别并重新发布。需先让所有线程停止在该类别上调用 `PERFETTO_TE`，因为注销会在重置 `cat->enabled` 之前销毁 `cat->impl`。 |
| `PERFETTO_TE_IS_CATEGORY_ENABLED` | 接受 `(CAT)`。relaxed 原子检查。只要有活跃 session 启用了 `CAT`，就返回 `true`。 |
| `PERFETTO_TE_DYNAMIC_CATEGORY` | 在 `PERFETTO_TE` 中作为 `CAT` 传入，与携带运行时类别名称的 `PERFETTO_TE_DYNAMIC_CATEGORY_STRING` 搭配使用。 |
| `PerfettoTeCategoryRegister` / `Unregister` | 手动注册单个类别。之后调用 PerfettoTePublishCategories。 |
| `PerfettoTeCategorySetCallback` | 接受 `(cat, cb, user_arg)`。当匹配的实例启动或停止时，触发 `cb(impl, inst_id, created, global_state_changed, user_arg)`（对已活跃的 session 也会立即触发）。 |

<!-- TODO(sashwinbalaji): add support for exported visibility macros (PERFETTO_TE_CATEGORIES_DECLARE_EXPORTED / DEFINE_EXPORTED), more than 4 tags per category, and a PERFETTO_TE_DISABLE compile-out macro. -->

## {#te-macros} TrackEvent 发射宏

头文件：`te_macros.h`。

### 主宏与事件类型

| 宏 | 说明 |
| --- | --- |
| `PERFETTO_TE(CAT, EVENT_TYPE, ...)` | C11 与 C++17。若 `CAT` 已启用，则发射一个 track event。未启用时跳过对参数的求值。 |
| `PERFETTO_TE_SCOPED(CAT, PERFETTO_TE_SLICE(NAME), ...)` | 仅限 C++17。立即发射 `SLICE_BEGIN`，作用域退出时发射 `SLICE_END`。不要传入 track 相关的附加参数，因为析构函数总是在默认线程 track 上闭合。 |
| `PERFETTO_TE_SLICE_BEGIN(NAME)` | 开始一个名为 `const char* NAME` 的 slice（`PERFETTO_TE_TYPE_SLICE_BEGIN = 1`）。 |
| `PERFETTO_TE_SLICE_END()` | 结束目标 track 上最内层已打开的 slice（`PERFETTO_TE_TYPE_SLICE_END = 2`）。 |
| `PERFETTO_TE_INSTANT(NAME)` | 发射一个零时长的瞬时事件（`PERFETTO_TE_TYPE_INSTANT = 3`）。 |
| `PERFETTO_TE_COUNTER()` | 发射一个 Counter 样本（`PERFETTO_TE_TYPE_COUNTER = 4`）。需与计数器轨道附加参数以及 `INT_COUNTER` 或 `DOUBLE_COUNTER` 搭配。 |
| `PERFETTO_TE_STATE(VALUE)` | 将状态轨道更新为 `const char* VALUE`（`PERFETTO_TE_TYPE_STATE = 5`）。`NULL` 或 `""` 会清除回空闲状态。 |

<!-- TODO(sashwinbalaji): add support for pure-C scoped slices, track-aware PERFETTO_TE_SCOPED, and PERFETTO_TE_SCOPED_FN(__func__) in te_macros.h. -->

### 调试注解与 Counter 数值

| 宏 | 说明 |
| --- | --- |
| `PERFETTO_TE_ARG_BOOL(NAME, VAL)` | 布尔（`bool`）调试注解。 |
| `PERFETTO_TE_ARG_INT64(NAME, VAL)` | 有符号 64 位整数（`int64_t`）调试注解。 |
| `PERFETTO_TE_ARG_UINT64(NAME, VAL)` | 无符号 64 位整数（`uint64_t`）调试注解。 |
| `PERFETTO_TE_ARG_DOUBLE(NAME, VAL)` | 浮点（`double`）调试注解。 |
| `PERFETTO_TE_ARG_STRING(NAME, VAL)` | 以 NUL 结尾的字符串（`const char*`）调试注解。 |
| `PERFETTO_TE_ARG_POINTER(NAME, VAL)` | 指针（`uintptr_t`）调试注解。用 `(uintptr_t)ptr` 转换指针。 |
| `PERFETTO_TE_INT_COUNTER(VAL)` | 供 `PERFETTO_TE_COUNTER()` 使用的有符号 `int64_t` 值。 |
| `PERFETTO_TE_DOUBLE_COUNTER(VAL)` | 供 `PERFETTO_TE_COUNTER()` 使用的浮点 `double` 值。 |

### Track 与嵌套 track

- `PERFETTO_TE_REGISTERED_TRACK(&track)` 使用通过 PerfettoTeNamedTrackRegister、PerfettoTeCounterTrackRegister 或 PerfettoTeStateTrackRegister 注册的 track。
- `PERFETTO_TE_NAMED_TRACK(NAME, ID, PARENT_UUID)` 发射一个内联命名的 slice track（`is_name_static` 为 `false`）。
- `PERFETTO_TE_COUNTER_TRACK(NAME, PARENT_UUID)` 发射一个带默认 CounterDescriptor 的内联计数器轨道。
- `PERFETTO_TE_STATE_TRACK(NAME, PARENT_UUID)` 发射一个带默认 StateDescriptor 的内联状态轨道。
- `PERFETTO_TE_PROTO_TRACK(UUID, ...)` 发射一个用 TrackDescriptor 的 `PERFETTO_TE_PROTO_FIELD_*` 字段描述的内联自定义 track。
- `PERFETTO_TE_NESTED_TRACKS(...)` 定义一个由 `PERFETTO_TE_NESTED_TRACK_*` 项构成的层级，从最外层父项到最内层目标。链从全局根 `uuid = 0` 开始，因此除非你想要一个跨进程共享的全局 track，否则应把 `PROCESS`、`THREAD` 或 `REGISTERED` 放在最前面：
  - `PERFETTO_TE_NESTED_TRACK_PROCESS()` / `_THREAD()` 将链根植于进程或当前线程（必须放在最前面）。
  - `PERFETTO_TE_NESTED_TRACK_REGISTERED(&track)` 在嵌套链中插入一个已注册的 track。
  - `PERFETTO_TE_NESTED_TRACK_NAMED(NAME, ID)` 添加一个命名的 track 层级。
  - `PERFETTO_TE_NESTED_TRACK_NAMED_ORDERED(NAME, ID, RANK, ORDERING)` 添加一个带 `sibling_order_rank` 与 `PERFETTO_TE_HL_CHILD_ORDERING_*`（`UNKNOWN`、`LEXICOGRAPHIC`、`CHRONOLOGICAL`、`EXPLICIT`）的命名层级。
  - `PERFETTO_TE_NESTED_TRACK_NAMED_MERGED(NAME, ID, BEHAVIOR, KEY_STR, KEY_INT)` 添加一个带 `PERFETTO_TE_HL_SIBLING_MERGE_BEHAVIOR_*`（`UNSPECIFIED`、`BY_TRACK_NAME`、`NONE`、`BY_SIBLING_MERGE_KEY`）与合并键的命名层级。
  - `PERFETTO_TE_NESTED_TRACK_COUNTER(NAME)` 添加一个嵌套的计数器轨道层级。在其前面放上 `PERFETTO_TE_NESTED_TRACK_PROCESS()` 或 `_THREAD()`，使 Counter 不会跨进程全局合并。
  - `PERFETTO_TE_NESTED_TRACK_PROTO(ID, ...)` 添加一个由任意 TrackDescriptor proto 字段描述的嵌套 track 层级。

<!-- TODO(sashwinbalaji): add support for PERFETTO_TE_NESTED_TRACK_STATE(NAME) and PERFETTO_TE_NESTED_TRACK_NAMED_EX (combining ordering and merging) in te_macros.h. -->

### Flow、关联 ID、时间戳、控制与 proto 字段

| 宏 | 说明 |
| --- | --- |
| `PERFETTO_TE_FLOW` | 接受 `(flow)`。启动或延续一个因果 flow（`struct PerfettoTeFlow`）。 |
| `PERFETTO_TE_TERMINATING_FLOW` | 接受 `(flow)`。终止一个因果 flow，使其 ID 可以复用。 |
| `PERFETTO_TE_CORRELATION_ID` | 接受 `(uint64_val)`。设置 `TrackEvent.correlation_id`（在 SQL 中格式化为 `tp:#<uint64>`）。 |
| `PERFETTO_TE_CORRELATION_ID_STR` | 接受 `(cstr_val)`。设置 `TrackEvent.correlation_id_str`。 |
| `PERFETTO_TE_TIMESTAMP` | 接受 `(ts)`。用 `struct PerfettoTeTimestamp` 覆盖事件时间戳。 |
| `PERFETTO_TE_FLUSH()` | 立即刷新当前线程的共享内存 chunk。 |
| `PERFETTO_TE_NO_INTERN()` | 将事件名内联发射，不插入 InternMap。 |
| `PERFETTO_TE_DYNAMIC_CATEGORY_STRING` | 接受 `(name)`。为 `PERFETTO_TE_DYNAMIC_CATEGORY` 提供运行时类别名。 |
| `PERFETTO_TE_PROTO_FIELDS(...)` | 使用 `PERFETTO_TE_PROTO_FIELD_CSTR`、`BYTES`、`VARINT`、`ZIGZAG`、`FIXED32`、`FIXED64`、`FLOAT`、`DOUBLE` 与 `NESTED` 追加类型化的 TrackEvent 字段。 |

<!-- TODO(sashwinbalaji): add support for PERFETTO_TE_PROTO_FIELD_CSTR_INTERNED in te_macros.h (ABI enum PERFETTO_TE_HL_PROTO_TYPE_CSTR_INTERNED already exists). -->

### 实验性 raw-proto 发射 ABI

头文件：`abi/track_event_abi.h`、`abi/track_event_hl_abi.h`。Java SDK 等语言绑定使用这些实验性（非 ABI 稳定）入口点，将预序列化的 TrackEvent protobuf 字节直接传入 `libperfetto_c`。

| 符号 | 说明 |
| --- | --- |
| `PerfettoTeCategoryImplGetEventFormats(cat)` | 返回 `cat` 当前生效的 `PERFETTO_TE_EVENT_FORMAT_*` 位掩码；类别被禁用或为 `NULL` 时返回 `0`。 |
| `PERFETTO_TE_HL_MAX_RAW_PROTO_EVENT_SIZE` | 对 `raw_proto_fields_size + name_size` 施加 `1024u * 1024u`（1 MiB）上限。 |
| `PerfettoTeHlEmitWithFormatsImpl(...)` | 带校验的多格式发射路径：检查输入，并以一个共享时间戳写入活跃 session。 |
| `PerfettoTeHlEmitRawProtoImpl(...)` | 面向可信 raw-proto 调用方的快速路径。跳过 release 校验，不支持自定义时间戳、flush 或动态类别。 |

## {#tracks-flows-time} Track 注册、flow 与时间戳

头文件：`track_event.h`。已注册 track 相关函数接受一个用 `*ParamsDefault()` 初始化的参数结构体（零初始化与默认值等价）：

- `struct PerfettoTeTrackParams`（`PerfettoTeTrackParamsDefault()`）持有 `is_name_static`、`description`、`sibling_order_rank`、`child_ordering`、`sibling_merge_behavior`、`sibling_merge_key_str` 与 `sibling_merge_key_int`。
- `struct PerfettoTeNamedTrackParams` 与 `struct PerfettoTeStateTrackParams` 内嵌 `struct PerfettoTeTrackParams track`。
- `struct PerfettoTeCounterTrackParams` 内嵌 `struct PerfettoTeTrackParams track`，另有 `type`（BuiltinCounterType）、`categories` / `num_categories`、`unit`（CounterDescriptor_Unit）、`unit_name`、`unit_multiplier`、`is_incremental` 与 `y_axis_share_key`。

| 函数 | 签名 |
| --- | --- |
| `PerfettoTeGlobalTrackUuid` / `ProcessTrackUuid` / `ThreadTrackUuid` | `uint64_t ...(void)` |
| `PerfettoTeNamedTrackUuid` | `uint64_t ...(const char* name, uint64_t id, uint64_t parent_uuid)` |
| `PerfettoTeCounterTrackUuid` / `StateTrackUuid` | `uint64_t ...(const char* name, uint64_t parent_uuid)` |
| `PerfettoTeNamedTrackRegister` | `void ...(struct PerfettoTeRegisteredTrack* t, const char* name, uint64_t id, uint64_t parent_uuid, struct PerfettoTeNamedTrackParams params)` |
| `PerfettoTeCounterTrackRegister` | `void ...(struct PerfettoTeRegisteredTrack* t, const char* name, uint64_t parent_uuid, struct PerfettoTeCounterTrackParams params)` |
| `PerfettoTeStateTrackRegister` | `void ...(struct PerfettoTeRegisteredTrack* t, const char* name, uint64_t parent_uuid, struct PerfettoTeStateTrackParams params)` |
| `PerfettoTeRegisteredTrackUnregister` | `void ...(struct PerfettoTeRegisteredTrack* t)`（释放描述符缓冲区） |
| `PerfettoTeGlobalFlow` / `ProcessScopedFlow` | `struct PerfettoTeFlow ...(uint64_t id)` |
| `PerfettoTeNamedGlobalFlow` / `NamedProcessScopedFlow` | `struct PerfettoTeFlow ...(uint64_t id, const char* named_scope)` |
| `PerfettoTeGetTimestamp` | `struct PerfettoTeTimestamp PerfettoTeGetTimestamp(void)` |

`enum PerfettoTeTimestampType` 中的时钟 ID：`MONOTONIC`（3）、`BOOT`（6）、`INCREMENTAL`（64）、`ABSOLUTE`（65）。

## {#data-source} 自定义数据源 API

头文件：`data_source.h`、`abi/data_source_abi.h`。声明 `static struct PerfettoDs my_ds = PERFETTO_DS_INIT();`，填写 `struct PerfettoDsParams params = PerfettoDsParamsDefault();`，再用 `PerfettoDsRegister(&my_ds, "name", params)` 注册。

| `PerfettoDsParams` 字段 | 说明（除特别说明外默认为 `NULL` / `0`） |
| --- | --- |
| `on_setup_cb` | `void* (*)(ds, inst_id, ds_config, ds_config_size, user_arg, args)` |
| `on_start_cb` | `void (*)(ds, inst_id, user_arg, inst_ctx, args)` |
| `on_stop_cb` | `void (*)(ds, inst_id, user_arg, inst_ctx, args)`（异步停止需调用 PerfettoDsOnStopArgsPostpone 与 PerfettoDsStopDone） |
| `on_destroy_cb` | `void (*)(ds, user_arg, inst_ctx)`（没有 `inst_id` 参数） |
| `on_flush_cb` | `void (*)(ds, inst_id, user_arg, inst_ctx, args)`（支持 Postpone/FlushDone、GetReason、GetCloneTarget） |
| `will_clear_incremental_state_cb` | `void (*)(ds, inst_id, user_arg, inst_ctx, args)` |
| `on_create_tls_cb` / `on_delete_tls_cb` | 每线程自定义状态，通过 PerfettoDsGetCustomTls 访问 |
| `on_create_incr_cb` / `on_delete_incr_cb` / `on_clear_incr_cb` | 每线程增量状态，通过 PerfettoDsGetIncrementalState 访问 |
| `user_arg` | 传给每个回调的不透明指针 |
| `buffer_exhausted_policy` | 默认 `DROP`（0）。还有 `STALL_AND_ABORT`（1）与 `STALL_AND_DROP`（2）。设置 `buffer_exhausted_policy_configurable = true` 可让 DataSourceConfig 覆盖它。 |
| `will_notify_on_stop` | 默认 `true`。声明支持 NotifyDataSourceStopped 确认。 |
| `protovm_program` / `protovm_program_size` | 附加到描述符的可选 ProtoVM 字节码。 |

Tracing 循环辅助工具：`PERFETTO_DS_TRACE(ds, ctx)`、`PERFETTO_DS_TRACE_BREAK(ds, ctx)`、`PerfettoDsTracerPacketBegin`、`PerfettoDsTracerPacketEnd`、`PerfettoDsTracerFlush`、`PerfettoDsTracerGetDropCount`、`PerfettoDsImplGetInstanceLocked` / `ReleaseInstanceLocked`、`PerfettoDsGetDefaultClockId` 与 `PerfettoDsGetTimestamp`。

## {#tracing-session} Tracing session API

头文件：`tracing_session.h`、`abi/tracing_session_abi.h`。

| 函数 | 签名 |
| --- | --- |
| `PerfettoTracingSessionCreate` | `struct PerfettoTracingSessionImpl* ...(PerfettoBackendTypes backend)` |
| `PerfettoTracingSessionSetup` | `void ...(session, void* cfg_begin, size_t cfg_len)` |
| `PerfettoTracingSessionSetStopCb` | `void ...(session, PerfettoTracingSessionStopCb cb, void* user_arg)` |
| `PerfettoTracingSessionStartAsync` / `StartBlocking` | `void ...(session)` |
| `PerfettoTracingSessionStopAsync` / `StopBlocking` | `void ...(session)` |
| `PerfettoTracingSessionFlushAsync` | `void ...(session, uint32_t timeout_ms, PerfettoTracingSessionFlushCb cb, void* user_arg)` |
| `PerfettoTracingSessionFlushBlocking` | `bool ...(session, uint32_t timeout_ms)` |
| `PerfettoTracingSessionReadTraceBlocking` | `void ...(session, PerfettoTracingSessionReadCb cb, void* user_arg)` |
| `PerfettoTracingSessionDestroy` | `void ...(session)` |

<!-- TODO(sashwinbalaji): add support for streaming in-process traces directly to an OS file descriptor in tracing_session_abi.h. -->

## {#ll-api} 底层 TrackEvent API

头文件：`track_event.h`、`abi/track_event_ll_abi.h`。

- 迭代：PerfettoTeLlBeginSlowPath、PerfettoTeLlNext、PerfettoTeLlBreak、PerfettoTeLlDynCatEnabled。
- 写入 packet：PerfettoTeLlPacketBegin、PerfettoTeLlPacketEnd、PerfettoTeLlFlushPacket、PerfettoTeLlWriteTimestamp。
- Interning：PerfettoTeLlTrackSeen、PerfettoTeLlIntern、PerfettoTeLlInternContextInit / StartIfNeeded / Destroy、PerfettoTeLlInternRegisteredCat、PerfettoTeLlInternEventName、PerfettoTeLlInternDbgArgName、PerfettoTeLlWriteRegisteredCat、PerfettoTeLlWriteDynamicCat、PerfettoTeLlWriteEventName、PerfettoTeLlWriteInternedEventName。

## {#protozero} ProtoZero C、heap buffer 与捆绑的 .pzc.h 头文件

实用头文件包括 `abi/heap_buffer.h`（PerfettoHeapBufferCreate、CopyInto、Destroy）、`pb_msg.h`、`pb_msg_writer.h` 与 `pb_decoder.h`（PerfettoPbDecoderParseField）。其他辅助头文件包括 `pb_packed.h`、`pb_utils.h`、`pb_macros.h`、`thread_utils.h`（PerfettoGetThreadId）、`fnv1a.h`（PerfettoFnv1a）与 `compiler.h`。

`include/perfetto/public/protos/` 下有 20 个生成的 `.pzc.h` proto 头文件。其中 19 个列在 `include/perfetto/public/protos/BUILD.gn` 中，并自动嵌入合并版 `perfetto_c.h`（`trace/clock_snapshot.pzc.h` 目前仅在仓库内）：

- `common/`：`builtin_clock.pzc.h`、`data_source_descriptor.pzc.h`、`semantic_type.pzc.h`。
- `config/`：`data_source_config.pzc.h`、`trace_config.pzc.h`、`protovm/protovm_config.pzc.h`、`track_event/track_event_config.pzc.h`。
- `trace/`：`trace.pzc.h`、`trace_packet.pzc.h`、`test_event.pzc.h`、`trigger.pzc.h`、`interned_data/interned_data.pzc.h`、`profiling/inline_callstack.pzc.h`，以及仅在仓库内的 `clock_snapshot.pzc.h`。
- `trace/track_event/`：`counter_descriptor.pzc.h`、`debug_annotation.pzc.h`、`state_descriptor.pzc.h`、`track_descriptor.pzc.h`、`track_dimension.pzc.h`、`track_event.pzc.h`。

<!-- TODO(sashwinbalaji): add trace/clock_snapshot.pzc.h to include/perfetto/public/protos/BUILD.gn so it is embedded in amalgamated perfetto_c.h. -->
