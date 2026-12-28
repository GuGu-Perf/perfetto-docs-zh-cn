# 类型化 protobuf 字段与自定义数据源

从最适合你数据的最简单层级开始：

| 层级 | 适用场景 | Trace Processor 支持 |
| --- | --- | --- |
| `TrackEvent` 上的类型化 proto 字段 | slice/instant 上的结构化字段或 out-of-tree 扩展 | 描述符加载后自动支持（参见 [TrackEvent 扩展](/docs/instrumentation/extensions.md)） |
| 低层 TrackEvent API（`PerfettoTeLl*`） | 自定义 intern 类型或对 track event 的手动数据包布局 | 标准 `track_event` 导入器 |
| 自定义数据源（`PerfettoDs`、Android `DataSource`、Rust `DataSource` 或 C++ `perfetto::DataSource`） | 大批量二进制遥测、状态转储或非时间线 schema | 需要自定义 Trace Processor 解析器或原始 proto 查询 |

## {#typed-proto-fields} 在 TrackEvent 上发出类型化 protobuf 字段

类型化 protobuf 字段直接编码进 `TrackEvent`，没有字符串键 `DebugAnnotation` 的开销。请把你的 schema 定义为 protobuf 扩展（参见[使用自定义 Proto 扩展 TrackEvent](/docs/instrumentation/extensions.md)），然后从 C、Java 或 Rust 发出扩展字段号。

<?tabs>

TAB: C

使用 `PERFETTO_TE_PROTO_FIELDS(...)` 搭配 `PERFETTO_TE_PROTO_FIELD_*` 辅助宏。支持的类型有 `CSTR`、`BYTES`、`VARINT`、`ZIGZAG`、`FIXED32`、`FIXED64`、`FLOAT`、`DOUBLE` 和 `NESTED`：

```c
// Example extension field numbers on perfetto.protos.TrackEvent:
//   9900: optional string request_id
//   9902: optional AcmeRequestMetadata { 1: string endpoint, 2: uint32 priority }
PERFETTO_TE(
    net, PERFETTO_TE_SLICE_BEGIN("HandleRpc"),
    PERFETTO_TE_PROTO_FIELDS(
        PERFETTO_TE_PROTO_FIELD_CSTR(9900, "req-42"),
        PERFETTO_TE_PROTO_FIELD_NESTED(
            9902,
            PERFETTO_TE_PROTO_FIELD_CSTR(1, "/v1/items"),
            PERFETTO_TE_PROTO_FIELD_VARINT(2, 1))));
```

<!-- TODO(sashwinbalaji): add support for PERFETTO_TE_PROTO_FIELD_CSTR_INTERNED in te_macros.h (already implemented in abi/track_event_hl_abi.h). -->

TAB: Java

把类型化字段包在 `.beginProto()` 与 `.endProto()` 之间。子消息请使用 `.beginNested(fieldId)` 和 `.endNested()`。字段 ID 既接受普通的 protobuf 字段号，也接受 Android `ProtoStream` 的 64 位常量（低 32 位承载字段号）。

```java
PerfettoTrace.instant(NET, "HandleRpc")
    .beginProto()
    .addField(9900L, "req-42")
    .beginNested(9902L)
    .addField(1L, "/v1/items")
    .addField(2L, 1L)
    .endNested()
    .endProto()
    .emit();
```

<!-- TODO(sashwinbalaji): add support for float, fixed32, fixed64, sint32, and sint64 proto field writers in PerfettoRawProtoEvent.java. -->

TAB: Rust

把 `TrackEventProtoFields` 传给 `ctx.set_proto_fields(...)`。对 GPU 事件，`perfetto-sdk-protos-gpu` 提供生成的字段号和枚举：

```rust
use perfetto_sdk::track_event::*;

track_event_instant!("net", "HandleRpc", |ctx: &mut EventContext| {
    ctx.set_proto_fields(&TrackEventProtoFields {
        fields: &[
            TrackEventProtoField::Cstr(9900, "req-42"),
            TrackEventProtoField::Nested(
                9902,
                &[
                    TrackEventProtoField::Cstr(1, "/v1/items"),
                    TrackEventProtoField::VarInt(2, 1),
                ],
            ),
        ],
    });
});
```

</tabs?>

## {#custom-ds} 实现自定义数据源

如果你的数据不适合放到 slice 或计数器时间线上，请使用自定义数据源。如果你需要生命周期回调（`OnSetup`、`OnStart`、`OnStop`、`OnFlush`、`OnDestroy`、`WillClearIncrementalState`）或自定义载荷，也应使用它。

<?tabs>

TAB: C

声明一个 `static struct PerfettoDs`，并用 `PerfettoDsParams` 注册生命周期回调。用 `PerfettoPbDecoder` 解码 `DataSourceConfig` 字节，然后在 `PERFETTO_DS_TRACE` 内发出数据包：

```c
#include <stdint.h>
#include <stdlib.h>

#include "perfetto_c.h"

static struct PerfettoDs custom_ds = PERFETTO_DS_INIT();

struct CustomInstState {
  uint32_t sample_rate_hz;
};

static void* OnSetup(struct PerfettoDsImpl* ds,
                     PerfettoDsInstanceIndex inst_id,
                     void* ds_config,
                     size_t ds_config_size,
                     void* user_arg,
                     struct PerfettoDsOnSetupArgs* args) {
  (void)ds; (void)inst_id; (void)user_arg; (void)args;
  struct CustomInstState* st =
      (struct CustomInstState*)calloc(1, sizeof(struct CustomInstState));
  st->sample_rate_hz = 60;

  // Decode DataSourceConfig with the ProtoZero C decoder.
  struct PerfettoPbDecoder dec = {
      (const uint8_t*)ds_config,
      (const uint8_t*)ds_config + ds_config_size,
  };
  while (dec.read_ptr < dec.end_ptr) {
    struct PerfettoPbDecoderField f = PerfettoPbDecoderParseField(&dec);
    if (f.status != PERFETTO_PB_DECODER_OK) break;
    // Inspect f.id and f.wire_type here.
  }
  return st;
}

static void OnDestroy(struct PerfettoDsImpl* ds,
                      void* user_arg,
                      void* inst_ctx) {
  (void)ds; (void)user_arg;
  free(inst_ctx);
}

static void OnStop(struct PerfettoDsImpl* ds,
                   PerfettoDsInstanceIndex inst_id,
                   void* user_arg,
                   void* inst_ctx,
                   struct PerfettoDsOnStopArgs* args) {
  (void)ds; (void)inst_id; (void)user_arg; (void)inst_ctx;
  // Postpone stop until asynchronous cleanup finishes:
  struct PerfettoDsAsyncStopper* stopper = PerfettoDsOnStopArgsPostpone(args);
  // ... finalize work (may run on another thread) ...
  PerfettoDsStopDone(stopper);
}

static void OnFlush(struct PerfettoDsImpl* ds,
                    PerfettoDsInstanceIndex inst_id,
                    void* user_arg,
                    void* inst_ctx,
                    struct PerfettoDsOnFlushArgs* args) {
  (void)ds; (void)inst_id; (void)user_arg; (void)inst_ctx;
  struct PerfettoDsAsyncFlusher* flusher = PerfettoDsOnFlushArgsPostpone(args);
  // ... flush pending state ...
  PerfettoDsFlushDone(flusher);
}

void RegisterCustomDataSource(void) {
  struct PerfettoDsParams params = PerfettoDsParamsDefault();
  params.on_setup_cb = OnSetup;
  params.on_stop_cb = OnStop;
  params.on_flush_cb = OnFlush;
  params.on_destroy_cb = OnDestroy;
  params.buffer_exhausted_policy = PERFETTO_DS_BUFFER_EXHAUSTED_POLICY_DROP;
  PerfettoDsRegister(&custom_ds, "com.example.custom_telemetry", params);
}

void EmitCustomPacket(void) {
  PERFETTO_DS_TRACE(custom_ds, ctx) {
    // Access per-instance state safely under the instance lock.
    struct CustomInstState* st =
        (struct CustomInstState*)PerfettoDsImplGetInstanceLocked(
            custom_ds.impl, ctx.impl.inst_id);
    uint32_t hz = st ? st->sample_rate_hz : 0;
    if (st) {
      PerfettoDsImplReleaseInstanceLocked(custom_ds.impl, ctx.impl.inst_id);
    }

    uint64_t drop_count = PerfettoDsTracerGetDropCount(&ctx);

    struct PerfettoDsRootTracePacket root;
    PerfettoDsTracerPacketBegin(&ctx, &root);
    perfetto_protos_TracePacket_set_timestamp(
        &root.msg, PerfettoTeGetTimestamp().value);
    {
      struct perfetto_protos_TestEvent te;
      perfetto_protos_TracePacket_begin_for_testing(&root.msg, &te);
      perfetto_protos_TestEvent_set_cstr_str(&te, "custom_ds_ok");
      perfetto_protos_TestEvent_set_counter(&te, hz + drop_count);
      perfetto_protos_TracePacket_end_for_testing(&root.msg, &te);
    }
    PerfettoDsTracerPacketEnd(&ctx, &root);

    // If exiting the loop early, ALWAYS use PERFETTO_DS_TRACE_BREAK.
    PERFETTO_DS_TRACE_BREAK(custom_ds, ctx);
  }
}
```

WARNING: 绝不要在 `PERFETTO_DS_TRACE(ds, ctx)` 内使用裸的 C `break` 或 `return`。该循环持有数据源实例的线程本地锁，因此请先用 `PERFETTO_DS_TRACE_BREAK(ds, ctx)` 释放锁再跳出。

TAB: Java（Android 平台）

在 Android 平台代码中，继承 [`android.tracing.perfetto.DataSource`](https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/tracing/perfetto/DataSource.java)（位于 `frameworks/base`，底层通过 JNI 调用 `libperfetto_c`）。producer 只需注册一次。重写 `createInstance(...)` 来解析配置并返回 `DataSourceInstance`，再用 `ProtoOutputStream` 写入 `TracePacket` 字段：

```java
import static android.internal.perfetto.protos.TestEventOuterClass.TestEvent.PAYLOAD;
import static android.internal.perfetto.protos.TestEventOuterClass.TestEvent.TestPayload.SINGLE_INT;
import static android.internal.perfetto.protos.TracePacketOuterClass.TracePacket.FOR_TESTING;

import android.tracing.perfetto.DataSource;
import android.tracing.perfetto.DataSourceInstance;
import android.tracing.perfetto.DataSourceParams;
import android.tracing.perfetto.InitArguments;
import android.tracing.perfetto.Producer;
import android.tracing.perfetto.StartCallbackArguments;
import android.tracing.perfetto.StopCallbackArguments;
import android.util.proto.ProtoInputStream;
import android.util.proto.ProtoOutputStream;

public class CustomDataSource extends DataSource<DataSourceInstance, Void, Void> {
  public CustomDataSource() {
    super("com.example.custom_telemetry");
  }

  @Override
  public DataSourceInstance createInstance(
      ProtoInputStream configStream, int instanceIndex) {
    return new DataSourceInstance(this, instanceIndex) {
      @Override
      protected void onStart(StartCallbackArguments args) {}

      @Override
      protected void onStop(StopCallbackArguments args) {}
    };
  }
}

// Initialize producer and register the data source once:
Producer.init(InitArguments.DEFAULTS);
CustomDataSource ds = new CustomDataSource();
ds.register(DataSourceParams.DEFAULTS);

// Emit packets when active:
ds.trace(ctx -> {
  ProtoOutputStream os = ctx.newTracePacket();
  long forTesting = os.start(FOR_TESTING);
  long payload = os.start(PAYLOAD);
  os.write(SINGLE_INT, 10);
  os.end(payload);
  os.end(forTesting);
});
```

NOTE: `android.tracing.perfetto.DataSource` 目前位于 Android 的 `frameworks/base` 中。它即将迁移到 Perfetto GitHub 仓库并与 `dev.perfetto.sdk` 并列，以便非 Android 的 Java 项目也能使用。

<!-- TODO(sashwinbalaji): migrate android.tracing.perfetto.DataSource from Android frameworks/base into the GitHub Perfetto repository and update this example to the unified package. -->

TAB: Rust

创建一个 `DataSource`，通过 `DataSourceArgsBuilder` 注册回调，并在 `data_source.trace(...)` 内发出数据包：

```rust
use perfetto_sdk::{
    data_source::*,
    protos::trace::{test_event::TestEvent, trace_packet::TracePacket},
};

let mut data_source = DataSource::new();
let ds_args = DataSourceArgsBuilder::new()
    .on_setup(|inst_id, _config, _| {
        println!("OnSetup instance {}", inst_id);
    })
    .on_stop(|_inst_id, args| {
        let stop_guard = args.postpone();
        // Dropping stop_guard signals asynchronous stop completion.
        drop(stop_guard);
    })
    .build();

data_source.register("com.example.custom_telemetry", ds_args)?;

data_source.trace(|ctx: &mut TraceContext| {
    ctx.with_incremental_state(|ctx: &mut TraceContext, state| {
        if state.was_cleared {
            // Re-emit any descriptors or interned tables needed by this sequence.
            state.was_cleared = false;
        }
    });
    ctx.add_packet(|packet: &mut TracePacket| {
        packet
            .set_timestamp(DataSourceTimestamp::now().timestamp())
            .set_for_testing(|te: &mut TestEvent| {
                te.set_str("custom_ds_ok");
            });
    });
});
```

完整可运行的示例程序参见 [/contrib/rust-sdk/perfetto/examples/data_source.rs](/contrib/rust-sdk/perfetto/examples/data_source.rs) 与 [/contrib/rust-sdk/perfetto-protos-gpu/examples/gpu_counters.rs](/contrib/rust-sdk/perfetto-protos-gpu/examples/gpu_counters.rs)。

TAB: C++

对于已在使用 C++ SDK（维护模式）的代码库，请继承 `perfetto::DataSource<T>` 并声明其静态存储。注册一个 `DataSourceDescriptor`，然后在 `Trace()` 内发出数据包：

```cpp
class CustomDataSource : public perfetto::DataSource<CustomDataSource> {
 public:
  void OnSetup(const SetupArgs&) override {}
  void OnStart(const StartArgs&) override {}
  void OnStop(const StopArgs&) override {}

  int my_custom_state = 0;
};

PERFETTO_DECLARE_DATA_SOURCE_STATIC_MEMBERS(CustomDataSource);
// In one .cc file:
PERFETTO_DEFINE_DATA_SOURCE_STATIC_MEMBERS(CustomDataSource);

// Registration (after perfetto::Tracing::Initialize):
perfetto::DataSourceDescriptor dsd;
dsd.set_name("com.example.custom_telemetry");
CustomDataSource::Register(dsd);

// Emission (optional RAII lock for per-instance state):
CustomDataSource::Trace([](CustomDataSource::TraceContext ctx) {
  auto handle = ctx.GetDataSourceLocked();
  auto packet = ctx.NewTracePacket();
  packet->set_timestamp(perfetto::TrackEvent::GetTraceTimeNs());
  packet->set_for_testing()->set_counter(handle->my_custom_state);
});
```

</tabs?>

## {#custom-tls-incr} 附加线程本地状态与增量状态（C SDK）

自定义数据源可以保存每线程状态（在 session 生命周期内持久存在）。当 tracing 服务周期性清空 intern 表时，它也会重置每线程的增量状态：

```c
static void* OnCreateTls(struct PerfettoDsImpl* ds,
                         PerfettoDsInstanceIndex inst_id,
                         struct PerfettoDsTracerImpl* tracer,
                         void* user_arg) {
  (void)ds; (void)inst_id; (void)tracer; (void)user_arg;
  return calloc(1, sizeof(uint64_t));
}

static void OnDeleteTls(void* tls) { free(tls); }

static bool OnClearIncr(void* incr, void* user_arg) {
  (void)user_arg;
  *(uint64_t*)incr = 0;
  return true;
}

// Wire callbacks in PerfettoDsParams before PerfettoDsRegister():
params.on_create_tls_cb = OnCreateTls;
params.on_delete_tls_cb = OnDeleteTls;
params.on_create_incr_cb = OnCreateTls;
params.on_delete_incr_cb = OnDeleteTls;
params.on_clear_incr_cb = OnClearIncr;

// Inside PERFETTO_DS_TRACE(custom_ds, ctx):
uint64_t* tls = (uint64_t*)PerfettoDsGetCustomTls(&custom_ds, &ctx);
uint64_t* incr = (uint64_t*)PerfettoDsGetIncrementalState(&custom_ds, &ctx);
```

## {#ll-api} 使用低层 TrackEvent API（C SDK）

有时你需要在复用类别过滤和 intern 表的同时，直接用 ProtoZero C 构造 `TrackEvent` 数据包。可用 `PerfettoTeLlBeginSlowPath` 和 `PerfettoTeLlNext` 遍历活跃实例：

```c
if (PERFETTO_TE_IS_CATEGORY_ENABLED(app)) {
  struct PerfettoTeTimestamp ts = PerfettoTeGetTimestamp();
  for (struct PerfettoTeLlIterator ctx = PerfettoTeLlBeginSlowPath(&app, ts);
       ctx.impl.ds.tracer != NULL; PerfettoTeLlNext(&app, ts, &ctx)) {
    struct PerfettoDsRootTracePacket root;
    PerfettoTeLlPacketBegin(&ctx, &root);
    PerfettoTeLlWriteTimestamp(&root.msg, &ts);
    perfetto_protos_TracePacket_set_sequence_flags(
        &root.msg, perfetto_protos_TracePacket_SEQ_NEEDS_INCREMENTAL_STATE);

    uint64_t name_iid, arg_iid;
    {
      struct PerfettoTeLlInternContext ictx;
      PerfettoTeLlInternContextInit(&ictx, ctx.impl.incr, &root.msg);
      PerfettoTeLlInternRegisteredCat(&ictx, &app);
      name_iid = PerfettoTeLlInternEventName(&ictx, "LowLevelEvent");
      arg_iid = PerfettoTeLlInternDbgArgName(&ictx, "ll_key");
      PerfettoTeLlInternContextDestroy(&ictx);
    }
    {
      struct perfetto_protos_TrackEvent te;
      perfetto_protos_TracePacket_begin_track_event(&root.msg, &te);
      perfetto_protos_TrackEvent_set_type(
          &te, perfetto_protos_TrackEvent_TYPE_INSTANT);
      PerfettoTeLlWriteRegisteredCat(&te, &app);
      PerfettoTeLlWriteInternedEventName(&te, name_iid);
      {
        struct perfetto_protos_DebugAnnotation da;
        perfetto_protos_TrackEvent_begin_debug_annotations(&te, &da);
        perfetto_protos_DebugAnnotation_set_name_iid(&da, arg_iid);
        perfetto_protos_DebugAnnotation_set_int_value(&da, 777);
        perfetto_protos_TrackEvent_end_debug_annotations(&te, &da);
      }
      perfetto_protos_TracePacket_end_track_event(&root.msg, &te);
    }
    PerfettoTeLlPacketEnd(&ctx, &root);
  }
}
```

如果需要提前跳出 `PerfettoTeLl*` 循环，请在 `break` 之前调用 `PerfettoTeLlBreak(&app, &ctx)`。

## {#reporting-many-similar-things} 报告多个相似实体（例如多块 GPU）

当为多个相似实例发出遥测数据时（例如每块 GPU 一条计数器流）：

1. 只注册一个数据源（推荐）。在数据包中用轨道 UUID 或 ID 字段标记每个实体，并在 `OnSetup` 中从 `DataSourceConfig` 选出活跃实体。这种方式可以扩展到运行期数量。
2. 在 C SDK 中，也可以注册多个名称不同的 `struct PerfettoDs` 变量（最多 `kMaxDataSources = 32`）。在旧版 C++ SDK 中，`perfetto::DataSource<T>` 按 C++ 类型 `T` 标识数据源，同一个 C++ 类注册两次会丢弃第二个。请改为实例化不同的模板类型（`GpuDataSource<0>`、`GpuDataSource<1>`）。

## {#android-java-ds} Android 上的自定义 Java 数据源

`dev.perfetto.sdk` 覆盖 TrackEvent（slice、instant、计数器、状态轨道、flow、调用栈和类型化 proto 字段）。Android 平台服务则使用 [`android.tracing.perfetto.DataSource`](https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/tracing/perfetto/DataSource.java) 在 Java 中实现独立的非 TrackEvent schema，例如 WindowManager 或 SurfaceFlinger 的转储。参见上文[实现自定义数据源](#custom-ds)中的 Java（Android 平台）标签页。

我们计划把 `android.tracing.perfetto.DataSource` 从 Android 的 `frameworks/base` 迁移到 Perfetto GitHub 仓库中，与 `dev.perfetto.sdk` 并列（即将推出）。

<!-- TODO(sashwinbalaji): migrate android.tracing.perfetto.DataSource from Android frameworks/base into the GitHub Perfetto repository for wider use. -->

## 另请参阅

- [使用自定义 Proto 扩展 TrackEvent](/docs/instrumentation/extensions.md)
- [C SDK API 与宏参考](/docs/reference/c-sdk-api.md)
- [Rust SDK API 参考](/docs/reference/rust-sdk-api.md)
