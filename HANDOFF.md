# PROJECT HANDOFF — Aric Elliot · 高原影像索引

> 交接文档 · 生成于 2026-12-14（同日更新：新增「桂林」分类，全站 70 张；同日优化：可访问性状态机、键盘导航、响应式 hero、懒加载、SEO）
> 面向：接手的 AI 开发代理 / 工程师
> 请先通读「§0 30 秒速览」与「§12 已知坑」，其余按需查阅。

---

## §0 30 秒速览

| 项 | 值 |
|---|---|
| 项目性质 | 单人摄影作品集**单页网站**（无框架、无构建、无依赖） |
| 核心文件 | `index.html`（2921 行 / ~95KB，内联全部 CSS + JS） |
| 图片来源 | `photos/` 下 70 张照片 × 4 档尺寸（wall/grid/view/full）+ hero 3 档 + og + `manifest.json` |
| 站名 | **Aric Elliot**（作者名）；中文副题「高原影像索引」 |
| 线上地址 | https://aricelliot.github.io/web/ （GitHub Pages，公开） |
| 仓库 | https://github.com/aricelliot/web （public，分支 `master`） |
| 本地路径 | `E:\github\web` |
| 部署方式 | push 到 GitHub → Pages 自动重建（无需 CI 配置） |
| 原始素材 | `照片素材/`（体积大，**.gitignore 排除**，可用 `.export.py` 重新生成 `photos/`） |

**一句话**：这是一个"照片墙即网站"的作品集 —— 首页是 5 个地域分类的横向无限滚动照片墙，点分类名（手机端为「查看全部」）进入分类网格，点照片全屏查看，全部动画手写，零第三方库。

---

## §1 硬性技术约束（接手前必须知道）

1. **单文件架构**：所有 HTML / CSS / JS 都在 `index.html` 一个文件里。**不要拆成多文件**——这是刻意的决定（GitHub Pages 无法自定义缓存头，单文件少两次请求）。若确需拆分，先和用户确认。
2. **零依赖**：没有 npm / package.json / bundler。浏览器直接打开就能跑。不要引入 React、Vue、GSAP、Three.js 等。
3. **纯静态**：没有后端、没有数据库、没有接口。数据全在 `index.html` 的 `PHOTOS` 数组里（由 `photos/manifest.json` 派生，二者需保持一致）。
4. **中文优先的排版**：字体栈系统中文优先，`font-synthesis-weight: none`（避免中文字被合成加粗）。中文标题字距归零，拉丁文保留负字距。
5. **无障碍是硬指标**：全站过 WCAG AA 对比度，键盘可达，`prefers-reduced-motion` 有降级。改样式/交互时必须维持。
6. **覆盖层必须 `inert`**：`#intro` / `#catView` / `#detail` / `#about` 等隐藏时不能只设 `aria-hidden` 或 `opacity`，必须通过 `syncOverlayState()` 同时维护 `inert` 与 `aria-hidden`。详见 §4.4 与 §12 ⑫。

---

## §2 目录结构

```
E:\github\web\
├── index.html              # 全部页面（HTML + CSS + JS），核心文件
├── 404.html                # 独立 404 页（GitHub Pages 自动使用）
├── robots.txt              # 爬虫规则 + sitemap 指向
├── sitemap.xml             # 7 条 URL（首页 + 6 个 hash 路由）
├── manifest.webmanifest    # PWA 清单（name/theme/icons）
├── icons/                  # 192.png / 512.png / touch-180.png
├── photos/                 # 网站实际使用的图片（42MB）
│   ├── wall/   70 张 · 320px 宽 · q76  · 700KB  # 首页墙面格子
│   ├── grid/   70 张 · 640px 宽 · q78  · 2.4MB  # 分类页网格
│   ├── view/   70 张 · 1400px 宽 · q80 · 10.4MB  # 详情首帧
│   ├── full/   70 张 · 2200px 宽 · q85 · 27.7MB   # 放大 / 下载
│   ├── hero/   nian-14-{800,1200,1600}.jpg（开场大图，按视口/DPR 选档）
│   ├── og/     og-1200x630.jpg（社交分享封面）
│   └── manifest.json        # 70 条元数据（见 §3）
├── .export.py              # 图片批量导出脚本（Pillow）
├── .gitignore              # 排除 照片素材/、.workbuddy/、.edgeone/、系统文件
├── 照片素材/                # 原始 JPG（不入库！）按 年/西藏/贵州/青海/桂林 分目录
└── .workbuddy/memory/      # 项目历史记忆（开发过程、坑、决策），可读
```

**文件命名规则**：`{分类slug}-{两位序号}.jpg`，如 `nian-01.jpg`、`xizang-15.jpg`、`guizhou-11.jpg`、`qinghai-09.jpg`、`guilin-14.jpg`。序号从 01 开始，每个分类独立编号。

---

## §3 数据模型

### §3.1 manifest.json 条目

```json
{ "key": "nian-01", "cat": "年", "ar": 1.7778, "w": 6048, "h": 3402, "year": 2026, "c": "#2f2823" }
```

| 字段 | 含义 | 用途 |
|---|---|---|
| `key` | 唯一 id（= 文件名去扩展名） | 拼图片路径、路由 |
| `cat` | 中文分类名：年 / 西藏 / 贵州 / 青海 / 桂林 | 分组 |
| `ar` | 宽高比（w/h） | 计算格子尺寸、竖图特殊处理 |
| `w` `h` | 原图像素尺寸 | 参考（当前 JS 未用，按需） |
| `year` | EXIF 拍摄年份（可能为 `null`） | 详情页 Year 行；`null` 时该行隐藏 |
| `c` | 原图缩到 1px 的平均色（hex） | 图片未加载时的占位色（`--ph`） |

### §3.2 分类与数量

| cat | slug | 数量 |
|---|---|---|
| 年 | `nian` | 15 |
| 西藏 | `xizang` | 15 |
| 贵州 | `guizhou` | 11 |
| 青海 | `qinghai` | 15 |
| 桂林 | `guilin` | 14 |
| **合计** | | **70** |

> 注意：贵州只有 11 张（`guizhou-05` 是唯一竖幅，ar≈0.667；`guizhou-08/10/11` 为 3:2 而非 16:9）。
> 桂林 14 张全部为横幅（`guilin-01` 与 `guilin-14` 为 3:2，其余 16:9），2026 年 11 月拍摄，来源为 `G:\修好的\桂林`。

### §3.3 JS 侧数据

`index.html` 里 `var PHOTOS = [...]`（约 1328–1399 行）是**手写的 manifest 副本**（省掉一次 fetch，避免 FOUC）。**改照片必须同时改两处**：`photos/manifest.json` 和 `index.html` 的 `PHOTOS` 数组。新增分类还要同步 `CATS` / `COVERS` / `SLUGS`、head 文案与 `sitemap.xml`（清单见 §14）。

派生常量（约 1401–1426 行）：
```js
var CATS  = ['年','西藏','贵州','青海','桂林'];
var WALL  = 'photos/wall/';   // 320
var GRID  = 'photos/grid/';   // 640
var VIEW  = 'photos/view/';   // 1400
var FULL  = 'photos/full/';   // 2200
var COVERS = { '年':'nian-10', '西藏':'xizang-07', '贵州':'guizhou-01', '青海':'qinghai-09', '桂林':'guilin-03' };
// 分类封面（首页进入各分类时飞向的那张图）
var BASE_TITLE = 'Aric Elliot — 高原影像索引 · ' + CATS.join(' / ') + '（' + PHOTOS.length + ' 张）';
```

---

## §4 页面结构与状态机

### §4.1 四层视图

| 层 | DOM 元素 | 说明 |
|---|---|---|
| 开场 | `.intro` / `#introStage` / `#introMark` | 全屏字标「Aric Elliot」+ hero 图，仅首次进站播放 |
| 首页墙面 | `#stage` / `#track` | 5 分类段横向无限滚动照片墙 |
| 分类网格 | `#catView` / `#grid` | 单分类照片网格（3 列桌面 / 2 列移动） |
| 详情 | `#detail` / `#detailPhoto` / `#detailTop` | 全屏查看单张 + 缩略导轨 |
| 关于 | `#about` | 半屏浮层 |

### §4.2 状态机

```js
var view = 'index' | 'cat';   // 主状态
```
叠加状态用 `<body>` 的 class 表示：
- `is-cat` — 处于分类网格
- `is-detail` — 详情打开
- `is-about` — 关于打开

**导航栏随状态切换**：文字在两套之间切换（`Work/About` ↔ `Close`，见 `.nav` 内 `#navWork` / `#navAbout` / `#navClose`）。

### §4.3 Hash 路由（B1 重构后）

| URL | 含义 |
|---|---|
| `#/` | 首页墙面 |
| `#/nian` | 年 · 分类网格 |
| `#/nian/12` | 年 · 第 12 张详情 |
| `#/guilin` | 桂林 · 分类网格 |
| `#/about` | 关于 |

规则：
- 所有 UI 操作走 `navTo(hash)` → 浏览器 history → `applyRoute()` 统一执行。
- 内部函数带 `Raw` 后缀（`openCatRaw` / `openDetailRaw`），只被 `applyRoute` 调用，**UI 层不要直接调 Raw**。
- 从墙面直接点一张图进详情时，**不为它建分类网格**（性能优化）；返回键走 `location.replace('#')` 回首页。从分类页进的则 `history.back()`。
- `SLUGS = { '年':'nian','西藏':'xizang','贵州':'guizhou','青海':'qinghai','桂林':'guilin' }`（约 2360 行）。
- 浏览器标题由 `syncTitle()` 动态维护：首页为全站标题，分类页为「分类 · N 张 — Aric Elliot」，详情为「分类 · 03 / 14 — Aric Elliot」，关于为「关于 — Aric Elliot」。

### §4.4 覆盖层与焦点状态机（2026-12-14）

- `syncOverlayState()` 是**唯一**切换 `inert` + `aria-hidden` 的地方：根据 `isIntro`、`view === 'cat'`、`isOpen`、`about.is-open` 同时处理 `header`、`stage`、`hudCat`、`hudMode`、`catView`、`detail`、`about`、`intro`。
- 初始 HTML 中 `#catView` / `#detail` / `#about` 已带 `inert`；开场播放时 `header/stage/...` 全部在 `inert` 后面，Tab 只能到跳过按钮。
- 进入分类：焦点移到第一个 `.gcell`；退出分类：焦点回到 `lastCatOpener`（分类按钮 / 手机端分类链接）。
- 打开详情：焦点到 `#detailPhoto`，背景全部 inert；关闭后回到来源格子（`lastFocus`）。关于：焦点进 `#about`，Escape / Close / 点背景关闭后回到 `navAbout`。
- 墙面第二份循环副本用 `aria-hidden="true"`，其 cell 不带 `role/tabindex`，不进入键盘/读屏序列；只有第一份参与方向键导航。

---

## §5 图片多档策略（E1）

同一张照片导出 4 档，另有按档生成的 hero 与 og（`.export.py` 统一生成）：

| 档 | 最长边 | 质量 | 目录 | 用在哪 |
|---|---|---|---|---|
| wall | 320 | 76 | `photos/wall/` | 首页墙面格子（70 张首屏就上墙） |
| grid | 640 | 78 | `photos/grid/` | 分类页网格 |
| view | 1400 | 80 | `photos/view/` | 详情打开首帧 |
| full | 2200 | 85 | `photos/full/` | 详情放大层 / 下载 |
| hero | 800 / 1200 / 1600 | 74 | `photos/hero/` | 开场大图（`nian-14-{800,1200,1600}.jpg`，按视口/DPR 选档） |
| og | 1200×630 | 80 | `photos/og/` | 社交分享封面 |

- 全部 `progressive=True, optimize=True`。
- JS 里用 `srcset` + `sizes` 让浏览器按 DPR/视口选档；详情首帧用 `view`，`full` 加载完后 220ms 淡入替换（修硬切）。
- 开场 hero 只在「首次访客 + 首页 + 非 reduced-motion」时加载：head 的条件 preload 与 `runIntro()` 里的 `data-srcset/data-src` 同时跳过重复访问、深链和减弱动效；重复访问不会请求 `photos/hero/*`。
- 墙面（含第二份循环副本）与分类网格图片都是 `loading="lazy"`，详情图 `view` 悬停 120ms 预取、`full` 在详情落位后加载。
- **已废弃 `photos/thumb/`**（v11 删除）。JS 里 `p.thumb = p.grid` 只是兼容旧引用，新代码不要再用 `thumb`。

---

## §6 核心函数地图（`index.html`）

> 行号基于当前 `index.html`（2921 行），仅供参考，改动后会漂移。用名字定位更可靠。

### 数据与元素（PHOTOS 1328–1399；常量 1401–1426；元素/状态 1428 起）
- `PHOTOS` / `CATS` / `WALL|GRID|VIEW|FULL` / `COVERS` / `BASE_TITLE`

### 首页墙面
| 行 | 函数 | 职责 |
|---|---|---|
| 1485 | `buildIndex()` | 每分类建 `.cover-sec`（5 × 2 份，移动端 1 份）做无限循环；第二份 aria-hidden、cell 不带 role/tabindex；生成手机端 `.sec-more` |
| 1579 | `hydrateDeferred()` | `requestIdleCallback` 补第二份副本的图 |
| 1592 | `revealWall()` | 墙面入场（波浪浮现） |
| 1597 | `measure()` | 量循环周期 `W`、各段 offset |
| 1613 | `frame(now)` | rAF 主循环：`pos` 缓动跟随 `target`；脏检查 + 静止降频 4fps |
| 1656 | `paintCat(sec)` | 写当前分类标题，并同步模式按钮标签 |
| 1667 | `setCat(idx)` | 视口中心段落变化 → 切标题（`.is-near`） |
| 1691 | `announceSettled()` | 滚动停 600ms 才向 `.sr-only` 播报一次 |
| 1701 | `normDelta(e)` | 归一化 wheel 事件（deltaMode / 主导轴） |
| 1708 | `onWheel(e)` | 累积 `target`；放行 ctrl/meta/alt/shift；详情态接管翻页 |
| 1745 | `moveSpot()` | 聚光：写 `.spot` 的 2 个 CSS 变量（径向渐变跟随光标） |

### 分类网格
| 行 | 函数 | 职责 |
|---|---|---|
| 1802 | `buildGrid(si)` | 建分类网格 DOM |
| 1864 | `sizeGrid()` | 按 ar 算格子尺寸；竖图 `--fh` 取 `min(计算值, 行高*0.9)`（防溢出） |
| 1893 | `revealGrid()` | 网格波浪浮现 |
| 1911 | `openCatRaw(si)` | 进入分类（重置滚动、焦点到首格、状态机同步） |
| 1953 | `closeCatRaw(force)` | 退出分类（焦点归还 opener） |

### 详情
| 行 | 函数 | 职责 |
|---|---|---|
| 1981 | `fitRect(ar)` | 算详情图的目标 fit 矩形 |
| 1995 | `secOf(i)` | 照片索引 → 所属段 seq |
| 2001 | `buildRail(sec, activeLocal)` | 底部缩略导轨 |
| 2102 | `placePhoto(...)` | 详情图定位（FLIP 用） |
| 2108 | `paintMeta(p, local, sec)` | 详情元信息（分类/序号/地点/年份） |
| 2124 | `hideTop()` | **瞬时**隐藏全尺寸层（关闭时必须先调用，见 §12 坑 ⑦） |
| 2134 | `openDetailRaw(i, cellEl)` | 打开详情（FLIP 0.9s） |
| 2200 | `swapToFull(i)` | `view` → `full` 无缝替换 |
| 2220 | `cellFor(i)` | 照片索引 → 墙面/网格格子（关闭时飞回目标） |
| 2224 | `closeDetailRaw()` | 关闭详情（回飞 0.7s） |
| 2271 | `dismissDetail()` | 静默关闭（不飞回，直接 0.4s 淡出；切页时用） |
| 2300 | `stepTo(local)` | 详情内切换到第 local 张（带 `stepToken` 防异步过期） |
| 2337 | `step(dir)` | ±1 翻页 |

### 路由
| 行 | 函数 | 职责 |
|---|---|---|
| 2365 | `photoRoute(i)` | 照片 → hash |
| 2373 | `readRoute()` | 解析当前 hash |
| 2389 | `navTo(h)` | 统一导航入口（pushState） |
| 2397 | `applyRoute()` | **唯一执行入口**：按 hash 调各 `Raw`；消费 `pendingDetailHost` |
| 2572 | `back()` | 返回 |
| 2593 | `goHome()` | 回首页 |

### 开场动画
| 行 | 函数 | 职责 |
|---|---|---|
| 2700 | `centerPhoto()` | hero 图居中/缩放基准 |
| 2754 | `fitMark()` | 量字标宽度反推 font-size（撑满视口 1.045 倍） |
| 2761 | `buildMark()` | 逐字生成 `.ch`（每字母 3 份副本） |
| 2781 | `settleWall()` | 墙从下方升起 + 对焦 |
| 2794 | `glideBack(dur)` | `pos` 横向回位 |
| 2806 | `endIntro()` | 开场结束收尾 |
| 2822 | `startRoll()` | 重播整轮滚动 |
| 2828 | `skipIntro()` | 跳过（按钮/Esc/Enter） |
| 2837 | `runIntro()` | 开场总调度；跳过时不下载 hero；重复访问从墙面起点开始 |

### 其他
- `bindLoaded(host, img)`（2351）— **必须用参数化绑定**，别在 for 里闭包共享变量（见 §12 坑 ①）
- `preloadFull(el)`（2643）— 悬停/聚焦 120ms 预热 view
- `openAboutRaw / closeAboutRaw`（2676 / 2685）— 关于对话框状态与焦点归还

### 状态 / 交互辅助（2026-12-14 新增）
| 行 | 函数 | 职责 |
|---|---|---|
| 2027 | `setInert(el, on)` | 统一设置/移除 inert |
| 2033 | `focusEl(el, fallback)` | 安全聚焦并给出 fallback |
| 2046 | `syncTitle()` | 按首页/分类/详情/关于维护 document.title |
| 2061 | `syncModeButtons(sec)` | 维护两个视图按钮的中文 aria-label / title |
| 2074 | `syncOverlayState()` | **唯一覆盖层状态机**：inert + aria-hidden + 标题 |
| 2093 | `restoreDetailFocus()` | 详情关闭时把焦点归还来源格子 |
| 2119 | `photoLabel(p, local, total)` | 详情 alt / 对话框标签的统一文案 |
| 2430 | `setRoving(root, selector, active)` | 漫游 tabindex 工具 |
| 2439 | `spatialNext(list, current, key, wrap)` | 按几何位置算下一个格子，墙面支持回绕 |
| 2483 | `revealWallCategory(photoIndex)` | 把键盘焦点所在分类滚到视口中央 |

---

## §7 CSS 文件地图

`index.html` 内 `<style>` 按注释分节（`/* ---- 分节名 */`）：

| 行 | 分节 |
|---|---|
| 82 | `base` — `:root` CSS 变量、reset |
| 168 | `header` — 页头导航（含关于页头部渐隐 pseudo） |
| 295 | `index : covers` — 首页墙面（含手机端 `.sec-more`） |
| 431 | `intro (once)` — 开场（hero 占位） |
| 559 | `category grid` — 分类网格 |
| 634 | `hud: cat` — 分类 HUD |
| 734 | `hud: mode` — 视图切换键 |
| 762 | `scrollbar` — 自定义滚动条 |
| 784 | `detail` — 详情（桌面端也显示翻页键；`dNavCount` 仅手机） |
| 923 | `about` — 关于（可滚动，短屏顶部留白） |
| 996 | `responsive` — 1200 / 760 断点、手机顶部渐隐、滚动锁 |
| 1166 | `prefers-reduced-motion` 降级 |

---

## §8 设计系统（改样式先看这里）

```css
:root{
  --bg:   #e7e5de;   /* 纸色底 */
  --ink:  #252726;   /* 墨色主文字 */
  --ink-2: rgba(37,39,38,.78);  /* 次级文字（约 6.2:1，过 AA） */
  --ink-3: rgba(37,39,38,.68);  /* 三级文字（约 4.7:1，过 AA；不要再降） */
  --hair: rgba(37,39,38,.18);   /* 分隔线 */
  --accent: #9a4a2f;            /* 唯一的强调色：仅用于「当前状态/焦点」，不做装饰 */

  /* 动效预算（统一收在这里，改速度只改这里） */
  --t-hover: 180ms;  --t-ui: 260ms;  --t-enter: 480ms;
  --t-fly: 900ms;    --t-exit: 700ms;
}
```

**配色哲学**：纸色 + 墨色的双色系统，照片是唯一的彩色来源。强调色 `--accent` 极度克制（当前张数、焦点环、当前缩略图边框），**不要**用它做装饰性着色。

焦点环统一为 2px `--accent` + 4px offset；`.hud-cat__go` 的有效对比度也按 ink-2 × .9 保持在 4.5:1 以上，非激活 mode 图标 opacity ≥ .64。

排版：字重 400 为主，强调 500；中文标题字距 0；拉丁 masthead `-0.045em`；字体栈系统中文优先。

---

## §9 断点与响应式

| 断点 | 表现 |
|---|---|
| > 1180px | 桌面：墙面 3 列、分类网格 3 列、HUD 完整 |
| 761–1180px | 中档：分类网格 `box` 30vw |
| ≤ 760px | 移动：墙面纵向 3 列网格、分类网格 2 列、隐藏 HUD；每个分类标题下有「查看全部 N 张 →」进网格；`.topfade` 顶部渐隐常显；详情支持左右滑翻页/下滑关闭；详情/关于打开时锁定背景滚动 |

`html { overflow-x: hidden }` 兜底（防止 `figure` 默认 margin 造成横向溢出）。

---

## §10 构建：图片导出流程

### 前提
- Python 3 + Pillow：`pip install Pillow`
- 原始素材按分类放在 `照片素材/年/`、`照片素材/西藏/`、`照片素材/贵州/`、`照片素材/青海/`、`照片素材/桂林/`

### 执行
```bash
cd /e/github/web
python .export.py
```

### `.export.py` 做了什么
1. 每个分类目录下按文件名排序，过滤 `ar` 不在 0.4–3.2 的极端长图；
2. 每类均匀抽 15 张（`PER=15`；不足 15 则全取），生成 `{slug}-{01..}` 命名；
3. 依次导出 `wall/grid/view/full` 四档（见 §5 尺寸）；
4. 读 EXIF 拍摄年份（原图的 tag 36867 / 306，缺失时回退 Exif 子目录的 DateTimeOriginal）、缩到 1px 取平均色；
5. 写 `photos/manifest.json`；
6. 额外生成 hero 三档（`nian-14-800.jpg` / `nian-14-1200.jpg` / `nian-14-1600.jpg`，源 `照片素材/年/DSC_3819.jpg`）和 og 图。

> ⚠️ 导完 **必须手动同步** `index.html` 里的 `PHOTOS` 数组（脚本不会改它）。或者写个小工具自动注入。

---

## §11 部署

### GitHub Pages（当前线上主力）
- 仓库 `aricelliot/web`，分支 `master`，Pages 源 = 根目录 `/`。
- 推送到 `master` 后 Pages **自动**重新构建（约 1–2 分钟）。
- 线上：https://aricelliot.github.io/web/

```bash
cd /e/github/web
git add -A
git commit -m "说明"
git push origin master
```

> 认证：当前用的是 Classic PAT（`repo` scope）。**不要在仓库/文件里存 token**。若需 CLI 推送，临时 `git push https://<user>:<token>@github.com/aricelliot/web.git master`，推完立即 `git remote set-url` 清干净。

### EdgeOne Pages（备用，未作为正式对外入口）
- 项目名 `aricelliot-web`，Project ID `makers-zj5exjodushy`。
- CLI：`~/.workbuddy/binaries/node/cli-connector-packages/edgeone`
- 命令：`edgeone makers deploy <zip> --name aricelliot-web --token <PagesAPIToken> --json`
- ⚠️ 该 `.edgeone.cool` 预置域名是**预览域名**，必须带控制台 Preview 生成的签名参数（`?eo_time=&eo_token=`）才能访问，**不能对外分享、会过期**。要真正公开只能绑定自定义域名（国内站需实名 + 备案）。**结论：对外请用 GitHub Pages。**
- 当前 EdgeOne 上是**旧版本**（未同步后续更新）。

---

## §12 已知坑 / 血泪教训（改代码前必读）

① **for 循环里的闭包共享变量** — 用 `var` 在循环里绑事件时所有回调共享同一个变量，导致 `is-loaded` 全加到最后一个元素、网格整片空白。**必须用 `bindLoaded(host, img)` 这类参数化绑定**，并补 `img.complete && naturalWidth` 兜底（缓存命中时 `load` 可能早于监听器）。

② **`[hidden]` 在 `display:flex` 下失效** — 必须 `[hidden]{display:none!important}`。

③ **`figure` 默认 `margin:1em 40px`** — 会把移动端栅格撑出 40px 溢出。全站 figure 需清零 margin。

④ **竖图溢出** — `--fh`（图片高度）必须由 JS 按 `ar` 写入，且取 `min(计算值, 行高*0.9)`。只有 `guizhou-05`（ar 0.667）是竖图，历史上只有贵州页会重叠。

⑤ **内联 style 优先级高于 class** — `dPhoto.style.opacity='1'` 会盖过 `.detail__photo{opacity:0}`，导致关闭时照片残留。关闭收尾要 `style.opacity=''` + `transition='none'` 重置；用 `stepToken` 令牌让过期异步回调失效。

⑥ **`.spot` 径向渐变易过曝** — 要用 smoothstep 等距 stop，竖向半径 ≈ 60vh 才接近逐格调暗的观感。

⑦ **`#detailTop`（全尺寸层）关闭时残留** — 必须用 `hideTop()` 瞬时隐藏（先 `transition:none` 再摘 `.is-ready`），并在 `closeDetailRaw` / `dismissDetail` **开头**就调用；打开时飞行落位后（约 880ms）才挂它。

⑧ **`transition` 与 `transform` 同帧写入** — 若元素此前没有 transition 声明，可能直接跳变。确保先有 `transition` 再改值。

⑨ **开场字标 `.ch` 的 `line-height` 必须与 keyframe 位移一致**（如 0.88em ↔ `translateY(-.88em)`），否则滚动接缝会看到上下半个字母形成重影。

⑩ **hash 路由改造（B1）** — 单张照片路由（`#/nian/12`）**不再**顺带建分类网格；从墙面进详情的返回用 `location.replace('#')`，从分类页进的用 `history.back()`。

⑪ **`body.is-detail` 下 HUD 虽 opacity:0 但仍可点** — 需补 `pointer-events:none`（含子元素）。

⑫ **隐藏层只有 `aria-hidden` 不够** — 被隐藏的 `#catView` / `#detail` / `#about` / `#intro` 和背景区必须同时 `inert`；否则隐藏按钮/链接仍在 Tab 与读屏序列里。统一走 `syncOverlayState()`，不要在各处手写 `inert`。页头在 `is-cat` / `is-detail` / `is-about` 下的 Work/About 还要 `visibility:hidden`。

⑬ **墙面第二份循环副本会重复读屏内容** — 第二份 `.cover-sec` 必须 `aria-hidden="true"`，其 cell 不加 `role` / `tabindex`；键盘导航只查 `.cell[role="button"]`。鼠标仍可点击副本（事件委托按 `.cell`）。

⑭ **网格方向键不能用固定 ±5** — 桌面网格是按列追加的 DOM（5/5/5 等），移动端是 2 列 row-major CSS grid；统一用 `spatialNext()` 按 `getBoundingClientRect()` 几何选格。墙面回绕第二圈时要在**对侧最远**处选格：`score = primary + perp * 2.2`（此时 primary 为负），写成 `-primary` 会错误地跳到相邻格。

⑮ **hero 不要无条件预加载** — 重复访问、hash 深链、`prefers-reduced-motion` 下不应请求 `photos/hero/*`。hero 的 `srcset/src` 由 head 条件 preload + `runIntro()` 的 `data-*` 两处同时控制；三档变体由 `.export.py` 生成，缺 800/1200 会导致响应式回退到 1600。

⑯ **浮层滚动会钻到固定页头下面** — 关于页 `overflow-y:auto` 时，移动端/短屏内容会滚过固定 header。页头用 `.l-header:before` 的纸色渐隐（`z-index:-1`，必须在品牌/Close 下方），短屏 `about` 加 `padding-top:78px`；首页/分类的手机端用 `.topfade`。

---

## §13 无障碍与性能约定

**无障碍（改样式/交互必须维持）**
- 对比度：`--ink-2` 当前 `.78`（约 6.2:1），`--ink-3` 当前 `.68`（约 4.7:1）；不要把 `--ink-3` 降到 `.64` 以下（4.22:1，文字不过 AA）。焦点环 2px `--accent`。
- 键盘：墙面/网格用**漫游 tabindex**（整组一个 Tab 位，方向键按视觉方向移动；墙面左右可回绕，网格不跨边回绕）。手机端每个分类有真实 `<a class="sec-more">` 入口。
- 覆盖层统一由 `syncOverlayState()` 管理 `inert` + `aria-hidden`：详情打开时背景 `stage/hudCat/hudMode/catView` inert，焦点移到图片；关闭归还到来源格。分类焦点回 opener，关于焦点进 dialog 并归还 `navAbout`。
- 墙面第二份副本 `aria-hidden` 且 cell 不进 Tab；隐藏的页头 Work/About 用 `visibility:hidden`。
- 标题层级：`<main>` 内 sr-only `<h1>`，每分类 `h2`，分类网格 `h2`（桌面 sr-only、aria-labelledby 仍可用）；详情/关于为 `role="dialog" aria-modal="true"`。
- 播报：HUD 不用 `aria-live`，独立 `.sr-only` 区在滚动停 600ms 后播报一次。
- `prefers-reduced-motion: reduce` 直接跳过开场。
- 回归时检查：任一状态不得有「可 Tab 元素落在 `aria-hidden="true"` 且不在 `inert` 中」的泄漏（2026-12-14 回归脚本已覆盖）。

**性能**
- `frame()` 脏检查 + 静止降频到 4fps；不每帧写 transform。
- 移动端只建 1 份副本；第二份用 `requestIdleCallback` 补。
- 墙面第一/第二份与分类网格图片全部 `loading="lazy"`；hero 只在会播开场时按视口/DPR 预加载，重复访问不请求 hero。
- 分类网格图片懒加载，详情 view 悬停/聚焦 120ms 预热、full 落位后 220ms 淡入。
- 聚光只写 2 个 CSS 变量（一层 `.spot`），不是逐格写 `--dim`。

---

## §14 修改指南：常见任务怎么做

### 加一张照片
1. 原图放进对应 `照片素材/{分类}/`；
2. 跑 `python .export.py`（会重排全部序号，注意 key 会变）；
3. 把新 `photos/manifest.json` 同步进 `index.html` 的 `PHOTOS` 数组；
4. 若改变分类数量/封面，检查 `COVERS`；
5. 本地起服务看效果 → 提交推送。

### 新增一个分类（如 2026-12-14 的「桂林」）
1. `.export.py` 的 `CATS` 加 `(slug, 中文名)`，把原图放进 `照片素材/{中文名}/`，重新导出；
2. `photos/manifest.json` 与 `index.html` 的 `PHOTOS` 数组同步；
3. `index.html` 里**四处写死的分类表**都要改：`CATS`、`COVERS`、`SLUGS`，以及 head 的 `<title>` / description / OG / Twitter 文案；还有静态的「全站 N 张」与 About 里的分类叙述；
4. `sitemap.xml` 补一条 `#/{slug}`；
5. 跑 §15 回归：新分类在墙面、网格、详情和 `#/{slug}` 深链下都要正常。

### 改文案 / About
- About 内容在 `index.html` 的 `.about__inner`（约 1301–1320 行）。当前已有真实信息：`hi@aricelliot.com`、IG `@aricelliot`、Base 成都、Gear Nikon Z8。
- 站点 `<title>`、`<meta description>`、OG/Twitter 卡片、JSON-LD 在 `<head>`（约 1–80 行）。**og:image / twitter:image 必须是绝对 URL**（已改为 `https://aricelliot.github.io/web/photos/og/og-1200x630.jpg`）。
- 新增/修改首页展示：hero 三档在 `.export.py` 里生成；开场首次访问时由 head 条件 preload + `runIntro()` 加载。

### 改配色 / 排版
- 只改 `:root` 变量。改完检查所有用到 `--ink-2` 的地方对比度是否仍达标。

### 改动画速度
- 只改 `--t-*` 变量；开场时间轴在 `runIntro()` 里（硬编码的 ms 序列）。

### 本地预览
```bash
cd /e/github/web
python -m http.server 4173 --bind 127.0.0.1
# 打开 http://127.0.0.1:4173/
```
> 必须走 http（不能 `file://`），否则 `fetch`/module 行为不一致。

---

## §15 验证清单（改完必跑的回归）

- [ ] 5 个分类分别 15/15/11/15/14 张全部加载，无 404
- [ ] 桂林 14 张（其中 2 张 3:2）在墙面 / 网格 / 详情中正常，`#/guilin` 及其单张路由正常
- [ ] 首次访问开场播放，跳过按钮可见可用；重复访问/深链/减弱动效不播开场且不请求 hero
- [ ] 首页墙面横向无限循环无接缝（滚一圈回到起点）
- [ ] 点 HUD 分类按钮或手机端「查看全部」能进网格；Esc / Back 能回首页；焦点能归还
- [ ] 点任意照片 → 详情打开（FLIP 流畅），←/→ 翻页，滚轮翻页，Esc 关闭
- [ ] **关闭详情后照片无残留**（`#detailTop` 不卡住，见 §12 ⑦）
- [ ] 详情 / 关于 / 分类关闭后无隐藏层 Tab 泄漏（Escape 后焦点回到来源）
- [ ] 竖图 `guizhou-05` 在贵州网格不压相邻照片
- [ ] 1440×900 / 1920×1080 / 1280×800 / 390×844 四档无横向溢出
- [ ] 移动端：左滑/右滑翻页、下滑关闭、触控键 ≥44px；关于在 844×390 等短屏可滚动
- [ ] 键盘：Tab 顺序正确、方向键按视觉方向移动并正确回绕、详情态 `inert` 生效
- [ ] 深链 `#/guilin`、`#/guilin/3`、`#/about` 直接打开时布局/焦点/标题正确
- [ ] 控制台零报错
- [ ] `prefers-reduced-motion` 下开场跳过、动画精简

---

## §16 当前状态与待办

### 已完成
- 单文件作品集站（首页墙面 → 分类网格 → 详情 → 关于），FLIP 动画、无限循环、聚光、开场字标滚动。
- 70 张 × 4 档（wall/grid/view/full）图片管线 + hero/og，PWA manifest、404、robots、sitemap、SEO/OG 卡片、favicon。
- 2026-12-14 新增「桂林」分类 14 张（源：`G:\修好的\桂林`），全站 56 → 70 张，分类 4 → 5。
- 2026-12-14 优化：覆盖层 `inert` 状态机与焦点归还、移动端分类入口、方向键几何导航与回绕、hero 三档与条件加载、图片懒加载、动态标题、JSON-LD/OG 元数据、对比度提升、404 重做、关于页短屏滚动与头部渐隐。
- 100+ 条审稿意见（对比度、键盘、路由、性能、图片分档）已落地。
- GitHub Pages 线上运行，页面与全部图片 200。

### 待办 / 可优化
1. **EdgeOne 是旧版本**，如需同步要重新打包部署（但对外仍建议用 GitHub Pages，见 §11）。
2. **`index.html` 的 `PHOTOS` 与 `manifest.json` 需手动同步**——可写个注入脚本消除这个重复。
3. CSS/JS 未拆外链（I4 刻意保留，理由见 §1）。
4. 照片无真实「地点」数据，详情 Place 行当前自动隐藏；如有 EXIF GPS 可补齐。
5. 可考虑加一个真正的图片下载/原图链接（现在 `full` 档即最大）。

### 本地 git 状态
- 仓库位于 `E:\github\web`，分支 `master`，`origin` = https://github.com/aricelliot/web.git。
- 最新提交用 `git log -1` 查看；工作区应与 `origin/master` 保持同步，推送后 GitHub Pages 自动重建（见 §11）。

---

*文档结束。有疑问先查 `.workbuddy/memory/` 下的历史日志（2026-10-19 ~ 10-22），里面有每次迭代的详细决策与踩坑记录。*
