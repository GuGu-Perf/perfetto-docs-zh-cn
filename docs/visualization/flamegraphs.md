# 火焰图与调用树

Perfetto UI 将来自 CPU 采样、heap profile 和 Slice 的调用栈显示在一个包含三个标签页的面板中：**Flamegraph**、**Call Tree** 和 **Functions**。度量方式与过滤器对三者均适用。

要记录这些数据，请参阅：

- [CPU profiling](/docs/getting-started/cpu-profiling.md)
- [Memory profiling](/docs/getting-started/memory-profiling.md)

## 打开面板

- **CPU 栈样本**：在时间轴上的采样 Track 上拖动进行[区域选择](/docs/visualization/perfetto-ui.md#area-selections)，然后打开 **Callstack Flamegraph** 标签页。点击单个样本会显示其调用栈。
- **Track event 调用栈**：对事件携带调用栈的 Track 进行区域选择，然后打开 **Track Event Callstacks** 标签页。
- **Slice**：对 Slice Track 进行区域选择，然后打开 **Slice Flamegraph** 标签页。每串嵌套的 Slice 都被视为一个调用栈。
- **Heap profile**：点击进程的 **Native heap profile** 或 **ART allocation profile** Track 上的快照。要合并多个快照，请对单个进程的 Track 进行区域选择，并打开 **Native heap profile flamegraph** 或 **ART allocation profile flamegraph** 标签页。
- **ART heap dump**：这类 trace 会打开 [Heap Dump Explorer](/docs/visualization/heap-dump-explorer.md)，对于 Java heap dump 来说它是更合适的工具。如果想改用本面板，请回到时间轴，点击 **ART heap dump** Track 上的快照。
- **pprof 与折叠栈文件**：打开文件并转到侧边栏中的 **Aggregate Profiles**。如果文件在时间轴上没有任何可显示的内容，UI 会直接打开该页面。

![对 CPU 栈样本 Track 进行区域选择后得到的火焰图](/docs/images/flamegraph-overview.png)

## 工具栏

每个标签页的工具栏相同：

- **Measure**：调用栈加权所依据的值。每种数据源有各自的度量方式。CPU 样本为每个采样 counter 提供一种度量，例如 `cpu-clock`，外加 **Sample Count**；Native heap profile 有 **Unreleased Malloc Size**、**Total Malloc Count** 等；Slice 有 **Duration** 和 **Samples**；Track event 调用栈还可以通过 **Add measure...** 将数值型事件参数添加为度量。
- **Filters**：以芯片形式显示当前生效过滤器的文本框。参见[过滤](#filtering)。
- **+** ：打开用于添加过滤器的表单。
- 复制图标将过滤器复制为文本，垃圾桶图标会将它们全部移除。
- **Top Down** / **Bottom Up**：Top Down 从 `main` 等入口点出发，朝它们调用的函数展开；Bottom Up 从采样所在的函数出发，朝它们的调用者展开。在火焰图中，Bottom Up 会将根条移到底部。
- **Highlight**：在不改变图的前提下高亮匹配某个名称或 `/regex/` 的帧，并显示匹配数量。仅适用于火焰图。
- **Export**：以制表符分隔值、Markdown 表格或 JSON 的形式复制或下载当前标签页。当你点击单个 heap profile 或 heap dump 快照时，**Download** 还会提供 **Pprof profile (.pb)** 导出选项，其中包含未应用任何过滤器的整个快照。

## Flamegraph

每个条代表一个帧。它的宽度与经过该帧的所有调用栈上度量值的总和成比例，其子条是它调用的帧。灰色根条显示总计。

- 将鼠标悬停在某个帧上，可查看它的名称、**Cumulative** 和 **Self** 值（以占整个 profile 和父帧的份额表示），以及该帧所属的库等属性。
- 点击帧可固定工具提示，以便使用其操作菜单。
- 双击帧可放大它；双击空白区域可缩小回来。

过窄而难以绘制的帧会被合并为一个 **(merged)** 条。可以使用过滤器或放大来查看它们。

![帧的固定工具提示，其 Focus 菜单已打开](/docs/images/flamegraph-frame-menu.png)

操作菜单如下：

- **Focus**
  - **Zoom in**：放大该帧的子树，不删除任何内容。
  - **Show from this frame**：为该帧添加 Show From Frame 过滤器。
  - **Pivot on this frame**：为该帧添加 [Pivot](#pivot) 过滤器。
- **Filter**：**Keep stacks matching name**、**Hide stacks matching name** 和 **Merge matching frames into caller** 会按该帧的精确名称添加 Show Stack、Hide Stack 或 Hide Frame 过滤器。
- **Copy**
  - **Copy stack**：复制根与该帧之间的调用栈，每行一个帧，最外层调用者在前。
  - **Copy stack with details**：将同一调用栈复制为 Markdown 表格，包含每个帧的数值和属性。

## Call Tree

调用树以缩进表格的形式显示相同的调用栈，包含 **Total**、**Self** 和 **% of total** 列。**Total** 即火焰图的 **Cumulative**。当名称很长或调用栈很深时，调用树比火焰图更易阅读。

要按某一列对同级节点排序，请使用鼠标悬停在该列表头上时出现的箭头。表格上方的按钮可以展开或折叠所有行。

![展开了部分节点的调用树](/docs/images/flamegraph-call-tree.png)

## Functions

Functions 标签页是一个扁平表格，每个函数名一行，类似于 pprof 的 `top` 命令：

- **Self**——对函数在每一处出现位置的自身值求和。
- **Total**——对其累积值求和，每个调用栈中每个函数只计一次，因此递归不会将相同的样本重复计数。

Top Down 和 Bottom Up 不适用于此标签页。

![按自身值排序的 Functions 标签页](/docs/images/flamegraph-functions.png)

## 过滤 {#filtering}

有五种过滤器：

| 过滤器 | 简写 | 作用 |
|---|---|---|
| **Show Stack** | `SS` | 仅保留包含匹配帧的调用栈。 |
| **Hide Stack** | `HS` | 移除包含匹配帧的调用栈。 |
| **Show From Frame** | `SFF` | 将匹配的帧作为根，丢弃其调用者。 |
| **Hide Frame** | `HF` | 移除匹配的帧（把它们的子帧合并到调用者中）。 |
| **Pivot** | `P` | 显示匹配帧的调用者和被调用者。 |

其他 profiler 把 Hide Stack 称作 "drop function"，把 Show From Frame 称作 "focus on subtree"，把 Hide Frame 称作 "merge function"。

要添加过滤器，可以在过滤器框中输入并按回车键、使用 **+** 图标，或使用帧的 **Filter** 菜单。在过滤器框中，以过滤器的简写或全名加冒号开头，例如 `HF: /^art_quick/`。没有前缀的文本是 Show Stack 过滤器。双击芯片可对其进行编辑。

模式匹配帧名称及其 mapping（即该帧所属的库或二进制文件）：

- 纯文本在名称包含它时匹配，不区分大小写。`(`、`[` 和 `$` 等字符按字面量匹配。
- `/.../` 是区分大小写的正则表达式，例如 `/^main$/`。
- `/.../i` 是不区分大小写的正则表达式。

要一次输入多个过滤器，请为每个过滤器指定各自的前缀，例如 `SS: HandleRequest HF: /.*alloc.*/i`。调用栈必须匹配每个 Show Stack 过滤器才会被保留。Show From Frame 或 Pivot 过滤器一次只能有一个处于活跃状态，添加其中任何一个都会替换现有的那个。

![已应用 Hide Frame 过滤器，并打开了添加另一个过滤器的表单](/docs/images/flamegraph-filters.png)

### Pivot

匹配的帧出现在灰色根条的两侧。条的上方，该帧位于底部，其调用者堆叠在它上面；条的下方是该帧调用的一切内容。

当 Pivot 或 Show From Frame 过滤器处于活跃状态时，Top Down 和 Bottom Up 均不被选中；选择其中一个会移除该过滤器。

![在 binder_transaction 上 Pivot 的火焰图](/docs/images/flamegraph-pivot.png)