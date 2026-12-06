# 镜像与改造的常见坑

## 抓取阶段

**中文乱码**
`Invoke-WebRequest` 的 `.Content` 在 PS 5.1 下按 ANSI 解码。必须拿字节自己转：
```powershell
$bytes = $wc.DownloadData($url)
$text  = [System.Text.Encoding]::UTF8.GetString($bytes)
```

**只抓了 HTML，页面一片空白**
列表/画廊/文章多半来自 `fetch('/api/...')`。把 JSON 响应存成**无扩展名文件**放到对应路径，
静态服务器就会按原路径返回，页面立刻恢复。

**图片外链 403/418**
防盗链站点（豆瓣 `img*.doubanio.com` 只放行自家 Referer）在 `localhost` 或自己域名下必然失败。
两条路：
1. 落地本地（推荐）：带上对方站点的 Referer 下载，`<img src>` 改本地路径
2. 加 `referrerpolicy="no-referrer"` —— 注意有些站点对"无 Referer"更狠（豆瓣返回 418），别想当然

**Cloudflare 注入**
`/cdn-cgi/scripts/*/email-decode.min.js`、`static.cloudflareinsights.com/beacon.min.js`
是运行时注入的第三方脚本，不用抓，抓了也用不上。

**无限抓取**
同域资源用 `HashSet` 去重 + `MaxAssets` 上限；别跟着外链爬出去。

**视频被抓到了，但播放时还在打原站 CDN**
只下载不重写的话，`video.js` 里写死的 `https://cdn.xxx/vod/a.mp4` 仍然是外网地址——
文件在本地躺着，页面却还去请求别人。`mirror.ps1` 默认会把下载成功的绝对地址
批量换成 `/_ext/<host>/...`，需要保留原样时加 `-NoRewrite`。

自查：
```bash
grep -rn "https://.*\.mp4" mirror/assets/js/ mirror/*.html
```
还有命中就是没重写到。

**一个视频都没抓到**
两个原因，前者占九成：
1. 视频在独立 CDN（阿里云 OSS / 七牛 / 淘宝云视频 / mux）——按"同域"过滤会被整批挡掉。
   **媒体必须允许跨域**，这是 `mirror.ps1` 的默认行为
2. 地址是运行时拼接或带签名的（`/vod/${id}.mp4?sign=...&expires=...`），静态抓不到，
   只能等签名过期前手工补

**m3u8 只有索引，播放不了**
`.m3u8/.mpd` 是播放列表，真正的数据在 `.ts/.m4s` 分片里（动辄几百上千个）。
要完整离线播放，用 ffmpeg 拉流重封装：

```bash
ffmpeg -i "https://example.com/playlist.m3u8" -c copy -bsf:a aac_adtstoasc out.mp4
```

**视频太大 / 磁盘被塞满**
`-MaxMediaMB` 控制单个媒体上限（默认 200），超限的会跳过并写进 `_skipped-media.txt`；
`-SkipMedia` 整个关掉媒体下载。普通资源另有 `-MaxAssetMB`（默认 30），
防止类似 6 MB 巨型 SVG 这种意外。

**字体 / 图片全部 404，但页面看起来没问题**
先怀疑**自己解析错了**，再怀疑源站：

- CSS 里的 `url('../fonts/a.woff2')` 是相对 **CSS 文件自身**解析的，不是站点根。
  拿站点根去拼会得到一个规规矩矩的 404，而且报错看起来非常"合理"
- 引用所在文件在 `/assets/css/main.css`，实际地址就是 `/assets/fonts/a.woff2`

确认方法：浏览器里看 Network 面板请求的是什么路径，照着那个路径手工请求一次。
源站确实 404 的情况也有（CSS 声明了 `@font-face` 却没部署字体文件），
那就从系统字体栈兜底：

```css
font-family: "Montserrat", system-ui, -apple-system, "PingFang SC", sans-serif;
```

## 启动阶段

**`.webp` 显示不出来**
`python -m http.server` 可能不给 `.webp` 正确的 MIME。用 `scripts/serve.py`。

**API 返回 404 或 HTML**
Python 的 `SimpleHTTPRequestHandler` 对无扩展名文件默认 `application/octet-stream`，
`fetch().json()` 仍能解析；但如果服务器返回的是 SPA 的 `index.html`，就会解析失败。
用 `serve.py` 的 `ext == ""` → `application/json` 分支。

**POST 接口必然失效**
登录、访客计数、表单提交在静态镜像里一定挂。提前说明这是预期降级，不要试图伪造。

## 改造阶段

**后台标签页里页面卡在加载幕帘**
很多站点的开场动画用 `requestAnimationFrame` 驱动。标签页在后台时 rAF 不推进，
幕帘永远不消失，`body.loading { overflow: hidden }` 会让页面彻底无法滚动。

修法：加超时兜底。
```js
window.setTimeout(finish, 2600);   // rAF 不推进时也能收场
```

**动效脚本一旦抛错，整页隐形**
如果初始态是 `opacity: 0`（靠 JS 加 class 才显示），脚本挂了就是白屏但 DOM 正常。
两层兜底：
1. `<head>` 里内联 `document.documentElement.classList.add('js')`，
   CSS 写成 `html.js .rv:not(.on) { opacity: 0 }` —— JS 不可用时不隐藏
2. 末尾超时兜底：3.5s 后仍未见脚本就绪标志，给 `<html>` 加 `motion-off` 全量显示

**IntersectionObserver 在某些环境不触发**
无头浏览器 / 无渲染帧时可能一次都不回调。用 `scroll` + `getBoundingClientRect()` 判断更稳，
并且首屏要立即检查一次。

**CSS 变量改了没生效**
- 变量定义在被覆盖的 `:root` 里（多处 `:root`，后定义的赢）
- 组件里硬编码了色值，没引用变量
- 媒体查询里重新定义了同名变量

## iframe / React 外壳

**固定定位的全屏 iframe 在业务布局里变成 1180px 小屏**
`position: fixed; inset: 0` 仍会被祖先/全局样式里的 `max-width`、`margin: auto`、`padding` 影响。
典型：React 页面用 `<main class="fish-home">` 包 iframe，全局 `main { max-width:1180px; margin:auto; padding:44px 28px }` 把“全屏”压成内容列。

修法：全屏容器显式重置：

```css
.fish-home {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  max-width: none;
  margin: 0;
  padding: 0;
}
```

验收不要只看截图“像全屏”：量 `.container.getBoundingClientRect()` 和 iframe 的 rect，确认 = viewport。

**React 外层和 iframe 各跑一个 WebGL**
两个渲染循环会互相抢 GPU、拖慢加载。进入沉浸页时隐藏 App 级背景（`display:none` 或移除），退出恢复；背景 iframe 用 `pointer-events:none`。

**跨 iframe 通信失控**
固定协议：`ready / error / open-*` 三类消息；父页面只处理消息，不直接操作 iframe 内部 DOM。加 30s 超时兜底和失败重试态。

## WebGL / 叠加层

**页面上有一个按钮，但 DOM 里找不到**
它可能是 WebGL/canvas 内部绘制的 UI。用 `document.elementsFromPoint(x, y)` 检查命中栈；如果只能命中 `<canvas>`/`#webgl`，就不要试图用 CSS 移动它。

处理优先级：
1. 确认它是否真的需要移动/自定义；
2. 如果是原站自带的 close/导航，优先保留原交互；
3. 被 HTML 导航挡住时，在项目态隐藏冲突的 HTML 层，退出恢复；
4. 不要凭空注入一个假的 close 按钮替代原设计。

**WebGL 叠加层的元素位置不对**
世界坐标必须每帧经 `camera.projectionMatrix`/`matrixWorldInverse` 投影，不要写死屏幕坐标。叠加布局要避开模型、箭头、标签和屏幕边缘；空间不够就隐藏，不硬塞。

**多块石头/卡片点一个全部消失**
不要用全局 `dismissed` 布尔值。用 `Set<index>`/`Map<id, state>` 按对象隔离；进入项目页可整体隐藏，返回后只恢复未被点击的对象。

**粒子/转场“代码在跑但看不见”**
透明粒子叠在亮色/复杂背景上几乎不可见。优先：
- 加不透明/半透明渐变过渡层；
- 深背景用亮粒子、浅背景用深灰粒子；
- 增大粒子/位移/对比；
- 在 0.3s/1s/2s 截图验证，而不是只看首尾。

**动画“动了但不明显 / 太快”**
用户说慢，和用户说看不清，不是同一个问题。同时调：初始 hold（至少 0.4~1s）、方向性位移、粒子颜色/背景对比、淡化开始时间。无法读出的复杂效果，降级成清楚的淡入/色块过渡。

## 原创页面

**页面没有明显错误，但一眼像 AI 做的**
检查：
- 是否全屏紫蓝渐变、玻璃卡、每个 section 三张卡；
- 字体是否只有一个系统默认，层级靠字号硬拉；
- 间距是否随机 px、没有 4/8 节奏；
- CTA 是否满屏都是主色；
- 是否有真实内容/真实截图/具体文案。

修法见 `quality.md`：先写 6 行 brief，再定 tokens 和版式；不要继续加特效。

**用户说“不好看/不明显/太淡”**
不要解释设计选择，也不要把整页重写。复现用户看到的那一层（背景、对比、层级、作用域、时间点），做最小可见修复，再用截图/尺寸证明。

## 交付阶段


**改了品牌名但漏了残留**
批量替换后必须反向检查：
```powershell
Select-String -Path **\*.html,**\*.css,**\*.js -Pattern "旧品牌|Old_Brand|old-domain\.com"
```
链接类（`github.com/用户名`）不要动——账号名和品牌名常常不是一个东西。

**顺手优化导致 diff 爆炸**
每处改动前问一句"用户要求了吗"。没要求的：不动。
