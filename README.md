# Web Craft · Better Webpage Skill

> 不是“让 AI 从白纸开始画一个像网站的页面”，而是：**有参考就镜像复刻改造；没有参考就按设计流程做出有叙事、有层级、能用的网页。**

`web-craft-skill` 是仓库名/调用名；这次升级后的定位是 **Better Webpage**。  
名称保持不变，因为项目内已有 10+ 处文档、SERVING、安装路径和 GitHub 引用依赖 `web-craft-skill`；改名会破坏安装与调用。**能力升级，不做不兼容改名。**

---

## 它解决什么问题

大多数“AI 生成网站”的流程是：描述需求 → 从空白文件开始写。结果通常很统一：

- 配色像默认组件库，或者满屏紫蓝渐变
- 间距靠猜，没有排版节奏
- 动效只有 `fade-in` 和 `hover: scale(1.05)`
- 字体是系统默认，层级靠字号硬拉
- loading/empty/error 全没做，只有 happy path
- 一眼看过去就知道：**这是 AI 做的**

这个 skill 有两条路线：

| 路线 | 适合 | 做法 |
|---|---|---|
| **A. 镜像改造** | 用户给了网站，说“照这个做/扒下来改/在它代码上改别重写” | 镜像 → 本地启动对照 → 在镜像代码上定点改；保留原作的滚动、动效、排版、节奏 |
| **B. 原创设计** | 没有可用的参考站，或需要重做成自有产品 | brief → 设计 tokens → 页面骨架 → 状态/动效 → 真实浏览器验收 |

混合场景（有参考但需要重做）按参考站的**设计参数**写规格，在自有代码里重实现；不要把别人源码改名发布。

---

## 五条铁律

1. **不重写授权镜像。** 用户说“照这个做、在它代码上改”，默认就是镜像直改；没明确说“重做一版”就不要另起一套。
2. **不魔改。** 用户没提的部分一个字节都不动；改色只动 token，改文案只动对应节点。
3. **不把“差不多”当完成。** 像不像看真实浏览器截图，不看代码自我感觉。
4. **可见才算验收。** 真实视口 1440/768/390，截图 + rect + console/network；动效必须在多个时间点可读。
5. **用户反馈就是需求。** “不明显/太淡/不好看/挡住了/怎么没了”先改可见结果；复杂效果读不出来时，降级成简单清楚的过渡。

---

## 它抓什么

大多数同类工具只抓第一层，所以经常出现“这网站明明有图，抓下来一片空白”。这里覆盖六层：

| 层 | 内容 | 漏了会怎样 |
|---|---|---|
| 1 | 入口 HTML、`<link>`、`<script>`、`<img>`、`srcset`、`poster` | 缺样式、缺交互 |
| 2 | CSS 里的 `url()`、`@import`、`@font-face` | 缺字体、缺背景图 |
| 3 | **媒体层**：`<video>`、`<audio>`、`<source>`、`<track>`、`.mp4/.webm/.m3u8/.mp3/.vtt` | 视频区黑屏 |
| 4 | **JS 里的 `fetch('/api/...')`** | 列表、画廊、文章全空 |
| 5 | API 返回的 `/uploads/`、`/media/`、`/assets/images/` | 有卡片没图、3D 材质缺贴图 |
| 6 | 内联 JSON（Next.js `__NEXT_DATA__` 等）、shader/UIL 资源清单里的媒体地址 | 首屏视频/场景材质加载不出 |

关于视频/运行时资源：

- `.mp4/.webm` 直接下载，超过 `-MaxMediaMB`（默认 200MB）跳过并列进 `_skipped-media.txt`；
- `.m3u8/.mpd` 只能拿到索引，分片 `.ts/.m4s` 抓不到，脚本会明确提示；
- `.vtt/.srt` 字幕、`poster` 封面一起抓；
- WebGL/CMS 站点要额外扫 `app.js`、UIL、shader 里的 `assets/images/**`；运行时贴图漏抓的典型现象是“页面有 DOM，但 3D 主体不渲染”。

---

## 两条工作流

### A. 镜像改造

```text
来源判定 → 六层镜像 → 本地 serve + verify → 多滚动位置对照
→ 映射表换文案 → 定点改样式/结构 → 真实浏览器验收
```

关键规则：

- 先建 git 基线，任何改动都能 `git diff` 说清；
- 只读命中的 20~40 行窗口，不整文件加载；
- 批量替换后必须反向检查 0 残留；
- vendor 压缩 JS/shader 只做最小补丁，不重写；
- 用户没要求的部分一个都不改。

### B. 原创设计

```text
6 行 brief → 2~3 个参考（只学参数）→ tokens（字体/色彩/间距/动效）
→ 1440 骨架 → 768/390 → 状态补齐 → 动效 → 性能/可访问性 → 验收
```

先回答：

```text
目标用户：
一句话主张：
希望用户看完做什么：
情绪/气质：
可用素材：
不可接受：
```

然后定字体阶梯、1 个强调色 + 带色相中性色、4/8 间距、1~2 种圆角/阴影、统一 easing。**不要从组件库开始堆页面。**

更细的视觉、动效、3D、性能、A11y 规则见 **[references/quality.md](references/quality.md)**。

---

## 案例库（含记录脊柱、雪山首页等）

完整案例、参数、踩坑和复用清单见 **[references/cases.md](references/cases.md)**。

| 案例 | 来源/路线 | 最值得学 |
|---|---|---|
| **雪山 3D 首页** | igloo.inc 参考 → 镜像研究 + 参数重实现/有限改造 | 保留滚动叙事；vendor bundle 边界；3D 背景 iframe；单 WebGL 实例 |
| **记录脊柱 `/records`** | activetheory.net → 镜像直改 | 先一模一样再改；运行时贴图补抓；bridge/postMessage；mask 保留主体原色 |
| **分析等待页** | 原创（参考等待界面） | 状态机、可信进度、3D 背景不抢内容、worker 自动启动 |
| **首页石头引导** | 自有 3D + DOM/canvas 叠加 | 投影定位、避让、按对象状态、WebGL close 遮挡、iframe 全屏重置 |
| **三击鱼粒子转场** | 自有模型点云 | 透明背景不可见→不透明层；对比度/方向/时间点验收；效果读不出就降级 |

真实教训里最重要的几条：

- 首版“按研究参数自行实现的 CSS 3D 脊柱”被用户否决：**用户说镜像，就镜像直改**；
- 透明灰粒子叠在亮背景上 = 用户看不见；必须换不透明过渡层/加深对比；
- WebGL 里的 close 不是 DOM；挡住时优先隐藏冲突 HTML 导航，不要伪造 close；
- iframe 全屏被全局 `main { max-width:1180px }` 压成小屏：固定定位也要重置 max-width/margin/padding；
- 点击一块石头两块引导都消失：状态要按对象 id 隔离，不要全局 bool；
- 动效只看首尾帧会做出“用户根本看不到”的动画：0.3s/1s/2s 都截图。

---

## 用法

```text
照着 https://example.com 做一个，把品牌换成我的，配色改成深色
```

```text
把这个站扒下来，文字和图片换成我的，其他都不要动
```

```text
在它的代码上改，别重写。就改文案
```

```text
做一个鱼场数据产品的落地页，不要 AI 味；参考这几个站的排版气质
```

触发词：**照这个网站做一个 / 把这个站弄下来改 / 要这个前端模板别凭空生成 / 在它的代码上改别重写 / 改一下这个站的颜色 / 做一个好看的落地页/作品集/展示页**。

---

## 安装

Skill 就是一个目录：`<skills 根>/web-craft-skill/SKILL.md`。  
目录名必须和 `name:` 字段一致，往 skills 目录里丢一个裸 `.md` 是无效的。

### 最快：让 agent 自己装

```text
请把这个 skill 安装到本机：https://github.com/cheng180/web-craft-skill
skill 名 web-craft-skill。复制到宿主对应的 skills 目录：
  Claude Code → ~/.claude/skills/web-craft-skill
  Codex       → ${CODEX_HOME:-~/.codex}/skills/web-craft-skill
                以及 ~/.agents/skills/web-craft-skill
装完 ls 目标目录并 head -5 SKILL.md 给我确认。已存在就先问我，别覆盖。
```

### Windows 一键

```powershell
powershell -File scripts/install.ps1                  # claude + agents + reasonix
powershell -File scripts/install.ps1 -Targets claude,codex
powershell -File scripts/install.ps1 -Link            # 符号链接，git pull 后全局生效
```

### 手动

```bash
git clone https://github.com/cheng180/web-craft-skill.git /tmp/wcs
cp -r /tmp/wcs ~/.claude/skills/web-craft-skill          # Claude Code
cp -r /tmp/wcs ~/.agents/skills/web-craft-skill          # Agent Skills 通用
cp -r /tmp/wcs ~/.codex/skills/web-craft-skill           # Codex
```

各宿主路径差异、Codex `$skill-installer`、marketplace 发布、验证与排错：见 **[references/install.md](references/install.md)**。

---

## 目录

```text
SKILL.md                        主流程（镜像 + 原创双路线 + 铁律/验收）
scripts/mirror.ps1              六层资源抓取（含视频/音频/字幕）
scripts/serve.py                带 MIME 修正的静态服务器
scripts/verify.ps1              无头浏览器渲染验证（不只看 HTTP 200）
scripts/install.ps1             一键装到 claude / codex / agents / reasonix
references/quality.md           更好的网页：叙事/层级/排版/动效/3D/性能/A11y
references/cases.md             5 个真实案例 + 踩坑 + 复用清单
references/install.md           各宿主安装方式
references/restyle.md           配色/字体/间距的系统化替换
references/troubleshooting.md   抓取/iframe/WebGL/粒子/原创页面的坑
references/checklist.md         交付前逐项清单
```

## 适用范围与边界

| 来源 | 处理 |
|---|---|
| 自己的站、自己的旧版本 | 全流程 |
| 客户/团队授权的交付 | 全流程 |
| 有开源许可的模板、主题、UI kit | 全流程，保留原 LICENSE |
| 无授权的第三方站点 | 镜像只作本地对照；交付按设计参数重实现，记录来源/风险 |

**学别人的设计、还原它的视觉，是正常工作流；把别人的整站源码改名发布，不是。**

## License

MIT
