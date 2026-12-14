# 导航

个人导航站，托管在 GitHub Pages。纯静态：无 CI、无抓取管道、无缓存数据，全部内容维护在 [links.json](links.json)，并可以直接在页面上编辑后一键部署。实现上的取舍和原因见文末的[实现说明](#实现说明)。

## 目录结构

```
├── index.html                  # 站点入口：展示 + 就地编辑，纯静态单文件
├── links.json                  # 链接与分类（唯一需要维护的数据文件，已按拼音排序）
├── favicon.svg                 # 站点图标（手绘的卡片网格 SVG）
├── .nojekyll                   # 关掉 GitHub Pages 的 Jekyll 构建，原样发布文件
├── AGENTS.md                   # AI 协作约定（标准、取舍、自检）
└── README.md
```

## links.json 格式

```json
{
  "categories": [
    {
      "name": "AI模型",
      "icon": "🤖",
      "links": [
        {"url": "https://chat.deepseek.com/", "name": "DeepSeek"},
        {"url": "https://www.bilibili.com/", "name": "哔哩哔哩", "icon": "https://www.bilibili.com/favicon.ico"},
        "https://example.com/"
      ]
    }
  ]
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `icon`（分类） | 选填 | 一个 Emoji（如 💼），显示在分类标题与左侧导航前 |
| `url` | ✅ | 链接地址 |
| `name` | 选填 | 显示名字，不写则显示域名 |
| `icon`（链接） | 选填 | 手动指定图标地址（优先级最高），见下文图标机制 |

- 只写 URL 字符串也合法，等价于 `{"url": "..."}`。
- 分类和链接的显示顺序不用管：页面按拼音自动排序，编辑模式保存时也会把 `links.json` 重排成同一顺序。

## 页面特性

- **搜索**：实时匹配名字、网址、全拼与拼音首字母
- **侧边导航**：默认收起（点顶栏 ☰ 展开）；点击分类平滑滚动，滚动时自动高亮当前分类
- **就地编辑**：顶栏 ✎ 进入编辑模式，点任意卡片直接改网址/名称/图标，分类名旁的「改名」改分类，「+ 链接」「+ 添加分类」增条目；改完底部「保存并部署」经 GitHub API 提交，约 1 分钟后生效
- **分类图标**：每个分类可配一个 Emoji（`icon` 字段，如 💼）；顶栏的菜单/搜索/编辑也用字符图标；站点 favicon 是静态文件 [favicon.svg](favicon.svg)，手绘的 2×2 卡片网格，颜色取浏览器系统色（`CanvasText` + `AccentColor`），随系统明暗与强调色自动切换
- **暗色模式**：使用浏览器系统颜色（`Canvas` / `Field` / `CanvasText` / `AccentColor`），自动跟随系统明暗与强调色
- **图标加载链**（逐级兜底）：
  1. `icon` 字段手动指定（有则优先尝试，失败再走 favicon.im）
  2. [favicon.im](https://favicon.im) 的 `https://favicon.im/{域名}?larger=true&throw-error-on-404=true`（缺失时返回 404 而不是默认占位图）
  3. 首字母回退块
- 图标懒加载：卡片接近视口时才发起请求，候选结果会缓存复用；favicon.im 响应带约 7 天缓存头，重复访问基本零请求

## 维护

- **在线编辑（推荐）**：主页点顶栏 ✎ 进入编辑模式。首次会要求粘贴一个细粒度 PAT（只授权本仓库 Contents 读写），之后点卡片就能改那一条，改过的数量显示在底部，点「保存并部署」提交并按拼音重排，无需本地 git；没设令牌时进不了编辑模式，会先弹出设置窗
- **加链接**：编辑模式下点对应分类的「+ 链接」，填网址即可
- **换分类图标**：编辑模式下点分类的「改名」，图标填任意 Emoji，如 🎮（Windows 用 `Win` + `.` 输入）
- **图标不对**（例如服务商返回了 App 图标）：把 `icon` 换成正确的 URL
- **手动改动后**：推送到 main，GitHub Pages 自动发布；图标若显示旧图，Ctrl+F5 强制刷新（浏览器缓存约 7 天）
- **复刻 / 改名都不用改代码**：读写哪个仓库、页脚链接指向哪里，都由当前网址推导（`<owner>.github.io` 用户页取域名，项目页取路径首段）。只有自定义域名或本地打开这种推不出来的情况，才需要点「设置」填一次 `owner/name`（也可以在网址后加 `?repo=owner/name`），会记在该浏览器里

## 致谢

- [pinyin-pro](https://github.com/zh-lx/pinyin-pro) - 中文/英文混合名称的拼音排序（页面渲染与保存重排）
- [favicon.im](https://favicon.im) - 站点图标服务
- [unpkg](https://unpkg.com) - pinyin-pro 的 CDN 分发

## 实现说明

本节记录“为什么这样写”。代码里不写注释，非显然的取舍集中在这里；改行为时同步更新。

<details>
<summary>展开：index.html / links.json / favicon.svg 的关键取舍</summary>

### index.html

- **单文件、无构建**：展示、搜索、编辑全都内联在一个页面里，复制 `index.html`、`links.json`、`favicon.svg` 就能跑；不引入打包器、框架或依赖链。
- **系统色 + `color-scheme`**：`Canvas` / `Field` / `CanvasText` / `AccentColor` 自动跟随系统明暗与强调色，不维护主题表；`color-mix` 用来做半透明边框、阴影和遮罩。
- **尽早声明深浅色**：`<head>` 里一段小脚本把 `html[data-theme]` 同步成 `dark` / `light`（跟随 `prefers-color-scheme`，切换时更新）。除了给样式用，主要是给 Dark Reader 这类扩展的"这页有没有暗色"检测提供一个**不依赖布局**的标记——它只认 `html[data-theme="dark"]`、`.dark` 类或严格的 `color-scheme: dark`；都没有就去量像素，冷启动时可能量到尚未上样式的白底而误判，于是整站被重绘。实测本页在深色下会被判为"自带暗色"而跳过。
- **挡住首帧白闪**：`<head>` 里的 `<meta name="color-scheme" content="light dark">` 和 CSS 的 `color-scheme` 一起声明深浅两套，浏览器在样式解析前就知道该用哪套。页面不处理第三方强制深色扩展（Dark Reader 之类），需要时在扩展里对该站关闭。
- **唯一断点 `56.25em`**：默认 16px 下等于 900px；用 `em` 是为了跟随用户默认字号缩放。手机抽屉和桌面常驻只是 CSS 里的两种形态，JS 只读 `--nav-mode`，不在两边各写一份断点。
- **`--headerh` / `--navw` 由 JS 实测**：顶栏高度用 `ResizeObserver` 监听 `header` 的 border-box，盒子一变就重算（padding、字号、换行引起的尺寸变化都不会漏），不依赖 `resize` 事件；侧栏宽度只增不减，搜索过滤时不会抖动。
- **排序用 `pyKey`**：pinyin-pro 转写后去声调、转小写、去掉非字母数字，得到纯 ASCII key，中英文按读音混排；pinyin-pro 用 unpkg 裸地址、不锁版本（项目追新，见 AGENTS §1），并动态异步加载：首屏先按文件顺序显示，脚本到达后再重排一次，加载失败或挂起时退回原文匹配与文件顺序，不阻塞首屏。
- **链接协议白名单**：`links.json` 视为不可信输入，只有 `http(s)` 开头的地址才会渲染成卡片，其它协议直接跳过，避免 `javascript:` 之类混进 `href`。
- **搜索防抖 200ms**：避免每次按键都全量重绘；匹配范围包括名字、URL、全拼和拼音首字母。
- **图标三级链**：手动 `icon` → favicon.im（带 `throw-error-on-404=true`，避免拿到默认占位图）→ 首字母块。先用 `Image` 预探测并缓存结果，失败不缓存以便重试；`IntersectionObserver` 提前 200px 加载。搜索重绘后旧卡片的探测回调会用 `isConnected` 提前退出，避免脱离文档的节点报错。
- **侧栏单状态 `nav-open`**：按钮的 `aria-expanded` 同步；Esc 和遮罩都能关闭；抽屉模式点完分类自动收起，桌面常驻则保留。滚动高亮用 `IntersectionObserver` 的中间判定带，避免顶部/底部误判；页面滚到底部时直接把最后一个分类设为高亮，补上判定带在页尾失效的情况。
- **仓库链接只由网址推导**：`*.github.io` 用户页取域名、项目页取路径首段，自定义域名用设置里存过的 `nav-admin-repo`；推不出来就移除链接，避免指向别人的仓库。这样复刻或改名都不用改代码。
- **卡片新标签打开**：`target="_blank"` 配 `rel="noopener noreferrer"`，避免新页面拿到 `window.opener`。

### 编辑模式（同一页）

- **入口就是那个 ✎**：一个 `html.editing` 类驱动所有编辑态；进入前先查令牌，没有就弹设置窗并拒绝进入，避免“能改不能存”。
- **就地编辑**：点卡片弹出原生 `<dialog>`，字段预填当前值；分类标题旁「改名」改分类。原生 dialog 自带焦点约束、Esc 关闭和 `::backdrop`，不用手写键盘逻辑。
- **校验在提交时做**：`safeUrl()` 拦掉非 `http(s)`，错误留在小窗里、不关闭对话框，和首页渲染用的是同一个白名单。
- **空分类也渲染**：编辑模式下分类为空时照样显示（带「+ 链接」），否则新建完看不到东西；只有输入搜索词时才隐藏空分类。
- **脏数据与放弃**：底部显示「已修改 N 项」；退出编辑时用进入编辑时的深拷贝快照还原，不发请求；点「放弃」则重新 `fetch("links.json")` 覆盖内存状态。两者都先 `confirm`，保存成功后快照同步为已提交数据。
- **保存**：用与渲染相同的 `withKey` / `pyKey` 重排分类和链接（pinyin-pro 没加载时跳过排序，避免用 fallback 顺序覆盖文件），2 空格缩进 + 末尾换行，提交信息固定 `通过主页编辑更新 links.json`；PUT 必带 `sha`，遇到 409 保留旧 `sha`，提示点「放弃」重新载入，避免覆盖线上。
- **令牌与仓库**：细粒度 PAT 只存 `localStorage`（`nav-admin-token`），页面本身只 `fetch("links.json")`，不依赖 API；仓库识别优先级 `?repo=` → `localStorage` → `*.github.io` 推导 → 空，前两者都要过 `owner/name` 校验；设置窗同时填令牌和仓库时，先存令牌再 `reload()`。
- **部署轮询**：提交后最多轮询 24 次、每次 5 秒，查不到状态就提示“稍后刷新”，不阻塞保存。
- **颜色跟随系统**：主按钮文字用 `AccentColorText`，错误/危险态用 `--alert`（`AccentColor` 与 `CanvasText` 混合），不写死 `#fff` / `#e11d48`。
- **Base64 与 UTF-8**：用原生 `TextEncoder` 把字符串转成 UTF-8 字节再 `btoa`，不再用已废弃的 `escape` / `unescape`（Annex B 遗留物）。

- **无障碍细节**：三个 `<dialog>` 都用 `aria-labelledby` 指向自己的 `<h2>`（读屏会念出“编辑链接”而不是笼统的“对话框”）；状态区空时不再 `display: none`，而是靠 `:not(:empty)` 给内边距，避免 `role="status"` 被移出无障碍树而漏播报；编辑保存状态同样带 `role="status"`，提交与部署结果会被播报；侧栏高亮同时带 `aria-current="true"`；抽屉遮罩是装饰层，标了 `aria-hidden="true"`。
- **渐进的现代 API**：断点判断用 `matchMedia("(min-width: 56.25em)")` 而不是读 `--nav-mode` 的计算值（值在 CSS 和 JS 各写一次，改要同步）；卡片图标带 `width`/`height` 让浏览器在图片到达前就留好位置；`<meta name="theme-color">` 由 JS 从 `body` 的计算背景色同步，深浅色切换时跟着变，不写死颜色。
- **尊重减少动效**：`prefers-reduced-motion: reduce` 下关掉 `body` / `main` / 侧栏 / 卡片的过渡和 hover 位移，分类跳转也从 `smooth` 换成 `auto`。

### links.json

- **唯一数据文件**：分类和链接按拼音序保存；编辑保存时重排；页面加载时再排一次，手工改乱也不影响显示。
- **字符串链接兼容**：`"https://..."` 等价于 `{ "url": "..." }`，解析时必须继续支持。
- **格式稳定**：2 空格缩进 + 末尾换行，减少无意义 diff。

### favicon.svg

- **2×2 卡片网格**：对应站点的分类卡片；左上角用强调色标记“当前分类”，其余 50% 透明。
- **系统色**：`CanvasText` + `AccentColor`，随系统明暗和强调色变化；`color-scheme: light dark` 让 SVG 也参与配色。

</details>
