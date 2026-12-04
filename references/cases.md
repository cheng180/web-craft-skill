# 案例库：两个真实交付的完整过程

> 两个案例都来自同一个项目（Fish Vision，仓库 `cheng180/fish`）：一个把 igloo.inc 的 3D 展厅变成自己的首页，一个把 activetheory.net 的「脊柱」界面变成自己的记录页。
> 记录重点不是“做出来多好看”，而是**镜像 → 研究 → 按设计参数重实现 → 验收**这条流程里容易踩的坑。

---

## 案例一：igloo.inc 3D 展厅 → Fish Vision 3D 首页

- 参考站点：`https://www.igloo.inc/`（无授权第三方站点，按本 skill 规则：镜像只作本地对照参考，交付按设计参数自行实现/改造）
- 交付仓库：`https://github.com/cheng180/fish`，PR #56（已合并）
- 交付位置：`apps/web/public/home.html` + `apps/web/public/assets/`（3D 引擎与模型资源）+ `apps/web/src/components/SceneBackground.tsx`
- 关键文件：`scripts/bake-fish-volumes.py`、`apps/web/public/fish-entry.js`、`apps/web/src/layouts/AppLayout.tsx`

### 做了什么

1. 用本 skill 的镜像流程把 igloo 站点与 3D 资源抓到本地（3D 引擎、DRACO 压缩的模型、贴图、字体）；
2. 本地起服务对照原站，研究它的滚动节奏：首屏雪山 + 冰屋 → 向下滚动进入水下展厅 → 展厅里 n 个展品依次出现 → 最后是鱼的“检测数据”；
3. **不重写整站**：保留原站的滚动叙事、相机运动、字体与排版，只替换展品内容；
4. 三个展品改成鱼的体积粒子雕塑：用 SDF 从鱼网格烘焙 64³/128³ RGBA8 体积纹理，GPU 粒子按 SDF 采样渲染（15 万 → 25 万粒子）；
5. 在展厅里**点击鱼 3 次**进入 `/login`；首屏与展厅文案替换为 Fish Vision 自己的介绍；
6. 把整个 3D 场景复用为业务页背景：`SceneBackground` 用同源 iframe 加载 `home.html?bg=1&debug=1`，隐藏导航与鱼入口、锁定雪山机位缓慢移动，并统一播放背景音乐。

### 关键参数 / 技巧

- 体积纹理语义：**RGB = 外法线（`n*0.5+0.5`），A = 有符号距离（`dist/4+0.5`，表面=0.5）**；
- 烘焙脚本从 `scripts/fish-volume-models/` 的鱼网格生成体积，输出到 `apps/web/public/assets/images/volumes/`；
- 背景模式用 URL 参数而不是第二套代码：`?bg=1` 时隐藏交互层、把相机锁在 snow base 1.0 ± 0.45 之间、`pointer-events:none`；
- 无头验收必须用真 GPU：`--headless=new --enable-gpu --use-angle=d3d11`，SwiftShader 跑 25 万粒子会慢到截图超时；
- 业务页统一背景后，`/login`、`/upload`、`/tasks` 都不再单独做背景，减少维护面。

### 踩过的坑

| 坑 | 现象 | 修法 |
|---|---|---|
| 误读体积通道 | 展品渲染成一团散点，没有鱼形 | RGB 是法线不是位置；A 是 SDF 不是密度 |
| 双 Three.js 实例 | 控制台 `Multiple instances of Three.js being imported`，内存暴涨 | 删掉重复的 App3D/index bundle，抽一个 boot-free 的 `index-fish-shared.js` |
| 无头性能 | 截图全黑/超时 | 强制 GPU + ANGLE d3d11；等待渲染稳定再截图 |
| 资源层混入假文件 | 公共目录出现 52 个 HTML 内容伪装成 JS/字体 | 逐个校验 magic number，清理后 50.9MB → 28.5MB |
| 镜像资源含第三方授权内容 | 不能直接发布 | 仅本地参照，页面与代码按参数重写；第三方来源写入 README |

---

## 案例二：activetheory.net「脊柱」→ Fish Vision 记录页 `/records`（镜像直改）

- 参考站点：`https://www.activetheory.net/`（无授权第三方站点）
- 交付仓库：`https://github.com/cheng180/fish`，PR **#62**（已合并；`apps/web/public/spine/` + `records-bridge.js` + 全屏 iframe 页面）
- 交付位置：`apps/web/public/spine/**`（220 files / 30.2MB）、`apps/web/src/pages/RecordsPage.tsx`
- 研究产物（不提交仓库）：本地完整镜像 `D:\deepfish\activetheory-mirror`（88 files / 55.5MB）、多滚动位置截图、实现规格 `D:\deepfish\tmp-logs\activetheory-spec.md`
- **重要教训**：PR #60 一开始做的是“按研究参数自行实现的 CSS 3D 脊柱”，被用户明确否决：“不要参考他自实现，用镜像之后先做一模一样的然后修改文案”。最终按本 skill 的核心原则（镜像 → 本地启动 → 在镜像代码上定点改）交付为 PR #62。

### 用户最终要求

1. 镜像 activetheory.net 的 Work/脊柱界面到我们仓库，**先与镜像一致**，再改里面的文案；
2. 接口只对接一件事：每块屏幕**播放我们一条已分析 overlay 视频**；
3. 整体调色成雪山蓝白灰色系，**脊柱保留原色彩**；
4. 不需要原站加载屏/首页 reel，进入后直接从脊柱记录段开始。

### 镜像直改做法

- **裁剪镜像**到 `apps/web/public/spine/`：只保留 Work 段必需的 `app.*.js`、hydra/lib 解码库、UIL、NBArchitekt 字体、`compiled.vs`、`cms/*.json`（模板）、`media/*.jpg` 与补抓的场景贴图；**不复制** preview/reel/music 视频（目录内音视频文件数=0）。
- `index.html`：`<base href="/spine/">`、改标题、清空 `window.VIDEO_PREVIEWS`、在 app loader 前插入 `records-bridge.js`；删除原站 GTM/canonical/og。
- `app.*.js` 只打 2 处补丁：点击屏幕从“打开原站项目详情”改为 `postMessage({type:'fish-spine-open-task', jobId})`；`compiled.vs` 只调 2 条 WorkItem 亮度常量让检测框可辨，**脊柱/螺旋/粒子 shader 不动**。
- `records-bridge.js`（注入层）：
  - 读 `localStorage['fish.accessToken']` → `GET /api/v1/reports?page=1&pageSize=30` 过滤 `SUCCEEDED` → 逐条 `result-video` 取 blob（4 并发；历史 404 跳过）；
  - 用镜像 CMS 的真实 project 对象做模板，覆盖 `name/slug/clientName/description/priority/video.url=blob:`，保留 `uiColor/tags` 等原字段——屏内文案是我们内容，脊柱材质颜色还是原站的；
  - 拦截 `window.fetch` 的 `/cms/*.json` 返回我们的数据、`/assets/video|music/**` 返回空媒体占位，避免 404；
  - 跳过 loader/首页：读 `.FXScroll` 各页高度，自动定位“第 2 块屏居中”（7 条记录时 workProgress≈0.288，1600×900 scrollTop≈6806），把滚动夹在 0.03–0.972；`Router/state` 兜底 `work`；
  - 雪山色系：冷蓝白 `#c3d3e2~#f4f9fd` 覆盖层 + 暗角 + 噪点 + 画布轻微提亮，**用 radial mask 让中央脊柱/屏幕保留原材质颜色**，避免整体洗白；
  - DOM 页头/返回链接/记录数卡片遮挡原站导航与 AI 菜单（WebGL 导航无法 DOM 删除）。
- React 外层：`/records` 在 `AppLayout` 之外，全屏 iframe + 雪山 loading/失败重试；`postMessage` 三消息（ready/error/open-task），点击屏幕跳 `/tasks/:jobId`。

### 镜像与运行时的坑

| 坑 | 现象 | 修法 |
|---|---|---|
| 首轮镜像漏动态贴图 | 本地镜像里脊柱材质缺图，**脊柱完全不渲染**（只有屏幕） | `assets/images/pbr/*`、`_scenelayout/*` 等 147 个图片是运行时经 shader/资源清单加载的，镜像脚本没抓到；扫描 `app.js`/UIL/`compiled.vs` 里的 `assets/images/**` 引用后从原站补抓，脊柱恢复 |
| 静态镜像能跑但停在 home | 画面只有屏幕、最近屏不播视频 | 原站 `Router/state` 依赖 FXScroll 的 view-change 事件；直接改 `scrollTop` 不触发 → bridge 补 `AppState.set('Router/state','work')` + 1.8s 兜底校验 |
| 屏内中文豆腐块 | 标题/客户名缺字形 | NBArchitekt 字体无中文字形 → 屏内用 ASCII（GAOYOUHU/E386…），中文只放注入的 DOM 层 |
| 全局白色 overlay 洗掉本体颜色 | 脊柱/屏幕也被洗白，失去原色彩 | 改为“中心透明”的 radial mask 覆盖层 + 轻微画布提亮，脊柱与屏幕保持原色 |
| 无头验收截图挂起/断连 | `Page.captureScreenshot` 不返回、15 张后 CDP 断开 | 截图用 SPA 内跳转而不是整页重载；分批多会话截图；等站点 25s 稳定 |
| 授权与仓库体积 | 30MB 第三方镜像进仓库 | 用户明确要求镜像直改：只保留运行必需文件、**不提交原站音视频**、README 写明“仅本地学习对照、对外发布需替换素材或取得授权”；体积问题在报告中写明 |
| base href / 绝对路径 | 资源 404 | 镜像入口 `<base href="/spine/">`；app 里根绝对路径 `/cms/...` 交给 bridge 拦截 |
| 原站 loader 前 10–15s | 进入先看到原站启动动画 | React 外层用雪山 loading 盖到 bridge ready；原站在 iframe 内继续加载但不影响 |

### 复用清单（面对“把这个站镜像下来改成我们的页面”类需求）

1. **先镜像、再最小改动**。用户说“镜像下来做成我们页面”，默认就是镜像直改；除非用户明确说“重做一版”，不要自动降级成“按参数自实现”。本案例 PR #60 的教训就是这么来的。
2. 镜像后先本地起服务 + 多滚动位置截图对照；**看 HTTP 200 不等于跑起来**，必须看 DOM/canvas/网络 4xx。
3. 镜像漏层优先用“资源引用扫描 + 浏览器 Network”补抓，尤其是运行时才加载的贴图/几何/字体。
4. WebGL 站的数据注入优先找 CMS/fetch/路由/配置入口，不要急着逆向着色器；本案例只补 1 处点击逻辑 + 2 条亮度常量。
5. 保留主体原色时，用“带 mask 的分层覆盖”而不是全屏滤镜；整体色系只改覆盖层和 UI。
6. 屏内字体缺字形时，屏内数据用 ASCII/拉丁，中文放 HTML overlay。
7. 第三方站点的授权边界按本 skill 第 1 节说明一次并记录风险；用户坚持直改时，控制仓库只保留运行必需文件、不提交音视频，README 写清来源与用途。
8. 交付验收至少覆盖：首屏、脊柱段多个滚动位置、视频 actually playing、移动端、无致命 4xx、控制台异常清单。