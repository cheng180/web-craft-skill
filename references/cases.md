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

## 案例二：activetheory.net「脊柱」→ Fish Vision 记录页 `/records`

- 参考站点：`https://www.activetheory.net/`（无授权第三方站点；镜像仅供本地研究，**交付物为自有 CSS 3D 实现**，不复制代码/素材）
- 交付仓库：`https://github.com/cheng180/fish`，PR #60（已合并）
- 交付位置：`apps/web/src/pages/RecordsPage.tsx`、`apps/web/src/styles/records.css`
- 研究产物（不提交仓库）：本地镜像 `D:\deepfish\activetheory-mirror`（88 文件 / 55.5MB）、多滚动位置截图 `D:\deepfish\tmp-shots\activetheory-ref\`、实现规格 `D:\deepfish\tmp-logs\activetheory-spec.md`

### 研究出的参考参数

站点是 WebGL 实现，不是 DOM 滚动：

- 脊柱：14 块屏幕排成螺旋，半径 R≈3.8，每屏绕 Y −50°，垂直步进 0.84 世界单位；屏幕约 2.0×1.26（≈1.57 宽高比）；
- 相机：FOV 35°（移动竖屏 55°），目标点取各屏位置、朝外；滚动进度经 `smoothStep(0.06,0.94)` 映射到 13 段，相机在相邻屏之间 lerp/slerp，每帧再插值 0.2；
- 滚动：Work 段高约 1050vh（10.5 屏高），原生 1:1 wheel、无吸附；
- 入场：屏幕 scale 0→1，1200ms `easeOutQuint`，延迟 `200 + i*200`ms；UI 在 `0.05<p<0.92` 显示/隐藏；
- 视频：共用一个隐藏 `<video>`（muted/loop/autoplay/playsinline），只给离相机最近的屏 150ms 去抖切 `src`，300ms 后 500ms `easeOutSine` 淡入；其余屏用封面静帧 + tint；
- 视觉：黑底 + 青紫雾 + 噪点；40 层玻璃“脊椎柱”（每层 rotY≈22.9°）+ 彩色粒子；屏 = 视频 ×0.7 + 折射 + fresnel 彩边；
- 文字：烘焙进 1024² 屏幕纹理（交付时改成 HTML overlay，便于响应式与数据绑定）。

### 我们怎么“按参数重实现”

- 不做 WebGL 引擎复刻，改用 **CSS 3D + DOM**：
  - sticky 舞台 + `perspective: 1500px`；
  - 中间 34 段椭圆“脊椎”拼成发光柱，随滚动 `translateY/rotateX`；
  - 卡片 `delta = index*520 - localScroll`，`translateY(delta*0.62)`、`translateZ(-min(420, |delta|*0.32))`、左右交替 `translateX ±min(340,21vw)`、`rotateY ±26°`、`scale/opacity` 随距离衰减；
- 视频策略保留“懒加载 + 只拉视野附近”，但改成每张卡独立的 blob（并发小、实现简单）；
- 移动端 ≤820px 直接退化为纵向卡片列表（不做 3D）；
- 滚动用原生 window scroll + rAF 节流，不锁滚轮，保留可访问性。

### 踩过的坑

| 坑 | 现象 | 修法 |
|---|---|---|
| mirror.ps1 首轮漏资源 | 本地镜像 404 / 白屏 | 主 `app.js` 由内联 loader 注入、视频是相对路径无 `/`、CMS 是跨域 JSON（Google Storage 的 `*-dev.json`）；用浏览器 Network 请求清单补抓 |
| 站点“慢热” | 首屏 20s 内截图不稳定 | 等 ≥25s 再对照截图；用 `scrollTop`/`router` 断言位置 |
| CDP 连续截图断连 | 一次 15 张后 WebSocket 断开 | 拆成多个会话分批截图 |
| 无头截图挂起 | 整页重载 + 背景 iframe WebGL + 前景 WebGL 时 `Page.captureScreenshot` 不返回 | 截图时用 SPA 内跳转而非整页刷新；生产浏览器不受影响 |
| 横竖屏滚动公式不同 | 移动端定位偏差 | 参考站点竖屏页高换档（Work 525vh），实现时移动端直接走列表布局 |
| 第三方素材边界 | 不能把镜像/截图提交进交付仓库 | 镜像与截图放仓库外；交付只写自有代码，README 注明参考来源 |

### 复用清单（面对“滚动脊柱/3D 屏幕墙”类参考时）

1. 先镜像 + 本地起服务 + 多滚动位置截图，确认它是 WebGL 还是 DOM；
2. 把关键常量写成规格（螺旋参数、滚动公式、缓动、FOV、视频策略），不要凭感觉调；
3. 优先用 CSS 3D 做交付（DOM 文本/视频可访问、可响应式），只有材质/折射必须才上 Three.js；
4. 视频/纹理一定懒加载，且只保留视野内少数播放器；
5. 移动端给一个非 3D 的降级布局；
6. 验收至少覆盖：首屏、进入、聚焦、离开、移动端、无控制台错误；
7. 参考来源、镜像路径、不可提交清单写进交付报告/README。
