# 交付前逐项清单

改动前先 `git init && git commit`，最后用 `git diff` 逐条核对。  
更完整的视觉/动效/性能判断见 `quality.md`。

---

## A. 抓取完整性

- [ ] 入口 HTML 已落盘，UTF-8 无乱码
- [ ] 所有 `<link>` / `<script>` / `<img>` / `srcset` / `poster` 命中同域资源
- [ ] CSS 里的 `url()`、`@import`、`@font-face` 全部落地
- [ ] JS 里的 `/api/...`、`graphql`、`wp-json` 端点已识别
- [ ] API 响应存成**无扩展名**文件，路径与请求路径一致
- [ ] API 里引用的 `/uploads/`、`/media/`、`/assets/images/` 已下载
- [ ] WebGL/CMS 站的运行时资源（shader/UIL/资源清单里的贴图）已补抓
- [ ] 第三方注入脚本（Cloudflare beacon / email-decode）未抓，HTML 保留引用不报错
- [ ] 生成 `_manifest.json`，文件数与预期一致

## B. 本地运行

- [ ] `serve.py` 启动无异常
- [ ] 首页 200，CSS/JS 200
- [ ] `verify.ps1` PASS：DOM 长度正常、`img` 数量符合预期
- [ ] JS 真的跑了（class 变化、动态节点、canvas 出现）
- [ ] 控制台无红色报错
- [ ] Network 无关键 404/重复库/回源外链
- [ ] POST 类接口的失效已说明为预期降级
- [ ] 多滚动位置/关键交互各截图一次

## C. 改造正确性

- [ ] 品牌名 / 缩写 / 标题 / 页脚 / 卡片署名 全部替换
- [ ] 反向残留检查 0 命中（排除真实账号名、域名）
- [ ] 链接指向真实目标，没有 404
- [ ] 图片全部本地化，`alt` 有意义
- [ ] 图片加载失败有回退（文字占位 / `onerror`）
- [ ] 用户没要求的改动：一个都没有
- [ ] 第三方素材来源/许可证记录在 README/ATTRIBUTION

## D. 视觉与内容

- [ ] 首屏 5 秒内能读出“这是什么 + 做什么”
- [ ] 只有一个 `h1`；标题层级不跳级
- [ ] 主 CTA 同屏不超过 1 个；主次按钮可区分
- [ ] 字号阶梯清晰；正文行高 1.5~1.75；正文不过宽
- [ ] 配色有主次；正文对比度 ≥4.5:1，大字/图形 ≥3:1
- [ ] 间距有统一节奏（4/8 网格），不是随机 px
- [ ] 图片/3D 有明确主角，没有被装饰抢走
- [ ] 文案具体，没有假数据、假客户、Lorem ipsum
- [ ] 没有“AI 默认紫渐变/满屏玻璃卡/无意义光晕”

## E. 交互状态与响应式

- [ ] loading / empty / error / success / disabled / focus 都有
- [ ] loading 不是假百分比；error 能重试；empty 给下一步
- [ ] 表单错误定位到字段；按钮 disabled 与 loading 分开
- [ ] 1440 / 768 / 390 三档无横向溢出、无遮挡、无塌陷
- [ ] 长标题/长邮箱/长文件名不撑破卡片
- [ ] 点击目标 ≥44px；移动端不依赖 hover
- [ ] 键盘可达，`:focus-visible` 明显；弹层可 Esc 关闭

## F. 动效 / 3D / iframe

- [ ] 动效在 0.3s / 1s / 2s 多个时间点可读
- [ ] 透明粒子/叠加层在真实背景上可见；必要时用不透明过渡层
- [ ] 粒子/3D 有 fallback；`prefers-reduced-motion` 下内容完整
- [ ] 动效脚本抛错不白屏（`motion-off` 等兜底）
- [ ] 页面只有一个 3D renderer/context；iframe 背景不抢交互
- [ ] WebGL UI 遮挡问题先用 `elementsFromPoint()` 量，再决定隐藏/移动
- [ ] 全屏 iframe/容器实测 `getBoundingClientRect()` = viewport
- [ ] 多对象状态按 id 隔离（不是全局 bool）
- [ ] 真 GPU 验收：`--headless=new --enable-gpu --use-angle=d3d11`

## G. 性能

- [ ] LCP < 2.5s、CLS < 0.1、INP < 200ms（真实网络/设备）
- [ ] 首屏图片有尺寸/懒加载；单张不过大
- [ ] 字体 ≤2 family / ≤4 字重；`font-display` 合理
- [ ] 首屏关键 JS 能 defer 就 defer；无重复库
- [ ] 3D/大视频按需加载；移动端降级
- [ ] Network 首屏请求数/总字节/最大资源有记录

## H. 交付卫生

- [ ] `git diff` 只含需求内改动
- [ ] 临时脚本、抓取日志、截图不在交付目录
- [ ] 未授权参考镜像已移出交付目录或标注清楚
- [ ] 第三方素材来源/许可证记录在 `ATTRIBUTION.md`
- [ ] README 写明如何启动、如何改内容、已知限制
- [ ] 没有隐藏依赖（除 README 写明的之外，不需要额外服务）
