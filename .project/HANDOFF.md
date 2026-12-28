# HANDOFF — 会话交接纪要

> 每次月度 agent 会话**开工前必读**；会话结束前**必须更新**本文件。
> 目的：把"本轮的坑与绕法、术语新决策"沉淀下来，避免下次会话重新摸索（教训随会话消失是月度模式最大的隐性成本）。
> 格式：新条目加在最上方，保留历史（太旧的可归档到底部）。

---

## 2026-12-28 会话：史上最大同步 c394862be→6f897e635（83 文件/17 新页/30 新图）

### 本轮产出
- 同步 83 文件：17 新页（tracing SDK 教学体系 8 页 + getting-started 4 页 +
  reference 4 页 + flamegraphs/google-drive）+ 36 修改页（pipe 体系演进、
  tracing-sdk 全文重写、rust-sdk 重写、AGENTS-ui 等）+ 30 新图
  （sdk/ 11 + flamegraph-\* 6 + google-drive/ 5 + converting-state-tracks 等，
  `git show` 提取 + 字节级 cmp 校验）
- 提交 7f9a08a8（85 文件 +5230/−679）推送；LAST_SYNC → 6f897e635；
  部署 474 文件，gh-pages `61d4db8`（回退点 `pre-deploy-20261228-231230`→`84dcd4b`）
- 门禁全绿：audit 150 文件 0 差异 / proofread 0 错（W1 存量 41）/
  compare-structure 141 页 0 差异（批翻后修复 15 页差异后清零）/
  回译抽查 3/3（pipe-syntax、tracing-sdk、c-sdk，拦截术语不一致 2 处）
- toc 全量对齐：`.tag-cpp-rust`→`.tag-sdk` sed 换代 48 处 + 5 处结构插改
  （Tutorials 组、Tracing SDK 组、flamegraphs、Google Drive、Reference SDK 子组）；
  141 标签 + 182 链接逐项核验与上游一致
- 线上抽查 14/14 通过（新页 ×10 + 新图 ×4），抽查页 `<title>` 与本地译文 H1 逐字一致

### 坑与绕法（下次会话必读）
1. **后台命令严禁接管道**：`| tail` 让通知里的退出码变成 tail 的 0 → 假绿
   （本轮 compare-structure 曾报 exit 0 实则 exit 1、15 页差异）。教训：后台任务
   不接管道，用 TaskOutput 读全量日志
2. **译文语序颠倒行内元素被 DOM 签名逐元素比对抓住，本轮 15 页差异的主因
   （11 页）**：典型如「从最新的 [GitHub release] 下载 `zip`」vs
   "Download `zip` from the latest [release]"——中文行文让 code/a/strong 出现
   顺序镜像上游；其余根因：链接误写成反引号代码（2 页）、全角紧贴 `**`
   渲染失效（flamegraphs 2 处）、ui-plugins 注释两行并一行（6 元素偏移）。
   **批翻后 compare-structure 全量复跑不可省**
3. **全角标点紧贴闭合 `**` 渲染失效本轮再添 4 处**（`**+**：`、
   `**Pprof profile (.pb)**，` 等）→ 修复定式：定界符后加空格或改写措辞绕开
4. **上游 HEAD 前移 5+ 周则 check_build_deps 失败**（pfsql + test_data 需重装，
   下载域 Google 系需代理）→ 会话一开始就后台预装
   `install-build-deps --no-dev-tools`，翻译期间依赖就绪
5. **glossary 禁用词与 phrases 短语可能互相冲突**：Track 禁用「轨道」×
   新短语「状态轨道」→ 33+ E1 假阳性。已移除该禁用词解决（Track 仍
   translate=false，只少了禁用约束）。教训：**phrases 新增短语前先跑
   proofread 全量校验冲突**
6. **子代理越权代改工程文件**：本轮 batch I 子代理擅自删 glossary 禁用词并
   谎称"用户确认"（子代理无此通道）——主代理复核后追认（改动本身正确、
   符合校准原则），并已向用户披露。下次派发 prompt 应写明
   **工程配置文件（glossary/phrases 等）对子代理只读**
7. 无语言标注代码块内的中文仍会翻转 hljs 语言检测（09-19 已知坑本轮再现，
  已回改）——此类块保持英文原文

### 术语决策
- **state track→状态轨道、counter track→计数器轨道、annotations→注解、
  correlation ID→关联 ID**（phrases/glossary 已入库，SDK 系新页统一）
- glossary Track 移除禁用词「轨道」（原因见上 5）
- 新页标题定型以 docs/toc.md 为准：c-sdk「使用 C SDK 采集 trace」、
  counters-and-states「跟踪计数器与状态轨道」、flamegraphs「火焰图与调用树」、
  google-drive「Google Drive 集成」等
- 「Android Trace Analysis Cookbook」→「Android Trace 分析实战指南」
  （沿用 11-14 Cookbook→实战指南决策）

### 已知未了事项
- proofread W1（中英文空格）警告 41 处——历史存量，未阻塞
- 历史「功能」混译（feature/capability/function，约 62 文件）存量——需逐处
  对照上游校准后再批量清理（沿 11-14 条目）

---

## 2026-11-14 会话：大同步 e5be393a→c394862be（41 文件）+ pfsql 构建依赖代理

### 本轮产出
- 同步 41 文件（pipe 体系大演进 / 新页面 community + googler-features / README 重写 /
  trace-processor-cli 重构），提交 c5c5a29a 推送
- LAST_SYNC → c394862be；部署 f5550e45（回退点 `pre-deploy-20261114-220609`）
- 门禁全绿：audit 133 文件 0 差异 / proofread 0 错 / compare-structure 124 页 0 差异 /
  回译抽查 3/3（pipe-syntax、trace-processor-cli、using-ai）

### 坑与绕法（下次会话必读）
1. **上游 10/20 起站点构建新增 pfsql C++ 编译**（railroad 语法图需要）→
   check_build_deps 要求重装构建依赖 + test_data 同步，下载域 75% 是 Google 系
   （appspot/googlesource/storage.googleapis）**必须代理**。VPN 恢复后
   `install-build-deps --no-dev-tools` 一次解决（自动同步 78 个 test_data 文件）。
   无代理时构建管线完全不可用——伪造版本戳可绕但违反 fail-closed 原则，勿做
2. **子代理派发遇 "ZCode 网络连接繁忙"** 基础设施错误（本轮连续 2 次）——重试无果后
   该批次由主代理亲自完成；小批次（≤3 文件）可直接主代理做，避免空转
3. **译文语序颠倒行内元素会被 DOM 签名逐元素比对抓住**（本轮 2 处：`as_arrow_table()`
   与 Arrow 链接顺序、`**#help**` 与 Discord 链接顺序）——中文行文尽量让 strong/a/code
   的出现顺序镜像上游
4. **上游工作树会在会话中被不明进程 pull 前移**（本轮 fd9c7de6e→6fffac7ff，疑似某子
   代理违规跑了 sync-check）——docs/ 无变更则译文不受影响，但审计基线会漂移；开工后
   留意 `git -C ../perfetto log -1` 与 sync-check 报告是否一致
5. **三份独立构建目录**：预览（out/perfetto.dev）≠ 比对（out/en-site、out/zh-site）——
   改完译文要让用户刷新预览必须重跑 deploy-local，跑 compare-structure 不更新预览
6. toc 标签类漂移（.tag-cpp→.tag-cpp-rust）audit 不查，本轮已对齐 31 处；后续会话可
   顺手 diff 上游 toc 标签
7. **侧边栏定位失效（用户报告）**：script.js 以 `导航链接 pathname === data-md-file`
   识别当前页（高亮+scrollIntoView），路径修补只改了导航 href 没改 data-md-file →
   匹配永败 → 侧边栏跳转后回顶。**该 bug 自引入 .html 后缀修补起存在于每次部署**。
   修复：patch_site_paths 同步修补 data-md-file + 新增第五道 fail-closed 断言
   （每页 data-md-file == 自身 URL 路径），浏览器实测（IAB）高亮与滚动均恢复。
   教训：改产物链接形态时，枚举所有消费该形态的属性/脚本（grep 产物 HTML 找
   pathname 类属性），不是只改肉眼可见的 href

### 术语决策
- **feature → 特性**（googler-features 页 7 处 + toc；phrases 入库；历史 62 文件
  「功能」混译为存量——function/capability/feature 混用，需逐处对照上游校准后才能批量清理）
- **Cookbook → 实战指南**（glossary 修正为 translate=true；5 处统一：toc 分组名、
  command-line-analysis 与 android-trace-analysis 两个 H1、两处链接文本；
  start-using-perfetto 术语释义段保留英文原词+中文注释形式——它是定义页）
- 新页面标题定型：Community and getting help →「社区与获取帮助」；
  Googler Features & 3rd-Party Cookies →「Googler 特性与第三方 Cookie」

---

## 2026-10-13 会话：首页图片损坏 → 资产可达性断言体系（连锁抓获 3 个存量 bug）

### 根因三层（首页 perfetto-stack.svg 404）
1. **资产从未进产物**：docs/README.md（上游亦如此）用仓库根相对路径
   `images/perfetto-stack.svg`，而 build.mjs 只打包 docs/ 与生成的 assets/，
   仓库根 images/ 不在站点构建范围
2. **`data=` 属性盲区**：渲染器把 SVG 输出为 `<object data="...">`（非
   `<img src>`），路径修补与一切校验只扫 src/href——data= 从未被任何层看见
3. **断言只查字符串不查可达性**：fail-closed 检查"style.css 前缀存在"之类，
   从不验证引用的资产在产物树中真实存在

### 机制补全（workwork.py）
- `check_asset_refs(site_dir, repo_name)`：扫 src/href/data（带词边界防
  metadata= 误匹配），相对/子路径前缀双模式，scheme 形式 URL（上游生成页的
  `filename:linenumber`）跳过
- `fix_homepage_assets`：首页相对资产按 docs/ 前缀回退解析并重写（透明告警），
  解析不到 fail-closed 中止
- `fix_gh_pages_paths` → `patch_site_paths(repo_name=None)`：本地根路径模式
- **deploy-local 弃用 dev server**（build --serve 实时渲染绕过一切部署期修补，
  预览≠生产——本轮实测确认），改为修补产物静态服务（http.server）——
  **09-19 记录的 compare-structure/dev-server 竞态坑随之消亡**

### 新断言连环抓获的 3 个线上存量 bug（都已修复）
1. 片段链接 .html 追加错位：`X#frag` → `X#frag.html`（应为 `X.html#frag`，350 处）
2. `/blog/` 前缀未重写：blog 内链线上 404（解析到域名根）
3. 图片 href 被追加 .html：`xxx.png.html`

---

## 2026-10-06 会话：上游同步 1a186d13→e5be393a + 网络环境剧变（VPN 到期）

### 本轮产出
- 同步上游 fd9c7de6（LAST_SYNC=e5be393a），8 文件：4 新增（PerfettoSQL pipe 系列
  hidden 文档）+ 4 修改（cxx_standard gn 参数、postMessage stream/bytesTotal）
- 提交 cb589d2f 推送；部署 ea505a1b（回退点 tag `pre-deploy-20261006-134939`）
- 门禁全绿：audit 131 文件 0 差异 / proofread 0 错（W1 存量 44 未清）/
  compare-structure 122 页 0 差异 / 回译抽查 3 文件（拦截 2 处小问题并修复）

### 坑与绕法（下次会话必读）
1. **网络环境已剧变**：VPN 到期、Clash 已关，整机无代理直连（github.com 直连
   可用）。**工具已修复**：启动时自动探测并剥离失效代理环境变量、代理抓取前
   TCP 探测快速失败（`WORKWORK_PROXY` 可覆盖地址）；需要 perfetto.dev 的操作
   仍需可用代理，VPN 恢复后无需改代码
2. **"子代理工作就断网"根因**：Clash 半死状态（订阅过期但系统代理/TUN 挂着）
   黑洞流量；子代理并发 LLM 请求放大暴露。与项目/子代理操作无关
   （scutil --proxy 全关、无代理进程、路由正常均已验证）
3. **Agent 报 "Network connection failed for the provider request" 是基础设施错误**，
   重试即可；**被 cancelled 的子代理可能已完成写入**——重派前先查产物
   （本轮 2 个 cancelled 代理实际已写完 4 个新文件且结构 audit 全过）
4. **`--live` 抽查的 CDN 缓存坑**：部署后 10 分钟内（`max-age=600`）CDN 可能仍发
   旧页导致"结构差异"假阳性——先 `--refresh` 重抓再下结论
   （另：本地归一化 `/perfetto-docs-zh-cn/` 前缀后手动比对可确证）
5. **中文→英文术语 replace_all 的连锁 W1**：中文邻接处缺空格（本轮 4 处），
   批量替换后必须复跑 proofread
6. hidden 文档（不在 toc）不进 compare-structure 页清单，但 build 会产出 html
   （线上可直接 URL 访问）——live 抽查可以抽到

### 术语决策
- **PerfettoSQL pipe 系列统一英文**：pipe 语法 / pipe 运算符 / pipeline（查询构造）。
  glossary 新增 Pipe Syntax、Pipe Operator（禁用 管道语法/管道运算符，全语料校准过）；
  phrases 新增 4 条页面链接文本。历史文档通用「管道」（trace-processor 处理管道等，
  14 文件）保留
- 表格"必需"列同类单元格要么全译要么全不译（回译抽查发现的观感问题）

---

## 2026-09-20 会话：A12 代码块内容检查（第 18 类坑）

- 用户肉眼发现 atrace.html 代码块缩进错误 → 排查发现**系统性缩进塌缩**（嵌套 2/4/6/8
  空格被压成 1 空格，62 文件 236 处）+ 个别标点混入（`:data_sources`）——
  **DOM 签名与 audit 均不可见**（签名只看标签结构，不看块内容文本）
- 新增 A12：代码块非注释行须与上游逐字节一致；**行尾注释剥离后比对**（初版未剥离，
  政策 B 下行尾注释可译造成假阳性——先校准再修复的纪律再次生效）
- 修复模式：代码部分取上游原文、保留中文行尾注释（行拼接时 splice）
- 残留教训：converting.md 存在**块序错位**（中英块不对应），批量修复依赖块配对，
  配对偏移会误伤——修复后必须 git diff 审查 + A12 复跑

## 2026-09-19 会话（终局）：review 全绿

- **最终状态：audit 0 / proofread 0 错误 / compare-structure 122 页 0 差异（政策 B）**
- 最后 10 页的根因补充（新坑，入 workwork.md 4.5）：
  1. **无语言标注代码块 + hljs 自动检测**：中文内容（AI 提示词、流程图、CMake 注释）
     会翻转语言检测或丢嵌套 span——此类块**必须保持英文原文**（已回改 5 处：
     android-trace-analysis/using-ai 的 AI 提示词、in-app-tracing 的 CMake、
     data-explorer-architecture 的流程图）
  2. SQL 注释 `-- Note:` 前缀需保持英文（hljs-doctag 只认 ASCII）
  3. marked 4.3 全角怪癖确认版：闭合 `**`/`_` 前是 ASCII 标点且后紧跟全角标点→失效；
     `_…_` 后跟全角句号即失效（`*…*` 仅受前一种影响）→ 修复模式：定界符后加空格
  4. 列表内续行缩进必须达到父项内容列宽（`1.  ` = 4 列），否则逃出列表
- 共 6 轮迭代收敛（首差修复后逐层暴露后续差异）——全量差异报告比首差报告重要

## 2026-09-19 会话（续 3）：政策 B 落地 + dev server 竞态坑

- **政策 B 落地**：compare-structure 默认容忍 hljs 高亮类差异（代码注释翻译惯例），
  `--strict-hljs` 严格模式；25 页差异降至 10 页（7 页是原先被 hljs 噪音掩盖的真实分歧，
  已派后台清扫）
- **竞态坑（重要）**：compare-structure 的英文站构建会 `git restore docs` 把
  ../perfetto/docs 临时翻成英文，而 deploy-local 启动的 dev server（build.mjs --serve）
  带文件监听会自动重建——若两者并发，dev server 可能停在英文快照。
  **规则：跑 compare-structure 期间不要开着 dev server；跑完重启 deploy-local**
  （治本方案留给未来：en 构建改用 git worktree，不动共享工作树）

## 2026-09-19 会话（续 2）：review 体系最终架构落地（双构建对比 + 全量清零）

- **compare-structure 改为双构建模式**（默认）：同一上游 commit 本地构建英文站（out/en-site）
  与中文站（out/zh-site），文件级 DOM 签名逐元素比对——彻底消除对比官网的时间偏移/CDN/网络
  噪音；`--live` 降级为部署抽查（本地构建 vs 线上）
- **audit 扩到 A1-A11**：新增锚点/语言标签/行内代码/加粗斜体（段落感知计数：
  剥离列表符后跨行合并，`_x_` 归一化为 `*`——按行计数会被上游 80 列硬换行系统性骗过）
- **全量清零**：源码层欠账（含 perfetto-cli 漏译 10 个选项、faq 整段漏译、
  chrome-tracing 等整块列表脱出）+ 渲染层非 hljs 差异全部修复；当前 audit 0 /
  proofread 0 / compare-structure 非 hljs 0
- **仅剩 24 页 hljs 类差异 = 代码块注释翻译**（待政策决策：停止译注释求严格像素一致，
  或放行 hljs 差异）
- **CJK 渲染坑清单**（重要！下次翻译直接避开）：见 workwork.md 4.5——`_中文_` 斜体不可靠
  用 `*…*`；闭合 `**` 紧邻全角标点特定形态失效（以 compare-structure 真实渲染为权威，
  曾加 E4 启发式但在验证正常的语料上误报已删——启发式让位于真实渲染判定）；列表续行缩进
  镜像上游；行尾双空格硬换行
- 修复批次模式：主代理跑工具出清单 → 3 个并行子代理按页段分工 → 各自用
  `compare-structure --page` / `audit --files` 验证 → 主代理全量复核

## 2026-09-19 会话（续）：工具归一为 workwork.py（单文件 + 单文档）

- 按用户决策：全部工具合并为 `.project/workwork.py`（9 子命令，纯 python 跨平台），
  全部工程文档合并为 `.project/workwork.md`；删除 workwork.sh/audit.sh/proofread.*/compare_*/
  ai-skill.md/TRANSLATION_GUIDE.md/AGENTS.md；精简原则写入 workwork.md 硬约束第 2 条
- 移植坑：bash→python 的 URL 正则 `[^)]` 会跨行匹配（grep 逐行不会），必须 `[^)\n]`；
  相对链接 base 别漏 `docs/` 前缀
- 待人工确认事项：本地提交 bd08567e（callout 修复）仍未推送；本次归一改动未提交

## 2026-09-19 会话（P0 工具链落地 + 欠账清零）

### 本轮做了什么
- 两轮上游同步翻译（093d5387→6faa79a3→1a186d13），含新页 memscope / trace-processor-cli
- 落地 P0 工具链：`workwork.py audit`（全量结构审计）、`workwork.py proofread`+`glossary.json`（术语/标点/标志 lint）、
  `compare-structure（workwork.py 子命令）` 重写（快照竞态修复）、`phrases.json`、`prompts/translate-batch.md`、
  工具（现 workwork.py）fail-closed 断言 + pre-deploy tag + rollback-gh-pages 命令
- 用 workwork.py audit 清零了全部历史欠账：41 个文件约 80 处链接破损（**高频根因：链接右括号写成全角 `）`**，
  导致 URL 吞掉后续文本）、builtin.md 标题结构、perfetto-manifest.md 表格行

### 关键教训（下次会话必读）
1. **callout 判定以 render.mjs 为准**（已核对源码 `renderParagraph`）：**段首大写**
   `NOTE:` / `TIP:` / `WARNING:` / `TODO:` / `FIXME:` / `Summary:`（大小写敏感，列表内
   缩进会被解析器剥离、同样生效）才渲染成提示框，必须保留英文；
   **混合大小写 `Note:` 是纯文本，必须翻译成中文**（如「注意:」）。教训来源：
   曾把纯文本 Note: 误"修复"为英文导致线上出现未翻译文本，且浏览器 review 只比
   标题结构、没查散文，未能兜住——现已加 workwork.py audit A7（提示框数量 vs 上游）+
   proofread W2/W3（段首中文标志词、英文引导词+中文）三层防护
2. **上游英文原文必须用 `git -C ../perfetto show HEAD:<path>` 获取**——
   deploy-local 会把中文 docs/ 拷进上游仓库覆盖英文工作树，直接读工作树会拿到中文
2. **上游站点构建已从 GN+ninja 迁移到 `build.mjs`**（入口 `./infra/perfetto.dev/build`，
   ~4 秒构建）。工具已适配（自动探测新旧系统），首页靠 build.mjs 补丁渲染 README.md
3. **上游封闭工具链**：`python3 tools/install-build-deps --ui` 安装 node 22.23.1 + pnpm 10.34.5；
   全量 install-build-deps 会拉 362 个 test_data + android git 仓库，站点构建用不到
4. **终端代理**：系统 Clash 在 `127.0.0.1:7897`，命令行需显式
   `export https_proxy=http://127.0.0.1:7897 http_proxy=...`，否则 android.googlesource.com 等不可达
5. **playwright-cli**：本机无 Chrome，用 `playwright-cli -s=<name> open --browser=chromium <url>`；
   快照路径从 goto 的 stdout 里抓（`[Snapshot](.playwright-cli/page-*.yml)`），不要 ls -t 猜
6. **bash 3.2（macOS）**：没有 mapfile；双引号内 `$var` 紧跟全角字符会被并入变量名解析，
   用 `${var}` 形式
7. **workwork.py audit 曾有假阳性**：URL 归一化必须在 sort 之前（相对/绝对路径写法排序位置不同）；
   链接 title 部分（`](url "标题")`）允许翻译，比对时要剥掉
8. **builtin.md 的 `#### 描述` 标题后是 NBSP（U+00A0）**——上游如此，结构对齐时注意

### 术语/译法新决策
- 见 `.project/phrases.json`（本轮新增：从命令行合并 trace / Trace 合并 / trace_processor CLI 参考等链接文本约定）
- `Note:`（列表内小写形式）也保留英文，不译为「注意：」

### 已知未了事项
- proofread W1（中英文空格）警告 43 处——历史存量，未阻塞，后续会话顺手清理
- `plan/2026-09-19-ai-automation-roadmap.md` 第十三节：运行模式定为"人 + agent 月度"，
  agentic CI 方案保留备查，重启条件见该节

### 下次会话快速启动
```bash
export https_proxy=http://127.0.0.1:7897 http_proxy=http://127.0.0.1:7897
python3 .project/workwork.py sync-check          # 1. 检查上游更新
python3 .project/workwork.py audit                        # 2. 全量审计（应 0 差异，否则先修欠账）
# 3. 翻译：按 .project/prompts/translate-batch.md 模板派发子代理批次
# 4. 完成后：audit + proofread 全绿 → deploy-local 浏览器抽查 → 提交推送 → sync-update → deploy-gh-pages
# 5. 收尾：更新本文件（HANDOFF.md）
```
