# AGENTS.md

本文件写给在本仓库工作的 AI 编码代理，也适用于人类贡献者。动代码前先读完；约定要改，先改本文件。

## 维护本文件

AGENTS.md 是活文档，随对话演进，不是一次性产物。出现以下情况时，在当轮就更新本文件，不要留到以后：

- **标准变了**：WHATWG / W3C / Ecma 发布新版本，规范地址、模块状态或 Baseline 门槛变化 → 更新 §3。
- **用户明确要求记住**：如“以后都这样”“记到 AGENTS 里”“这个约定别再犯”。
- **对话里形成新约定**：目录结构、依赖、命名、交互模式等已确认的决定，例如“维持单文件、不拆分”。
- **规则与代码不一致**：要么改代码，要么改规则，并在本文件写明取舍，不能两边各说各话。

维护方式：

- 小步改：只动相关小节，不整体重排；新规则放进对应章节，没有合适章节再开新节。
- 写清“为什么”和边界（什么情况下不适用），不要只写“要这样做”。
- 改完在回复里用一句话说明改了哪一节、为什么。
- 会话内的临时偏好不写入；只有跨会话仍然成立、且用户确认过的才写。
- 规则过时或被推翻时直接改写或删除，不叠加互相矛盾的条目。

## 1. 这是什么项目

纯静态个人导航站，托管在 GitHub Pages。无构建、无 CI、无包管理器、无测试框架。

| 文件 | 职责 |
|---|---|
| `index.html` | 站点入口：搜索、分类卡片、侧栏导航、图标加载、就地编辑，样式与脚本内联 |
| `links.json` | 唯一数据文件（分类 + 链接），也是唯一需要日常维护的内容 |
| `favicon.svg` | 手绘 2×2 卡片网格图标，取系统色 |
| `.nojekyll` | 关掉 GitHub Pages 的 Jekyll 构建，文件原样发布 |
| `README.md` | 面向使用者的说明 + 实现说明（为什么这样写） |
| `AGENTS.md` | 本文件：代理约定、标准与已确认取舍 |

运行时依赖只有一个：`pinyin-pro`（unpkg CDN，动态异步加载），`index.html` 加载；加载失败时页面退回原文匹配与文件顺序，编辑模式保存时跳过重排。

第三方库一律走「CDN 免安装」：浏览器直接加载 npm 包，不安装、不打包、不写 lockfile。这属于运行时依赖，不算 §8 说的“引入构建链”；准入条件和失败边界见 §6。

项目定位是**追新**：依赖跟随上游最新版本，`pinyin-pro` 直接用 unpkg 裸地址、不锁版本；标准也按最新活标准判断。上游不兼容时靠 §6 的降级路径兜底，不为了可复现性固定版本。

## 2. 运行与验证

没有 `npm install`，也没有 `npm test`。本地预览必须走 HTTP，`file://` 下 `fetch("links.json")` 会失败：

```bash
python -m http.server 8000
# 打开 http://localhost:8000/
```

编辑模式保存需要细粒度 PAT（仓库 Contents 读写；想看部署结果再加 Pages 只读），令牌只存在浏览器 `localStorage`。页面本身只 `fetch("links.json")`，不依赖 API；没令牌时点编辑会先弹设置窗，不会进入编辑。改完按 §7 手动过一遍，不要为了“方便测试”引入构建链。

验证子路径：在仓库父目录起服务，打开 `http://localhost:8000/nav/`（`nav` 换成实际目录名），确认页面和 `links.json` 都能正常加载。

## 3. 权威标准（判断行为时以这些为准）

优先级：**规范（normative）> 兼容性数据 > MDN/教程/博客**。MDN 不是标准，但查用法和兼容性最快，定位是二级来源。

### 3.1 HTML —— WHATWG 活标准

- 规范：<https://html.spec.whatwg.org/>
- 开发者版（内容相同、更好读）：<https://html.spec.whatwg.org/dev/>
- 活标准没有“HTML6”这种版本号，以当前页面为准。W3C 的 HTML 5.2 是历史文档，不作依据。

### 3.2 CSS —— W3C CSS 工作组，按模块发布

- 当前模块集合（锚点）：[CSS Snapshot 2026](https://www.w3.org/TR/css-2026/)
- 已发布规范列表：<https://www.w3.org/TR/css/>
- 各模块状态表：<https://www.w3.org/Style/CSS/current-work>
- 编辑器草案：<https://drafts.csswg.org/>

没有“CSS4 单文件”。查某个属性时先定位所属模块（如 Colors、Flexbox、Cascade）。**WD/ED 是草案，不是标准**；只有 CR/PR/REC 或 Snapshot 收录的模块才可作为实现依据。

### 3.3 JavaScript —— ECMA-262（Ecma International）

- 当前版本：ECMAScript 2026（第 17 版，2026-06）<https://262.ecma-international.org/>
- 活草案（含已进入 Stage 4 的提案）：<https://tc39.es/ecma262/>
- 提案阶段：<https://github.com/tc39/proposals>

ECMA-262 只定义**语言核心**（语法、内置对象、语义）。DOM、`fetch`、`IntersectionObserver`、`localStorage` 都不在里面，见 3.4。Stage 3 及以下的提案不要用于生产代码。

### 3.4 Web API —— WHATWG / W3C

- DOM、Fetch、URL、HTML 等由 WHATWG 维护；`IntersectionObserver` 等由 W3C 维护。
- 开发者入口：<https://developer.mozilla.org/en-US/docs/Web/API>，具体接口再回对应规范核对。
- 本项目大量使用这一类 API（`fetch`、`URL`、`AbortController`、`IntersectionObserver`、`localStorage`、`getComputedStyle`），查行为时不要只看语言标准。

### 3.5 无障碍 —— W3C

- WCAG 2.2：<https://www.w3.org/TR/WCAG22/>
- WAI-ARIA 1.2（最新 REC；1.3 仍是 WD）：<https://www.w3.org/TR/wai-aria-1.2/>
- 实践模式（模式与键盘交互）：<https://www.w3.org/WAI/ARIA/apg/>

### 3.6 GitHub API 与 Pages（主页编辑模式直接依赖）

- REST API：<https://docs.github.com/en/rest>
- Pages：<https://docs.github.com/en/pages>
- REST API 当前版本是 `2026-03-10`，主页编辑模式显式用它；**不带版本头时请求会默认落回 `2022-11-28`**，所以这个头不能删。
- `2022-11-28` 的支持期到 2028-03-10。`2026-03-10` 的 breaking changes 里与本项目相关的只有一条：列举目录时 submodule 的 `type` 从 `file` 变成 `submodule`；本站读的是单个文件，不受影响。
- **本文件里的版本号也会过期**：改编辑模式前先查上面的 api-versions / breaking-changes 两个文档，再信这里。
- 用到的是 Contents API（读文件拿 `sha`、PUT 提交）、Pages builds（轮询部署状态）、细粒度 PAT 权限模型。改编辑模式前先核对当前 API 版本与字段。

### 3.7 兼容性判断

- Baseline：<https://web.dev/baseline>
- MDN 兼容数据（BCD）：<https://github.com/mdn/browser-compat-data>
- 快速查表：<https://caniuse.com/>

新特性先确认 Baseline；本项目按“近两年主流浏览器可用”执行，达不到就降级或不用。

**用户主用 Firefox**：新特性先确认 Firefox 可用，再按 Baseline 看 Chromium / Safari。只在 Chromium 上验证过不算通过。本机装的是 MSIX 版 Firefox 161 与 Edge，**没有浏览器自动化内核**（playwright-cli 已卸载）：只能用 Edge 无头（`--headless --dump-dom` / `--screenshot`）看渲染，或用 CUA 驱动窗口做点击，或请用户人工确认——Chromium 通过不等于 Firefox 通过。

## 4. 代码约定

- 2 空格缩进、双引号、语句结尾分号；用 `const` / 箭头函数；小工具函数集中在脚本顶部。
- CSS 走 `:root` 自定义属性 + 系统颜色（`Canvas`、`Field`、`CanvasText`、`AccentColor`、`AccentColorText`），暗色模式靠 `color-scheme` 自动跟随，不写死颜色；错误/危险态没有系统专用色，用 `color-mix` 从 `AccentColor` 与 `CanvasText` 派生；全站唯一断点 `56.25em`（CSS 一套，`matchMedia` 里各写一次，改要同步）；不用 `!important`。
- 代码里不写注释（HTML/CSS/JS/SVG 都不写）；原因和取舍写进 `README.md` 的「实现说明」一节。改行为前先读，改完同步。
- 任何拼进 HTML 的字符串一律过 `esc()`；`links.json` 视为不可信输入：拼进 `href` 的地址先过协议白名单，只放行 `http(s)`。
- 保持单文件：样式和脚本都内联在 `index.html` 里。新增共享 JS/CSS 文件前先确认必要性。
- 站内地址一律用相对路径：`href="./"`、`src="favicon.svg"`、`fetch("links.json")`；禁止 `/links.json` 这类根相对路径，也不要用 `location.origin` 拼站内地址。站点可能被反向代理到子路径（如 `/nav/`），根相对路径会指到代理根。跨域资源（unpkg、favicon.im、api.github.com）才用完整的 `https://` URL。
- 排序统一用 pinyin-pro 的 `pyKey`（拼音转写后转小写、去非字母数字）：渲染时按它排，编辑保存前用同一套 `withKey` 重排 `links.json`。不要换成 `Intl.Collator`（会把中英文按脚本分组，不是按读音交错）。
- 现有交互是刻意设计，重构前说明收益：搜索防抖 200ms、侧栏单状态 `nav-open`（抽屉/常驻只是 CSS 形态差异）、图标懒加载与探测缓存、`--headerh`/`--navw` 由 JS 实测。

## 5. 数据与部署

- `links.json` 格式：

  ```json
  { "categories": [ { "name": "AI模型", "icon": "🤖",
      "links": [ { "url": "https://example.com/", "name": "示例", "icon": "https://…" }, "https://example.com/" ] } ] }
  ```

  `links` 里的字符串等价于 `{ "url": "..." }`，解析时必须继续兼容。
- 写入保持 2 空格缩进 + 末尾换行（与编辑模式生成的格式一致）。
- `links.json` 保持拼音序：分类按 `name`、链接按 `name`（缺省用域名）。编辑模式保存时会自动重排；手工改乱后页面仍按拼音显示，但文件要等下次保存才恢复有序。
- 不写死账号/仓库：仓库由当前网址或 `localStorage` 推导，复刻后应自动指向自己的仓库。
- 反向代理到非 GitHub Pages 域名时，编辑模式的仓库推导会留空；用 `?repo=owner/name` 或设置窗填一次，不要为此写死仓库或改成绝对路径。
- 提交信息保持 `通过主页编辑更新 links.json`；PUT 必须带 `sha`，遇到 409 提示重新加载而不是覆盖。
- 页面只读 `links.json`，不依赖 API；进入编辑要令牌，保存必须带令牌，不要用未认证数据覆盖文件或绕过 `sha`。
- 令牌只存 `localStorage`，绝不写入仓库、日志或代码。
- `localStorage` 键名沿用旧管理页的 `nav-admin-token` / `nav-admin-repo`：只是历史命名，改键名会让浏览器里已存的令牌和仓库设置失效，**不要动**。
- 不改部署方式：推送到 `main`，GitHub Pages 自动发布，约 1 分钟生效。

## 6. 外部资源必须可失败

- `pinyin-pro` 加载失败：页面退回原文匹配；编辑模式保存时跳过重排（保持原顺序），不要用 fallback key 覆盖文件。
- `favicon.im` 失败或返回非图片 → 首字母回退块。
- 新增任何外部资源，都要有“挂掉时页面仍可用”的路径，并在 README 的「实现说明」里写清楚。
- `pinyin-pro` 动态异步加载：首屏先按 `links.json` 原顺序渲染，脚本到达后自动重排一次；加载失败或一直挂起时页面照常显示，不阻塞首屏，也不做加载提示。

### 第三方库的准入与引入

- **形式**：`<script src="https://…">` 或动态 `import()`，从 CDN（unpkg 等）取 npm 包。不安装、不写 `package.json`、不生成 lockfile、不参与打包。这是运行时依赖，不是构建链，§8 第一条不禁它。
- **准入两条，缺一不可**：包**仍在维护**（近期有发布或提交、issue 有人回应），且**使用面广**（查得到稳定的下载量或 star，不是只有作者自用）。判断时看 unpkg/npm 的下载量、仓库最近提交，不凭印象。
- **不锁版本，也就不能加 `integrity`**：裸地址跟随最新（§1 追新）。SRI 会在上游发版当天报错，等于把“免安装”变成“必须人工同步”；上游破坏性升级时改调用代码，或临时改成仓库内自托管（§9 已有先例），不要靠写死版本拖延。
- **只用于增强，不用于内容**：排序、搜索、高亮、图标这类“挂了仍然能读”的功能可以放在运行期；正文不要靠运行期库渲染——CDN 一挂页面就空，直接违反本节第一条。正文要在写入或构建阶段就成形为 HTML。
- **加载方式照抄 `pinyin-pro`**：异步、不阻塞首屏、不做加载提示；新增一个库就按 §7 回归一次“屏蔽该 CDN 仍可用”。

## 7. 改动后自检

- [ ] `python -m http.server` 打开主页，控制台无报错
- [ ] 搜索：中文、全拼、首字母都能命中；清空后恢复
- [ ] 屏蔽 unpkg 时主页仍显示（文件顺序），搜索仍可用；放行后刷新能恢复拼音序
- [ ] 侧栏：☰ 开合、Esc 关闭、遮罩点击关闭、滚动高亮正确
- [ ] 窄屏（< 900px）与宽屏、系统深色与浅色各看一遍
- [ ] 在 Firefox 里过一遍（主用浏览器；只在 Chromium 验证过不算过）
- [ ] 图标：手动 `icon` → favicon.im → 首字母三级回退仍成立
- [ ] 新增 CDN 库时：确认它仍在维护且使用面广；屏蔽该 CDN 后页面仍可读（§6）
- [ ] 编辑模式：无令牌时弹设置窗、不进编辑；点卡片改链接、分类「改名」、增删条目都正常；非法协议被拦；保存后 `links.json` 为拼音序且末尾换行
- [ ] `links.json` 能被 `JSON.parse`，字符串链接仍兼容，顺序为拼音序
- [ ] 代码里没有注释；行为变化已同步到 README 的「实现说明」
- [ ] 站内引用都是相对路径；假设挂在 `/nav/` 子路径下仍能打开
- [ ] `git diff` 只含预期文件；无令牌、无整体格式化噪音

## 8. 不要做

- 不引入构建工具、框架、包管理器、后端或数据库（CDN 免安装的运行时库不在此列，见 §6）。
- 不在代码里写注释。
- 不写 `/xxx` 根相对路径，也不要用 `location.origin` 拼站内地址。
- 不删除降级路径与无障碍属性（`aria-*`、`:focus-visible`、语义标签）。
- 不凭记忆写 API，不拿 MDN/博客当规范依据。
- 不为“更现代”整体重写文件；用小而聚焦的 diff。
- 不提交任何形式的密钥或令牌。

## 9. 已确认的取舍

- 不拆分 CSS/JS：全部内联在 `index.html` 里。合并编辑功能后已到 850 行上下，但拆文件要先解决加载顺序和失败兜底，收益仍小于成本；接近千行再重新评估。
- 不做手动排序：顺序由 pinyin-pro 的拼音 key 自动决定。
- 编辑与展示同一页：不再单独维护 `admin.html`，点卡片就在原位改，省掉“翻到另一页找条目”的步骤；代价是主页代码变长，编辑和渲染共用同一份 `config` 状态。
- 编辑入口保留 PAT 一键部署，不做 issue/PR 或 Worker 流程（个人使用）。
- 无障碍只做低成本修补：`<dialog>` 有可访问名称、状态区不退出无障碍树、侧栏高亮带 `aria-current`；不做系统性改造，已有的 `aria-*`、`:focus-visible`、语义标签不删。
- 主页（含编辑模式）加载 pinyin-pro（unpkg），接受“页面执行第三方脚本”的风险；如果要收回，改为仓库内自托管同一文件。
- 站内引用只用相对路径，兼容反向代理到子路径。
- 代码零注释，原因集中在 README 的「实现说明」。
- pinyin-pro 不锁版本：项目追新，直接跟随 unpkg 最新；上游不兼容时靠降级路径兜底，不为可复现性固定版本。
- 接受「第三方 JS 库 + CDN 免安装引入」：只要包仍在维护、使用面广，就直接从 CDN 引，不为此安装包管理器或加构建链；准入与失败边界见 §6。
- 颜色全部来自系统色 + `color-mix`；错误/危险态跟随系统强调色，不再用固定红色，对比度交给浏览器的系统配色。
- 深色背景保留系统色原样：Firefox 的深色 `Canvas` 是 `#1c1b22`（天生带蓝紫），不等同于纯黑，**不要**为了“更黑”去写死色值或做去色相处理；要更黑是用户的系统/主题选择。
- 不处理第三方强制深色扩展：Dark Reader 这类整页重绘属于用户自己的选择，站点不加 `darkreader-lock` 之类的标记，也不为它改配色；用户需要原样时自己对该站关闭。
- 但页面要**尽早**把 `html[data-theme]` 标成 `dark` / `light`（`<head>` 里同步脚本，跟随 `prefers-color-scheme`）：这是 Dark Reader 检测"自带暗色"时唯一不依赖像素测量的信号，删掉它冷启动会测到白底而误判。这不是给某个扩展的私有约定，`data-theme` 本身是通用写法。
