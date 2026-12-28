# Google Drive 集成

NOTE: Google Drive 集成目前仅在初始试运行期间面向 Googler 开放，之后才会向公众开放。

Perfetto UI 支持通过 Google Drive 打开和共享 trace。由于文件保存在 Google Drive 中，你可以获得细粒度的共享控制——与特定人员、群组或组织内的网域共享——并且可以随时撤销访问权限。

## 将 trace 共享到 Google Drive

![将 trace 共享到 Google Drive 的动画](/docs/images/google-drive/share-flow.gif)

打开 trace 后，点击侧边栏 **Current Trace** 部分中的 **Share to GDrive**：

1. **上传 trace**：确认文件名和目标文件夹（默认为 **My Drive** 中的 trace 名称——Drive 不会覆盖同名的现有文件），然后点击 **Upload**。上传过程中可以关闭对话框；进度会继续显示在侧边栏的角标上。
2. **管理访问权限**：默认情况下，只有你可以访问新上传的 trace。点击 **Manage access…** 打开 Google Drive 的共享对话框，向特定人员、群组或你的组织授予访问权限。
3. **复制 Perfetto 链接**：回到 Perfetto 的对话框，点击 **Copy Perfetto link** 复制一个在 Perfetto 中打开该 trace 的直接链接（避免使用 Google Drive 共享对话框内的 **Copy link**，那会复制普通的 Drive URL）。

NOTE: 只上传 trace 文件——UI 状态（已固定的 Track、注释、选择）暂不共享。

## 打开 Perfetto 链接

![打开共享的 Perfetto 链接的动画](/docs/images/google-drive/open-link-flow.gif)

当有人向你发送从 **Share to GDrive** 复制的 Perfetto 链接时，请在浏览器中打开它：

1. 在提示时登录 Google（即该会话中首次使用 Drive 时）。
2. 在 Perfetto 中首次打开某个特定文件时，点击 **Authorize File Access** 并在 Google Drive 文件选择器中选择该文件以加载 trace。

如果文件没有出现在选择器中，请参阅下文的[仅限链接访问的文件与 Google Drive 选择器](#link-only-files)。

## 直接从 Google Drive 打开 trace

如果 trace 已经在 Google Drive 中，你可以通过三种方式打开它：

### 从侧边栏

点击侧边栏中的 **Open from GDrive**：

![从 Google Drive 打开 trace 的动画](/docs/images/google-drive/open-flow.gif)

- **浏览 Google Drive**：打开 Google Drive 文件选择器，你可以浏览 My Drive、Shared with me 或 Shared Drives 并选择一个 trace。
- **粘贴 Google Drive 链接**：粘贴普通的 Google Drive 文件 URL（例如 `https://drive.google.com/file/d/<FILE_ID>/view`，包括带 `?resourcekey=` 的链接）或 Perfetto Drive 链接，然后点击 **Open**。

### 从 Google Drive 的"Open with"菜单 {#open-with-menu}

你可以将 Perfetto 注册到 Google Drive 的 **Open with** 菜单：

1. 在 Perfetto UI 中打开命令面板（`Ctrl+Shift+P` 或 `Cmd+Shift+P`）。
2. 运行 **Install Google Drive support** 并完成 Google 授权提示。
3. 在 Google Drive 中，右键点击 trace 文件并选择 **Open with → Perfetto**。

通过 Perfetto 上传的 trace 以自定义 MIME 类型（`application/vnd.perfetto.trace`）存储，因此无论文件名或扩展名如何，Google Drive 都会提供 **Open with → Perfetto**。

## 故障排除与常见坑

### 仅限链接访问的文件与 Google Drive 选择器 {#link-only-files}

为了保护你的 Drive 数据，Perfetto 只请求范围较窄的 `drive.file` scope，并在你首次打开每个共享文件时，使用 Google Drive 文件选择器授权对该文件的访问。

由于 Google Drive 文件选择器的一个限制，**以仅限链接方式（"Must have link to access"，即不可搜索）共享的文件在选择器中是隐藏的**，直到接收者至少在 Google Drive 中打开过该文件一次。（Googler 可以查看 [b/589689655](https://b.corp.google.com/issues/589689655) 了解详情。）直接与特定人员或群组共享的文件不受影响。

#### trace 接收者的解决办法

如果选择器打开时没有列出任何文件（要么因为文件是仅限链接的，要么因为你还没有访问权限）：

1. 关闭或取消空的选择器。
2. 在 **"Didn't see the file in the picker?"** 对话框中，点击 **opening this file in Google Drive**，在新标签页中打开该文件一次（这会将它注册到你的 Google 帐号，或者让你请求访问权限）。
3. 回到 Perfetto 标签页并点击 **Try Again**。现在文件会出现在选择器中——选中它即可打开 trace。

![从 Google Drive 打开仅限链接 trace 的解决办法动画](/docs/images/google-drive/link-only-flow.gif)

#### trace 发送者如何避免此问题

- **组织内自动可搜索**：当你通过 Perfetto 中的 **Manage access…** 与你的组织共享 trace 时，Perfetto 会自动使其在组织内可搜索，接收者可以立即在选择器中看到它。如果你更倾向于仅限链接可见，可以从共享对话框中改回来。
- **修复已有的仅限链接的组织共享**：如果 trace 已经以仅限链接方式与你的组织共享，Perfetto 会显示带有一键 **Make searchable** 按钮的警告：

  ![使已有的仅限链接组织共享变为可搜索的动画](/docs/images/google-drive/make-searchable-flow.gif)

- **与特定人员或群组共享**：通过电子邮件或 Google 群组显式添加接收者，总能让文件在他们的选择器中可见。
- **"Anyone with the link" 共享**：Perfetto 从不将公开（"Anyone on the internet"）文件设为可在网络上搜索。公开链接的接收者可能需要先在 Google Drive 中打开一次该文件。

### 浏览器弹窗拦截器

直接打开共享的 Perfetto 链接时，浏览器可能会在页面加载时拦截自动弹出的 Google 登录窗口。如果发生这种情况，Perfetto 会显示一个 **Connect to Google Drive** 按钮，你可以点击它继续。在浏览器设置中允许 `ui.perfetto.dev` 的弹窗后，以后就不会再出现这个提示。

### 隐藏授权对话框

在 **Authorize access to file** 对话框中勾选 **"Don't show this again"** 后，以后会直接进入 Drive 选择器。要重新启用它，请在 Perfetto 的 **Settings** 页面中切换 **Google Drive: Hide file authorization dialog**。

### 隐私与权限

Perfetto 一次只请求一个 Google OAuth scope，且仅在你触发需要该 scope 的操作时：

| Scope | 允许的操作 | 使用者 |
| --- | --- | --- |
| `drive.file` | 只读取和上传你创建的或通过 Perfetto 显式选择的文件。不授予对你 Drive 中其他文件的任何访问权限。 | **Open from GDrive**、**Share to GDrive** 以及打开 Drive 深度链接 |
| `drive.install` | 将 Perfetto 添加到 Google Drive 的 **Open with** 菜单。不授予对任何文件的访问权限。 | **Install Google Drive support** 命令 |

访问令牌只存储在当前会话的浏览器内存中，在你重新加载或关闭标签页时会被清除。