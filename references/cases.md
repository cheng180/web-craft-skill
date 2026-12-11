# 案例库：从镜像复刻到精修交付

> 案例全部来自同一个真实项目（Fish Vision，`cheng180/fish`）。不展示第三方截图/素材；
> 记录重点不是“做出来多好看”，而是**为什么这么做、哪里翻车、下次怎么判断**。

| # | 案例 | 来源/路线 | 交付 | 最值得学 |
|---|---|---|---|---|
| 1 | 雪山 3D 首页（igloo 参考） | 第三方参考 → 镜像研究 + 参数重实现/有限改造 | `apps/web/public/home.html` + App3D bundle | 保留滚动叙事；3D 资源与 vendor bundle 边界 |
| 2 | 记录脊柱 `/records`（activetheory 镜像直改） | 第三方参考 → 镜像直改 | `public/spine/` + bridge + 全屏 iframe | 先一模一样再改；运行时贴图补抓；postMessage |
| 3 | 分析等待页（暗色雪山 + 3D 鱼 + 进度） | 原创/参考 tripo3D 的等待界面 | `AnalysisPage` + `FishSwimCanvas` | 状态机、进度可信、3D 背景不抢内容 |
| 4 | 首页石头引导 / 叠加层 | 自有 3D 场景 + DOM/canvas overlay | `home-hints.js` + 下载素材 | 投影定位、避让、按对象状态、WebGL/DOM 层级 |
| 5 | 三击鱼粒子转场打磨 | 自有 WebGL + 模型点云 | `fish-swarm.js` | 可见性/对比度/方向/时间点验收 |
| 6 | BMF 海洋首页（The Sea We Breathe 镜像） | 第三方参考 → 镜像直改 + React 路由边界 | `apps/web/public/the-sea-we-breathe/**` + `SceneBackground` | 原站 WebGL 保留、软导航边界、loader/转场坑 |

---

## 案例一：igloo.inc 3D 展厅 → 雪山 3D 首页

- 参考：`https://www.igloo.inc/`（第三方，镜像只作本地对照）
- 交付：`https://github.com/cheng180/fish` 的 3D 首页，PR #56（首版）及后续迭代
- 位置：`apps/web/public/home.html`、`apps/web/public/assets/App3D-fish40.js`、`fish-entry.js`、`SceneBackground.tsx`

### 做了什么

1. 镜像 igloo 的 HTML/JS/3D 资源，本地起服务并排对照；
2. 研究滚动叙事：首屏雪山 + 冰屋 → 向下进入水下展厅 → 展品依次出现 → 最后一屏检测数据/入口；
3. **不重写整站**：保留原站的滚动、相机、字体、排版；只替换展品与品牌文案；
4. 三个展品改成鱼的体积散点雕塑：用 SDF 烘焙 64³/128³ RGBA8 体积纹理，GPU 粒子按法线/距离采样；
5. 点击鱼 3 次后进入 `/login`；最后把同一套 3D 场景用 `home.html?bg=1` 作为业务页动态雪山背景；
6. 后续把“点击鱼群转场”从实体鱼模型改成灰白粒子，再做可见性与对比度打磨（见案例五）。

### 关键参数 / 工程边界

- 体积纹理语义：**RGB = 外法线（`n*0.5+0.5`），A = 有符号距离（`dist/4+0.5`，表面=0.5）**；
- 展品交互代理：原站的 `soundControl.mesh` 用 `onClick` 累计 3 次；只在 entry 场景可见且 `progress>0.6` 时计数；
- 背景模式用 URL 参数而非第二套代码：`?bg=1` 隐藏交互/导航、锁雪山机位、iframe `pointer-events:none`；
- 业务页共用同一套背景后，`/login`、`/upload`、`/tasks` 不再各自维护背景；
- 同一页面只保留一个 3D App：删掉重复的 Three.js 实例；否则内存和上下文都会爆。

### 踩坑

| 坑 | 现象 | 修法 |
|---|---|---|
| 误读体积通道 | 展品像散点柱，没有鱼形 | RGB 是法线不是位置；A 是 SDF 不是密度 |
| 双 Three.js 实例 | `Multiple instances of Three.js`、内存暴涨 | 删除重复 bundle，抽一个共享 boot-free 入口 |
| 无头截图全黑/超时 | 25 万粒子在 SwiftShader 跑不动 | 强制 `--enable-gpu --use-angle=d3d11`，等渲染稳定再截 |
| 资源层假文件 | 公共目录出现 HTML 伪装成 JS/字体 | 校验 magic number，清理无用镜像资源 |
| 第三方素材授权 | 不能直接发布参考站素材 | 镜像只本地对照；自有页面/代码重实现；记录来源 |

### 复用规则

- **保留结构，替换内容。** 用户要的是参考站的骨架/气质，不是“从零做一个像它的东西”。
- **vendor bundle 只做最小补丁**，并记录补丁点；不要重写压缩第三方代码。
- **3D 背景与业务壳分离**：背景 iframe 只负责视觉，业务页负责交互，避免两套 React/Three 生命周期互相干扰。
- 第三方站点的“像”是设计参数层面的像，不是把源码改名发布。

---

## 案例二：activetheory.net「脊柱」→ 记录页 `/records`（镜像直改）

- 参考：`https://www.activetheory.net/`（第三方；本地镜像只作对照，仓库只保留运行必需文件）
- 交付：`/records`，PR **#62**（首版参数自实现 PR #60 被用户否决）
- 位置：`apps/web/public/spine/**`（220 files / 30.2MB）、`records-bridge.js`、`RecordsPage.tsx`

### 用户真实要求

1. 镜像 activetheory 的 Work/脊柱界面；
2. **先做到与镜像一模一样**，再改屏内文案；
3. 每块屏幕播放我们一条已分析 overlay 视频；
4. 整体调色成雪山蓝白灰，**脊柱保留原色彩**；
5. 跳过原站加载屏/首页 reel，进入后直接从脊柱记录段开始。

> 本案例最重要的教训：**“参考参数自行实现的 CSS 3D 脊柱”不是镜像直改，用户会否决。**
> 参考站给的是视觉结果，用户要的是那个结果；如果他说“镜像下来改”，默认就是镜像直改。

### 镜像直改做法

- **裁剪**到 Work 段运行必需：`app.*.js`、hydra/lib 解码库、UIL、NBArchitekt 字体、`compiled.vs`、`cms/*.json`、`media/*.jpg`、补抓的场景/PBR 贴图；不复制原站 preview/reel/music 视频（目录内音视频=0）。
- `index.html`：`<base href="/spine/">`、改标题、清空 `VIDEO_PREVIEWS`、loader 前注入 bridge；移除原站 GTM/canonical/og。
- `app.*.js` 只打 2 处补丁：点击屏幕 → `postMessage({type:'fish-spine-open-task',jobId})`；`compiled.vs` 只改 2 条 WorkItem 亮度常量，**脊柱/螺旋/粒子 shader 不动**。
- bridge：
  - 读 token → 拉报告/结果视频 blob（4 并发；历史 404 跳过）；
  - 用原站真实 CMS project 对象做模板，替换 `name/slug/clientName/description/video.url`，保留原 `uiColor/tags`；
  - 拦截 `/cms/*.json` 返回我们的数据，空媒体占位避免 404；
  - 跳过 loader/首页，按 `.FXScroll` 高度定位第 2 块屏，滚动夹在 0.03–0.972，`Router/state` 兜底 `work`；
  - 雪山冷蓝白覆盖层 + 暗角/噪点，**radial mask 中央透明**保留脊柱/屏幕原色；
  - 原站 WebGL 导航无法 DOM 删除 → 用 DOM 标题/记录数卡片遮挡；不再注入自定义右上角胶囊，保留原站原生导航。
- React 外层：`/records` 在 AppLayout 之外，全屏 iframe + 雪山 loading/失败重试；监听 `fish-spine-ready/error/open-task`，30s 超时兜底；进入时隐藏 App 的 `.scene-bg`，避免两个 WebGL 同跑。

### Bridge TypeScript 化

- bridge 源码迁到 `apps/web/src/spine/**`（约 700 行 TS），Vite lib build 输出单文件 IIFE 到 `public/spine/records-bridge.js`；
- `geometry.test.ts` 14 + `projects.test.ts` 15 个测试；全量 `test:web` 33 个；
- 等价性：注入 CSS 字符串逐字节一致；44 个行为常量/钩子一致；scrollTop=6806 / progress=0.2881 回归一致；
- 第三方压缩 `app.*.js`/shader **保持原样**，不参与 TS 构建。

### 踩坑

| 坑 | 现象 | 修法 |
|---|---|---|
| 运行时贴图漏抓 | 本地有 DOM，但脊柱完全不渲染 | 扫 `app.js`/UIL/shader 的 `assets/images/**`，补抓 147 个运行时贴图 |
| 静态改 scrollTop 不触发路由 | 停在 home/最近屏不播视频 | bridge 补 `AppState.set('Router/state','work')` + 1.8s 校验 |
| 屏内中文豆腐块 | 第三方字体无中文字形 | 屏内数据用 ASCII；中文放注入的 DOM 层 |
| 全屏白色 overlay 洗白 | 脊柱/屏幕失去原色 | 中心透明的 radial mask 覆盖 + 轻提亮；主体保持原色 |
| 无头截图挂起 | CDP 截图 15 张后断连 | SPA 内跳转 + 分批多会话 + 等站点稳定 |
| 授权与仓库体积 | 30MB 第三方镜像 | 只保留运行必需；不提交音视频；README 写明来源/授权边界 |

### 复用规则

1. **先镜像、本地对照、再最小改动。** 用户说“镜像下来做”就不要降级成“按参数自实现”。
2. HTTP 200 ≠ 跑起来；必须看 DOM/canvas/网络/console。
3. 运行时资源漏抓，优先“引用扫描 + 浏览器 Network 补抓”，不要先逆向着色器。
4. WebGL 站的数据注入优先找 CMS/fetch/路由入口；能打 1~2 个补丁就不要重写渲染。
5. 需要保留主体原色时，用带 mask 的分层覆盖，不要全屏滤镜。
6. 第三方字体缺字形时，屏内数据 ASCII，中文放 HTML overlay。
7. 工程化 bridge 用 TS + 构建产物 + 等价性测试；但 vendor 压缩代码保持原样。
8. 验收至少覆盖：首屏、脊柱多滚动位置、视频真的在播、移动端、无致命 4xx、console 异常清单。

---

## 案例三：分析等待页（暗色雪山 + 3D 鱼 + 进度）

- 交付：`AnalysisPage.tsx`、`FishSwimCanvas.tsx`、`analysis.css`
- 场景：上传视频后异步分析，可能需要几十秒到几分钟；需要一个“可信、有进展、不焦虑”的等待页。

### 做法

- 全屏暗色界面，底层复用首页动态雪山 iframe，上面加半透明暗色 veil；
- 前景透明 Three.js canvas：11 条 GLB 鱼在镜头前游动，顶点着色器加正弦摆尾；220 个浮游微光粒子；
- 中间玻璃卡：状态标题（排队/分析/完成/失败/取消）、百分比、阶段列表、`FRAMES processed/total`、`ELAPSED`；
- 完成后显示平均鱼数、抽帧数、主要鱼种、不确定检测 + 下一步 CTA；失败/取消显示 failureCode 与重新上传/查看详情；
- 每 2s 轮询任务，终态停止；`QUEUED` 用 indeterminate，不造假百分比；阶段映射与 worker 上报对齐。

### 经验

- **等待页不是装饰页**：用户要知道“系统真的在动”。阶段、帧数、耗时比纯动画更有安抚作用。
- 3D 背景必须退后：暗 veil + 低对比鱼群，不能让动画抢过进度信息。
- 失败/取消/排队都是产品状态，不能只做成功路径。
- 全屏沉浸页放在 AppLayout 外，但仍在 auth guard 内；不要为了沉浸破坏登录态。
- 开发环境还要保证 worker 自动启动，否则用户只看到 0%——这是“网页看起来对但业务不可用”的典型。

### 复用规则

- 异步页面先设计状态机：`QUEUED → RUNNING(stage) → SUCCEEDED/FAILED/CANCELLED`；
- 进度必须来自真实数据；等待时间不确定时用“阶段 + 已处理/总数”而不是假进度；
- 视觉氛围服务于“正在工作”，不是让用户盯着粒子忘记任务。

---

## 案例四：首页石头引导层——WebGL 投影 + DOM/canvas 叠加

- 交付：`apps/web/public/home-hints.js` + 下载素材 `assets/hints/*` + 字体 `assets/fonts/*`
- 场景：3D 展厅里两块可点击的石头 cube；需要在它们旁边显示卡通贴纸、CLICK HERE、箭头，并让点击体验自然。

### 做法

- 每帧用 camera 投影 cube 世界坐标，得到屏幕坐标/半径；箭头/贴纸/标签用独立 overlay canvas/DOM 定位，不硬编码坐标；
- 动态选择箭头所在侧（按屏幕剩余空间）；贴纸围绕石头按角度分布，避开箭头、标签、屏幕边缘；没有安全位置就隐藏；
- 第一块石头眼睛/钻石/骷髅，第二块眼睛/棒棒糖/骷髅；贴纸角度按实际数量动态计算；
- CLICK HERE 使用自托管 Luckiest Guy（Apache-2.0），放大字号；箭头使用下载的 Openclipart Comic Arrow（CC0）并改灰白，不自己画；
- 点击某块石头后只关闭这块的引导（`Set` 按 cube index），另一块保留并继续环绕；进入 `/portfolio/*` 项目页时全部暂时隐藏；
- 项目页的 Close 是 WebGL 内部绘制的 UI，不是 DOM；顶部 HTML 导航会挡住它 → 进入项目态隐藏导航，退出恢复。

### 踩坑与经验

| 坑 | 经验 |
|---|---|
| 自己画的箭头不好看 | 用户要“好看”时，优先找有明确许可的现成素材；自己画的矢量经常一眼假 |
| 贴纸互相重叠/出屏 | 用安全轨道/边距/避让矩形；空间不够就隐藏，不硬塞 |
| 点击一块，两块一起消失 | 状态必须按对象 id 隔离；不要全局 bool |
| 标签/箭头挡住 WebGL close | 先判断元素是 DOM 还是 canvas；WebGL UI 不能 CSS 移动时，隐藏冲突的 HTML 层 |
| 工作台返回首页变小屏 | `.fish-home` 是 `<main>`，继承全局 `main{max-width:1180px;padding...}`；固定定位也要显式重置 max-width/margin/padding |
| 第三方贴纸/字体直接发布 | 记录来源和许可证；lusion 贴纸仅本地学习/演示，对外发布需替换或取得授权 |

### 复用规则

- WebGL + DOM 叠加页：**世界坐标 → 每帧投影 → 屏幕空间布局**，不要写死坐标；
- 多个可交互对象：状态用 `Map/Set`，每个对象独立 dismissed/selected；
- 遮罩/引导层要有时机：点击后该消失的消失，该保留的保留；进入项目页整体隐藏；
- 用户说“挡住了”时，先量 `elementsFromPoint()` 和 rect，再决定移动谁；
- 下载素材也要记录许可证，并做同色系/风格统一（改色、改描边），不是直接贴原图。

---

## 案例五：三击鱼粒子转场——从“不可见”到“明显向右上飘”

- 交付：`apps/web/public/fish-swarm.js`
- 场景：展厅点击鱼 3 次 → 跳转 `/login`；用户要求“鱼模型粒子散去，全部向右上缓慢飘走”，不要实体鱼群。

### 迭代过程

1. **第一版：实体鱼群模型** → 用户不要，要求鱼模型粒子散去；
2. **透明背景粒子** → 用户看不到：灰色粒子叠在展厅亮色体积云上，几乎不可见；
3. **不透明雪山渐变背景 + 深灰粒子** → 能看见鱼形，但用户反馈“散开不明显、颜色和背景偏淡”；
4. **加深背景/粒子、加大位移、延长 hold/淡化** → 0.3s 鱼形清晰，1s 明显向右上移动，1.9s 到右上边缘。

### 最终参数（可复用）

- 模型：加载页真实 `koi.glb`，三角形面积采样 ~30,000 点；
- 背景：不透明冷灰蓝渐变（不是透明叠背景）；粒子深冷灰、尺寸加大；
- 时间线：hold ~0.6s → 散开/向右上漂移 → 2.35s 开始淡化 → 总时长 ~3.4s → 跳登录；
- 运动：水平速度 > 垂直速度，带轻微加速；整条鱼初始略偏左下，给漂移留空间；
- 验收：真实事件/真实点击，截图 0.3s/1s/1.9s；检查 console/path。

### 经验

- **用户看不清的动画等于没做**；透明效果必须考虑真实背景对比度；
- 用户说“慢一些”后又嫌“不明显”时，不是简单调速度，而是同时调：背景对比、粒子颜色/大小、hold 时长、位移方向；
- 转场效果无法读出来时，**降级成简单的淡入/色块/短过渡**比复杂但不可见更好；
- 不要让粒子飞得太快：至少给用户 0.5s 看清初始形态，1s 左右看到方向，1.5s 后离场；
- 动画验收必须多时间点截图，不能只看初始和结束。

---

## 案例六：BMF《The Sea We Breathe》镜像 → Fish Vision 海洋首页

- 来源：第三方参考站（Blue Marine Foundation 的海洋活动页）；本地镜像只作对照/学习，不发布为 BMF 产品，也不再分发其素材。
- 交付：`fish` 前端 `apps/web/public/the-sea-we-breathe/**` + React 业务页（`/login`、`/farms`、`/upload`、`/reports`）。
- 目标：不重画 BMF 的海洋 WebGL，保留原站的滚动/水景/转场，把入口改造成 Fish Vision 的三条业务路线。

### 用户真实要求

1. 首页必须像 BMF 海洋页，不要重写一套；
2. `Dive In` 之后的海洋通道/下沉转场尽量保留；
3. 三条 journey 改成「养殖场档案 / 处理分析系统 / 报告记录」；
4. 卡片转场后先登录/注册，再进对应模块；
5. 登录与业务页背景继续用 BMF 动态场景；
6. 旧版前端、后端不能删，要单独归档。

### 分步骤

1. **先全量镜像，不先改。**
   - HTML、CSS、`theme.js`/`vendor.js`、字体、音频、Draco/Basis 解码器、GLB/KTX2/EXR、`wp-content` 下的运行时资源全部落地。
   - 只抓 HTML 一定会出现「有 DOM、3D 主体不渲染」；WebGL 站的贴图/模型路径通常在 JS/shader/资源清单里。
2. **本地起服务，建立基线。**
   - 用能正确处理 `.mjs/.woff2/.ktx2/.webp` MIME 的静态服务器，不要 `python -m http.server`。
   - 验收不是 HTTP 200：看 DOM 长度、canvas 尺寸、Console 异常、Network 4xx；多个滚动位置/交互状态各截一张。
   - 首页、journeys、三个 journey 场景页分别保存基线截图。
3. **判定集成边界。**
   - 哪些页面继续是 BMF 静态镜像（首页、journeys、场景页）；
   - 哪些页面是我们自己的 React/TS 业务（登录、注册、工作台、养殖场、报告、记录）。
   - 边界写进设计文档；不要让 React 去重写 WebGL，也不要把整个旧站 iframe 塞进业务页。
4. **路由接线。**
   - Vite 的 `serve3dHome()` 直接返回 BMF 首页/路线页/场景页；React 只接管 `/login`、`/farms` 等业务路由。
   - 静态镜像内部用绝对路径 `/the-sea-we-breathe/...`，避免相对路径在深层路由下 404。
5. **品牌与文案最小替换。**
   - 只改 Logo、标题、narration、按钮文案；第三方 CSS/JS 不动。
   - 去掉 Google Fonts/jQuery 等外链，否则本地 loader 会卡在 `LOADING EXPERIENCE`。
   - 需要 Fish Vision 品牌时，用 DOM 替换/覆盖层，不要重写原站 header 结构。
6. **三条路线映射。**
   - 保留 BMF 的三张 journey 卡和 `journeysToJourney` 转场；
   - 只在卡片的 `href` 上加 `?scene=1&section=1&next=/login?next=<模块>`；
   - 卡片标题/说明按业务改，但不要改 BMF 依赖的 class（`js-ui-*`、`js-journey-title`、`js-enter-journey-btn`）。
7. **登录/注册接线。**
   - 场景页用一个常驻在 head 的 `fv-next-watch` 读 `next`，在转场约 4.8s 后跳 `/login?next=...`；Highway 软导航不会执行新页面 inline script，watcher 必须放在会一直存活的页面里。
   - 登录/注册读取 `next`，成功后进模块；带 `next` 从路线进入时，即使已有 token 也强制显示登录卡片（否则会被自动回跳跳过）。
8. **背景与转场。**
   - 业务页用 `SceneBackground` 同源 iframe 加载 BMF journey `?section=1`，按模块分配 BCH/SF/MPA 场景；
   - 隐藏原站 header/HUD/loader；首次真实点击把用户手势转给 iframe，满足 WebGL/音频的用户手势要求；
   - 不要父页面滚动背景 iframe，也不要在场景启动后无限重复点 Enter；
   - 模块切换复用统一 2.4s + 260ms 的 `runWarp`，所有页面走同一节奏；
   - 登录页 BMF 启动慢时用 canvas 海浪占位，`fish-bg-ready` 后淡出，10s 兜底，不要在整页跳转后试图延续上一个 document 的一次性转场。
9. **旧版归档。**
   - 旧 igloo 前端保留在 `/home.html`，另建 `legacy/old-frontend/` 和 `legacy/old-backend/` 快照；
   - 打 tag（如 `v1-igloo`）保留完整可回滚版本；
   - 旧版启动方式写进 README，不参与当前构建。
10. **GitHub 语言统计与仓库卫生。**
    - BMF 镜像、assets、models、旧版目录用 `.gitattributes` 的 `linguist-vendored` 标记，避免 HTML/JS 淹没 TypeScript 统计；
    - 镜像只提交运行必需文件，不提交大视频/权重；
    - 截图工具产生的 Chrome profile 用完即删，不要堆在工作区。

### 这次踩的坑（最重要）

- **BMF 的 Highway 软导航不会执行新页面里的 inline script。** 所以 `?next=` 跳转、菜单 loader 自动 enter、卡片 reveal 这类逻辑要么放在常驻 head 脚本里，要么交给父页面；放在新页面 body 的脚本在软导航后不会跑。
- **BMF 的 site loader 需要一次 Enter。** 直接打开 journeys 页不点 `.js-enter-site` 会一直停在 loading；转场结束后也可能停在 loader。菜单页需要 auto-enter（首页的 Let's Begin 不要自动点）。
- **`homeToJourneys` 不只是 CSS 动画。** `La.out` 会把 `JourneyMenu.cameraYOffset` 25→0，`La.in` 等 `AssetLoader.loaded`；镜像里 JourneyMenu 的 CSS3D UI 没绑定好时，GSAP 会抛 `Cannot read properties of undefined (reading 'opacity')`，camera 停在 25，菜单卡片永远在镜头外，只剩蓝海。
  - 正确做法是补齐 JourneyMenu 初始化/资源预加载；
  - 补不齐就回退普通跳转，**不要用强制 reload 掩盖**——那只是把 bug 换成闪一下。
- **跨 document 无法延续一次性 WebGL 转场。** 从 BMF 首页跳 React `/login` 会销毁 BMF document；登录页自己的 iframe 必须从零启动，所以会出现「先渐变、后粒子」。要么把登录/业务放进 BMF iframe（架构级改动），要么承认分离并用 canvas 占位/一次性重播。
- **旧站顶栏可能在软导航后残留。** BMF 换页只换 main，header 是全局的；Fish Vision 品牌/隐藏导航要用全局 CSS 处理，不要只写在某一页 head 里。
- **缓存会骗人。** 改了静态 HTML 后如果还是旧页面，先 Ctrl+F5 / 加 `?v=`，再查是否进了 `/home.html` legacy。
- **不要碰原站依赖的 class。** 给卡片加 `<p>`/改结构可能让 CSS3D/GSAP 的目标失效；文案/链接尽量只改文本和 href，结构保持原样。

### 验收清单

1. 首页能进入，水景/滚动正常，`Dive In` 的最终行为明确（下潜或普通跳转二选一，不半坏）。
2. 三条路线卡片能进，转场后到 `/login?next=模块`。
3. 登录/注册成功后进对应模块，不会因已有 token 跳过登录。
4. 登录页和业务页背景能出画；加载慢时有可接受的占位，不是纯蓝卡死。
5. 返回首页落到 BMF 首页，不落旧 `LandingPage`。
6. 旧版 `/home.html` 和 `legacy/` 仍可访问，tag 可回滚。
7. Console 无红色异常；关键页面 1440/768/390 截图；GitHub 语言统计以 TypeScript 为主。
---

## 跨案例规则（最值得记住的 12 条）

1. 用户给参考站 + 说“照这个/镜像下来改”，默认镜像直改；不要擅自降级成“参数自实现”。
2. 无授权第三方站镜像只作本地对照；发布物按设计参数重实现或取得授权，并记录来源。
3. 先本地并排对照，再改；HTTP 200 不等于跑起来，要看 DOM/canvas/网络。
4. 运行时资源漏抓，用引用扫描 + 浏览器 Network 补抓；不要先改渲染逻辑。
5. WebGL/3D 页只做最小补丁；vendor 压缩代码保持原样。
6. 一个页面一个 3D context；沉浸页/背景 iframe 要管理 GPU 生命周期。
7. 从世界坐标投影出屏幕位置，不硬编码；多对象状态用 id 隔离。
8. WebGL 内部按钮不是 DOM；先量层级，不能移动就隐藏冲突 HTML 层。
9. iframe 全屏被压成小屏，先查全局 `main/容器` 的 max-width/margin/padding，再显式重置。
10. 动效必须真实背景可见、方向明确、时间点可截；用户说“不明显”先加对比/位移/时长。
11. 异步页面必须有 loading/empty/error/success/disabled；不得造假进度。
12. 交付前验证 1440/768/390、无溢出、无关键 404、console 干净、`git diff` 只含要求内改动。
