# dsh-paper-theme

把 DSH Web 界面换成**纸色主题**的客户端插件。浅色是 Flexoki 纸白（R10 起；R1–R9 是霜黄纸），暗色是「纸灯」暖黑（R9 起）—— 两种模式都是纸，但暗色不是浅色的反相。

当前版本 **0.5.0**（46 项 token 覆盖，配色修订 **R7 = 色度分层 + 补徽标文字色**、**R8 = 补齐 0.2.2 新 UI 的两处冷色**、**R9 = 暗色「纸灯」**、**R9.1 = 暗色文字压暗**、**R10 = 浅色整表换成 Flexoki 纸白阶 + 补文字四支**、**R11 = 适配 dsh 0.3.0-rc.2：补外观选择器选中描边 + 自检改为等宿主样式挂载后再核对**），校对基准 **dsh 0.3.0-rc.2**。

## 它做什么

通过 `ctx.theme.overrideTokens()` 注册一层 46 项 token 覆盖：

- `light` = Flexoki 纸白阶（R10 起；R1–R9 是霜黄纸 `rgb(250,246,227)`，见「配色修订」）；
- `dark` = 暗色「纸灯」的暖黑值，写死字面量。宿主没有暖色 static ramp 可引用，所以这一列
  不再靠 `var(--dsw-static-*)` 自动跟随 —— 宿主将来改暗色默认值，本表不会变（这是有意的代价）。

| 分组 | 项数 | 覆盖的 token |
|---|---|---|
| 底 / 层 | 5 | `bg-base`、`bg-layer-1/2/3`、`bg-module-platform` |
| 侧栏与导航 | 3 | `specific-sidebar-fill`、`specific-sidebar-nav-item-active`、`-active-accent` |
| 输入与按钮 | 7 | `specific-input-major`、`button-elevated-fill`、`button-floating-fill`、`-hover`、`button-info-fill`、`-hover`、`button-ghost-active-fill` |
| Markdown / 代码 | 5 | `markdown-inline-code`、`markdown-code-block`、`-banner`、`markdown-citation`、`markdown-tag` |
| 浮层与菜单 | 4 | `bg-overlay`、`menu-surface-fill`、`specific-menu`、`bg-mask-drop` |
| 气泡 / 选择 / 状态 / 文档 | 5 | `specific-bubble`、`specific-selector`、`state-business-primary`、`-tertiary`、`bg-document-preview` |
| 滚动条 | 4 | `scrollbar-bg-l1`、`-l2`、`scrollbar-hover-l1`、`-l2` |
| 交互与链接 | 3 | `alias-link`、`alias-label-primary-bluish`、`interactive-bg-hover-solid` |
| 文字四支（R9 暗色 / R10 浅色） | 4 | `alias-label-primary`、`-secondary`、`-tertiary`、`-caption` |
| Schedule 插画（R8） | 4 | `illustration-background`、`-backing`、`-detail`、`-surface` |
| 选择器描边（R8） | 1 | `button-ghost-active-border` |
| 外观选择器描边（R11） | 1 | `alias-appearance-selected-border` |

（表内省略公共前缀 `--dsw-alias-` / `--dsw-specific-`。）

> 0.3.0-rc.2 复核：`bg-overlay` 在宿主内置组件里已无 `var()` 消费方，但 profile 里的
> dsh-a2ui / dsh-vault-kb / dshmarket 仍引用它（弹窗/菜单底），故保留覆盖。
> `appearance-selected-fill` 引用 `button-ghost-active-fill`，自动跟随；
> `bg-presentation-stage` 是演示舞台纯黑，刻意不覆盖。

**浅色 Flexoki 纸白阶（R10）**：纸面 `#fffcf0`（= 参考图画布，占其 71% 像素）→ 浅洗 `#f9f6eb` →
侧栏/模块 `#f2f0e5`（= 参考图侧栏）→ 槽 `#eceadf` → 选中 `#e6e4d9`（= 参考图分隔线）→
滚动条 `#cecdc3` → 说明文字 `#b7b5ac` → 描边 `#9f9d96`。整条阶 R−B 由 15 收敛到 9，
是同一色相往深处的自然去饱和，不是逐项手调。
文字 `#100f0f` / `#6a6862` / `#878580` / `#b7b5ac`。
强调色是 Flexoki orange-600 压深 10% 的 `#a94a13`（悬停 `#8f3e10`），13% 橙调底色 `#f4e5d3` 用于两处徽标。
实测对比度：正文 18.62:1、次要 5.42:1（侧栏 4.87:1）、三级 3.59:1、链接 5.56:1（侧栏 5.00:1）、
主按钮白字 5.71:1、徽标文字 4.62:1、「预览版」徽标文字 7.91:1。

**暗色「纸灯」梯度（R9）**：底 `#1c1a16` → 侧栏 `#211e19` → 面 `#2f2a20` → 抬起面 `#453d2f`；
文字三档 `#ddd4bf` / `#b8ae9a` / `#afa492`，链接 `#c9a67b`，强调 `#d2a970`。
实测对比度：正文 11.78:1、次要 7.91:1、三级 7.07:1、链接 7.63:1 —— 全部在 AAA 的 7:1 之上。
暗色不是浅色反相：明度按宿主暗色各面之间的相对关系重排（底 → 侧栏 → 面 → 抬起面逐级抬亮
1.08–1.15 倍），色相统一到 30–40°，彩度压到低饱和 —— 暗色里暖色一旦过艳就显脏。

### 配色修订

一轮口味试错的完整台账。黄味与亮度是两个**独立旋钮**：

| 修订 | 旋钮 | 主底取值 | 动机 / 结果 |
|---|---|---|---|
| **R1（初版）** | — | R−B = 23，亮度 0.918 | 暖纸色 |
| R2 | 黄味↓ + 亮度↑ | R−B = 10，亮度 0.946 | 「还是有点太黄了，整体再淡一些」→ 被嫌亮 |
| R3 | 只收亮度 | R−B = 10，亮度 0.912 | 「感觉亮了点」→ 被嫌白 |
| R4 | 只加黄味 | R−B = 16（初版 70%），亮度 0.911 | 「还是白了些，稍微黄一点点，但没原版那么黄」→ 仍嫌不够 |
| R5 | 只加黄味 | R−B = 20（初版 87%），亮度 0.911 | 「再黄一些吧」→ 还是回到初版 |
| **R6** | 全部回到 R1 | R−B = 23，亮度 0.918 | 「恢复原版吧」 |
| **R7** | 色度分层 + 补 1 项 | 主底不变；选中/悬停改彩度 | 真机评审后：① 首屏「预览版」徽标底已随 `state-business-tertiary` 变暖、文字仍是宿主冷蓝，是浅色界面唯一成片冷色 → 新增 `label-primary-bluish` 覆盖；② 选中/悬停/浅槽/状态底四个语义原来全在 43–46° 色相、明度最大差 17 级，悬停与选中的 RGB 差只有 (1,0,3) → 选中提彩度（R−B 46 → 60）、悬停降彩度（42 → 23），浅槽不动 |
| **R8** | 新 UI 冷色补齐 +5 项 | 主底不变 | dsh 0.2.2-rc.1 真机评审：新 UI 出现两处「不透明 + 主界面可见」的冷色 —— ① 自动化任务空状态插画（`illustration-*`，宿主蓝灰 `#f5f7fa`/`#cad2db`/`#edf0f4`）在纸色页面上成片发冷；② 日期/时间选择器选中格的 1px inset 描边用冷灰 `#979da6`，套在暖色选中块上违和 → 插画 4 个画色换纸色梯度、描边换同明度暖棕 `rgb(150,135,105)`，其余（inset/shadow、语义色、纯 alpha、品牌色）不动 |
| **R9** | 暗色重做 +3 项 | 浅色一个值都没动 | 用户要求暗色也走纸色。宿主暗色是冷蓝调，与浅色纸色气质断裂 → `dark` 列 41 项全换成暖黑字面量，并新增 `label-primary/-secondary/-tertiary` 三支文字色（只换底色不换文字，暖黑底上会浮一层冷白字）。先出 A 暖灰去蓝 / B 墨夜纸 / C 纸灯 三方向真机同屏对比，选定 **C 纸灯**（明度略抬、棕味更重）；实测正文 11.78:1、链接 7.63:1（R9.1 压暗，原 15.14 / 9.86） |
| **R10（当前）** | 换色阶（不是调参数）+2 项 | R−B = 15，亮度 **0.972** | 用户给了一张 Obsidian 写作界面截图，要求「浅色改成和截图差不多的颜色」。采样确认那张图是 **Flexoki**（画布 `#fffcf0` / 侧栏 `#f2f0e5` / 分隔线 `#e6e4d9` / 正文 `#100f0f` / 次要 `#6f6e69` / H2 橙 `#bc5215` / H3 黄 `#ad8301`）→ 浅色 44 个值整表换成那套中性阶，强调色换 orange 系数；另补 `label-caption`（placeholder 用的那支）。三条口径随之改变：① 纸面到顶（0.972），深度只能靠"比纸深半档 + 描边/阴影"，卡面因此取 `#f9f6eb` 而不是更亮的一档；② 状态改回**明度分档**（悬停 `#eceadf` / 选中 `#e6e4d9`）+ `#9f9d96` 描边，不再靠彩度反差（参考图的中性面全在 R−B 9–15）；③ 彩色只留在强调位。暗色一个值没动 |

- **黄味** = `R − B` 之差（中性色该差为 0）。R1–R9 这条轴全程只有 `0`（纯灰白）–`23`（初版）这么宽，
  中间档 10 / 16 / 20 都试过、都没留住 —— 纸的暖度是口味题，折中值不一定讨好。
  R10 的 15 不是这条轴上的"新中间档"：整表换成了 Flexoki 的纸白阶，`R − B` 是那套色阶自带的
  （纸面 15 → 描边 9，越深越中性），不是按口味解出来的。
- **亮度** = sRGB 相对亮度。底色一淡本身就显亮，所以亮度得单独锚，别跟着黄味一起动。
  要更亮/更沉就整条 RGB 等比缩放（不碰 `R − B`）。R10 把主底放到 0.972 —— 宿主纯白是 1.000，
  几乎没有抬升余量了：这是"卡面只能往深里走"的根因，不是随手取的一档。
- 想复原某个中间档的配方：R4 = 沿 R3→R1 插值 0.45、亮度锚 0.912；R5 = 再插值 0.57、亮度锚 0.911；
  R2 = 黄味 ×0.43 且亮度 ×1.03；R3 = R2 等比缩放到亮度 0.912。R1–R9 的旧配方只在
  「把浅色退回霜黄纸」时才用得上，R10 的新色阶不在同一根轴上。
- 强调色（`button-info-*`、`state-business-primary`、`link`、导航选中条 accent）在 R1–R9 是「墨」
  不是「纸」，历次修订都没动过（R6 还原也因此跳过了这 6 项）。**R10 翻案**：改成 Flexoki orange
  压深 10% 的 `#a94a13`，出处是同一张参考图的橙色标题 `#bc5215`（原值当徽标文字只有 3.95:1，压深后 4.62:1）。
- **色度**（R7 新增的第三条旋钮）：同一色相下，「选中 / 悬停」这类状态靠**彩度**分开，不要继续压明度。
  压明度会把浅槽 / 状态底 / 选中 / 悬停四个语义挤成一锅粥 —— R6 时它们最大只差 17 级明度，
  悬停与选中的 RGB 差只有 `(1,0,3)`，等于没有区分信号。R7 的做法：选中提彩度（`R − B` 46 → 60），
  悬停降彩度（42 → 23），两者的彩度差 37 级、明度各差一档，并排一眼可分。
  **R10 起这条只在"色阶本身带彩度"时成立**：Flexoki 这类低彩度中性阶上彩度轴几乎没有行程
  （整条阶只有 R−B 9–15），于是改回宿主自己的办法 —— 明度分档（悬停 `#eceadf` → 选中 `#e6e4d9`）
  再加一条 `#9f9d96` 描边把选中格钉住。

**参照系**（宿主 0.2.2-rc.1，未装主题插件时的浅色默认；与 0.2.0-rc.2 相同）：主底是**纯白 `#ffffff`**（相对亮度 1.000，
R−B = 0），侧栏 `#f9fafb`（0.955）、模块面 `#f5f6f7`（0.920）、浮层 `#e9ecf2`（0.837）。
纸色（R1–R9）主底 `#faf6e3` = **0.918**，比宿主白底低 0.082（约 8%），正好落在宿主自己的
模块灰 `#f5f6f7`（0.920）那一档 —— 所以那时「纸」是同样明度、换成暖色的一张底，不是白皙底。
R10 的纸白主底 `#fffcf0` = **0.972**，只比宿主纯白低 0.028 —— 换的是**色温**而不是明度：
亮度几乎齐顶，暖度收窄到宿主侧栏那一档（R−B 15 vs 宿主 0），所以读起来更像"奶白纸"而不是"米黄纸"。
纯黑文字对比度：白底 21.0:1 → 旧纸底 19.4:1 → R10 纸白 18.6:1（都远高于 AAA 的 7:1）。

## 为什么覆盖层能生效

ui-layout 的 presenter 每次 apply 时：

1. `body.style.setProperty("--dsh-content-font-size", ...)`
2. `for (const [name, value] of Object.entries(snapshot.active.tokens)) body.style.setProperty(name, value)`

而 ThemeRuntime 的 `composeActive()` 会按注册顺序把覆盖层折进 `active.tokens`（后注册的层按 token 覆盖先注册的）。
同一个属性后写覆盖先写，所以纸色值最终落在 `body` 的行内样式上，盖过 `:root` / `body` 里宿主 CSS 的默认值。

碰不到的情况只有一种：在 `:root` 上声明、且 `var()` 在 `:root` 就完成替换的 token
（例如 `--dsw-font-family-brand`），`body` 层的覆盖到不了它。

## 刻意不覆盖

这些**不是遗漏**，是复核后有意留白（改动前请先看这里的理由）：

- **纯 alpha 叠加**：`interactive-bg-hover/active/hover-danger`、`bg-skeleton`、`bg-mask-1`、
  `border-l1..l4`、`button-tool-bar-*` —— 半透明，自动随底色走。
- **语义色**：`file-diff-*`、`code-diff-*`、`state-success-*`、`state-warn-*`、`state-error-*` ——
  绿=增 / 红=删 / 琥珀=警告，压成暖色会丢信息。
- **深色浮层**：`toast-bg`、`toast-label`、`tooltip-bg`、`tooltip-key-bg`、`switch-thumb` ——
  深底白字在纸色上是有意的对比。
- **0.3.0-rc.2 新增的 3 项**：`appearance-selected-border` 已补暖进表；`appearance-selected-fill`
  引用 `button-ghost-active-fill`，随纸色；`bg-presentation-stage` 是演示舞台纯黑底，恒深色，不覆盖。
- **品牌与主按钮**：`brand-primary`、`button-primary-fill/hover`、`button-contrast-fill`、
  `onboarding-*` —— 近黑主色与品牌标属宿主设计语言。注意「品牌蓝保留」的口径只到这里：
  交互强调色（`link`、`label-primary-bluish`、`button-info-*`、`state-business-primary`、导航选中条）
  一律换掉，见上表 —— 一句话版本是「只留 logo 与徽标的品牌深色」。
  （R1–R9 换成暖「墨」，R10 起换成 Flexoki orange 的压深档 `#a94a13`。）
- **中性文字与描边**：`menu-icon`、`settings-card-stroke` —— 仍不覆盖。
  `label-*` 在 R1–R9 不覆盖，**R10 起翻案**：宿主那四支（`primary` / `secondary` / `tertiary` /
  `caption`）是冷灰（B 均高于 R），压在奶油底上成片发青，四支全部换成 Flexoki 的暖中性档。
  `label-primary-bluish` 从 R7 起就在表里：它不是正文色，而是与已变暖的徽标底
  （`state-business-tertiary`）配对的那支 —— 底部变暖、文字不变就是「沙底蓝字」；
  `button-ghost-active-border` 在 0.2.2 被选择器选中格引用，R8 起补暖纳入覆盖。
- **R7 体检出的三项不透明中性 token，0.2.2-rc.1 复核后各有变化**：`menu-group-header-fill` 的
  alpha 从 58%（`#f8f9fa94`）提到 94%（`#f8f9faf0`），表头从「透出菜单面」变成近白实底，R7 测的
  「与菜单同温 `R − B` = +19」不再适用 —— 待真机确认是否补暖；
  `turn-trigger-bg` 改为 `var(--dsw-alias-markdown-code-block)`，自动随纸色，不必补；
  `button-ghost-active-border`（`#979da6`）被 0.2.2 的 Schedule 日期/时间选择器选中格以 1px inset
  引用 —— R8 真机评审后已补暖，R10 起取值 `#9f9d96`，移入上表。
- **`illustration-*` 只覆盖 4 个画色**（R8）：`inset`、`shadow` 在宿主里引用 `surface`/`backing`，
  自动跟随，不单独覆盖。
- **近白卡片族**（0.2.2 新 UI 的 schedule / plan / deliverables / forge 卡片）：卡片底直接用
  `--dsw-static-neutral-50`（`#fafafa`）/ `-100`（`#f5f5f5`）。R10 的纸面是 `#fffcf0`、
  浅洗卡面 `#f9f6eb`，与 `#fafafa` / `#f5f5f5` 已经贴到 `(+5, +2, −5)` / `(+3, −2, −16)` ——
  比 R1 时代更接近，冷色偏差进一步变小；覆盖静态 token 会扩大影响面（且暗色需写死字面量），
  维持不覆盖、只在此记录。
- **当前组合里没有消费方的 token**（只定义、全 asar 无人 `var()` 引用）：`bg-multi-select`、
  `specific-tip`、`specific-login-input`、`bg-document-selection`、`markdown-placeholder`、
  `ghost-active-hover` —— 覆盖没有视觉收益，等宿主接上消费方再补。0.2.2 起 `button-primary-dimmed`
  （桌面更新弹窗）与 `specific-bubble-highlight`（实验性 session-inspector）重新有了消费方，但都
  不在主界面，仍不覆盖。
- **0.2.0-rc.2 复核后从下表移入的三项**（rc.1 有消费方，rc.2 起没有了）：
  `markdown-code-segment-selected`、`markdown-code-segment-unselected`、
  `specific-bubble-highlight` —— 宿主重新接上消费方时再补回下表。
- `settings-card-fill` 引用 `bg-layer-2`，已随该 token 自动变暖。

## 安装 / 卸载

本目录：`E:\dsh\dsh-paper-theme`（2026-09-28 从 `E:\123\dsh-paper-theme` 迁入，工作区内便于改）。

```
# web profile
dsh plugin --profile web add E:\dsh\dsh-paper-theme

# 桌面版 profile 由 Electron 应用独占管理，用侧栏「插件」页安装同一个路径
```

两个 profile 现在都是 `link:` 依赖，`node_modules` 里是 junction 指向本目录，
所以改 `lib/client.js` 后由 HMR 自动重载，不用重装。卸载：从 `dsh.profile.bundles`
移除 `dsh-paper-theme` 并删掉依赖即可。

## 升级 dsh 之后的回归

```powershell
# 从已安装的 app.asar 自动读宿主 ui-theme（也可加第二个参数指定解包后的 client.js）
node E:\dsh\dsh-asar-tools\check-paper-tokens.mjs E:\dsh\dsh-paper-theme\lib\client.js
```

脚本查五项，退出码 0/1，可直接串进脚本：

1. 覆盖表里的 token 名在宿主里是否还存在（不存在 = 覆盖静默失效）；
2. `dark` 值是不是暖色（`R ≥ B`）、主文字 / 链接对 `bg-base` 的对比度是否仍达阈值
   （R9 起暗色自持，不再比对宿主默认值）；
3. `light` 列的对比度（R10 起）：12 组「前景 × 底色」，含链接压在侧栏、徽标文字压在徽标底、
   主按钮白字、选中行文字、选择器选中格描边。浅色以前大半是 `var()` 引用、算不出实际颜色，
   R10 改成字面量之后才查得了 —— 而换色阶时真正会翻车的就是这类组合
   （R10 草案里 `#bc5215` 当徽标文字压在 13% 橙调上只有 3.95:1，肉眼看不出来）；
4. 表内 `var()` 引用是否都还在（`dark` 只剩 `specific-menu` 与 `label-caption` 两处，
   `light` 只剩 `specific-menu` 一处）；
5. 插件里以字符串字面量出现、但宿主完全没提过的 token 名。

另外两个配套脚本（同在 `E:\dsh\dsh-asar-tools`）：

```powershell
# 真机烟测：把插件的 factory/apply 放进模拟浏览器环境跑一遍，样式表用宿主真实 CSS 填充，
# 顺带核对 overrideTokens 载荷形状、token 名、静态引用，并捕获插件自检的告警
node E:\dsh\dsh-asar-tools\client-smoke.mjs "<app.asar>" E:\dsh\dsh-paper-theme\lib\client.js E:\dsh\dsh-harmony-font\lib\client.js

# 覆盖率体检：宿主定义了哪些 alias/specific token、哪些有真实 var() 消费方、
# 哪些是「只定义无人引用」、哪些覆盖已成空覆盖
node E:\dsh\dsh-asar-tools\paper-coverage.mjs "<app.asar>" E:\dsh\dsh-paper-theme\lib\client.js
```

再打开页面看 DevTools console 有没有 `[dsh-paper-theme]` 警告（那是插件自己的启动自检），
最后肉眼确认升级后新出现的面板（设置卡片、文档预览、菜单、diff、滚动条）没有露出冷色。

> 0.3.0-rc.2 起 `css-literals.mjs` 同时认旧版 `var *_css_default` 与新版
> `meta().stylesheets` 两种打包形态；`client-smoke.mjs` 对 `dsh-paper-theme` 模拟
> 「apply 时无样式 → 零散样式 → 完整宿主样式」三段，验证自检不再时序误报。

## 校对基准

| 基准版本 | 结论 |
|---|---|
| 0.1.5-rc.1 | 首次校对 24 项 + 新增 `--dsw-alias-link`；`markdown-inline-code` 的暗色默认由 bluish-850 改为 neutral-800 |
| 0.1.7-rc.1 | 26 项 token 名全部复核存在（design-platform.css 定义 178 项，含全部 26 项）；9 个暗色引用的静态 token 存在；**暗色默认值漂移未复核** |
| 0.2.0-rc.1 | 39 项（新增 13 项）。design-platform.css 现在定义 **187** 项；原 26 项名全部仍在、浅色默认值与 0.1.5-rc.2 逐字相同；**暗色默认值零漂移**（补上了 0.1.7 的遗留项）。选项目径：扫全 asar 的 `var(--dsw-*)` 消费方，只覆盖「主界面确有消费方 + 不透明底色」的 token |
| **0.2.0-rc.2** | 36 项（从 39 项减 3）。design-platform.css 现在定义 **190** 项（净增 3 个，未逐一指认 —— 要 diff 得有 rc.1 的 bundle）；原 39 项名全部仍在、**暗色默认值零漂移**、14 个静态引用全在；但其中 `markdown-code-segment-selected` / `-unselected`、`specific-bubble-highlight` 三项在当前组合里已无 `var()` 消费方（全 asar 1227 个客户端 bundle + 全 profile 插件只剩本插件自己引用），按既定口径移入「刻意不覆盖」 |
| 0.2.0-rc.2（R7 增补） | **37 项**（+1）。新增 `--dsw-alias-label-primary-bluish`：浅色默认 `var(--dsw-static-blue-900)`（`#0e3074`）、暗色默认 `var(--dsw-static-neutral-bluish-50)`（已逐字抄进 dark）、1 个真实消费方（`dsh-client-ui-conversation`，即首屏「预览版」徽标文字）。`check-paper-tokens.mjs` 复核：37/37 名称存在、37/37 暗色零漂移、15/15 静态引用存在 |
| **0.2.2-rc.1** | **36 项**（删 1 项）。design-platform.css 现在定义 **201** 项（rc.2 为 190，净 +12/−1）：新增 `--dsw-alias-illustration-*` 6 项（Schedule 空状态插画）、`state-done-primary` 与 4 个静态色；删除 `--dsw-specific-sidebar-nav-item-hover`（全 asar 无 `var()` 消费方，侧栏悬停改走半透明 `interactive-bg-hover`）。`--dsw-menu-surface-fill` 暗色默认 `#43454a73` → `#303136a3`（下表已跟随；浅色默认由 `#f8f9fa94` 变 `#fcfdfeb3`，本表用纸色 58% alpha 不跟随）。`check-paper-tokens.mjs` 复核：36/36 名称存在、36/36 暗色零漂移、15/15 静态引用存在；`client-smoke.mjs` 0 告警 |
| 0.2.2-rc.1（R8 增补） | **41 项**（+5）。新增 Schedule 空状态插画 4 个画色（`inset`/`shadow` 引用 `surface`/`backing`，自动跟随）与选择器选中格的 `--dsw-alias-button-ghost-active-border`；取值均为纸色梯度（插画 `240,233,211` / `246,240,212` / `252,250,241`、细节 `198,184,152`；描边 `rgb(150,135,105)`）。`check-paper-tokens.mjs` 复核：41/41 名称存在、41/41 暗色零漂移、16/16 静态引用存在；`client-smoke.mjs` 41 项、0 告警 |
| **0.2.2-rc.2** | **41 项**（不变）。design-platform.css 现在定义 **237** 项（rc.1 为 201，**净 +36 / −0**）；原 41 项名全部仍在、**浅色默认值零漂移、暗色默认值零漂移**、16 个静态引用全在、41 项都有 `var()` 消费方。新增 36 项按既定口径全部不覆盖：纯 alpha/color-mix（`sidebar-glass-*`、`sidebar-tint`、`sidebar-wash-*`、`file-upload-track`、`card-tile-fill`）、中性色不冷（`card-fill(-hover)`、`guide-hero`）、语义/图表/语法高亮（`chart-messages/system/tools`、`trajectory-accent`、`right-flash`、`json-tree-*`）、白字标签（`label-on-color`、`tooltip-label`、`hovercard-label-*`）、恒深色浮层（`hovercard-bg`）。唯一边界项 `--dsw-alias-border-selected`（冷色不透明描边）只被 `dsh-client-ui-agent-preset` 引用、不在主界面，仍不覆盖。`check-paper-tokens.mjs` 41/41 + 3 项全过、`client-smoke.mjs` 41 项 0 告警、`paper-coverage.mjs` 无死覆盖；真机 GUI body 上 41/41 computed 值命中 |
| **0.2.2-rc.3 → rc.5** | **44 项**（不变，2026-11-20）。宿主 `@deepseek-ai/dsh-client-ui-theme` 0.2.2-rc.5 的 `lib/client.js` 与 rc.2 存档**逐字节相同**（SHA-256 `6BF9C4…BFF188DF`）：`design-platform.css` 仍是 **24368 字符 / 237 项**、`alias/specific` 154 项，**0 删除 / 0 新增 / 零默认值漂移**，故覆盖表无需任何改动。rc.3–rc.5 的版本说明也无主题相关项（rc.3 = 实验性「DeepSeek 会话导入」插件 + Windows 更新修复、rc.4 = 模型异常响应 / LiveShare 修复、rc.5 = DeepSeek 模型走服务端搜索）。契约面未变：`overrideTokens(source, {light, dark})` 签名与 `validateOverrides` 同 rc.2，宿主 cordis 仍 **4.1.0**（满足 `peerDependencies ^4.0.1`），`inject: ["theme"]` 与 `dsh.client.inject` 装载链路正常。三件套在 rc.5 上全过（44/44 名称 + 44/44 暖度 + 5/5 对比度 + 4/4 `var()` 引用、`client-smoke` 44 项 0 告警、`paper-coverage` 扫 1468 个 bundle 无死覆盖）；真机（1600×1000，GPU）浅色 **44/44**、切深色 **44/44**、切回浅色 44/44，首页 / 设置页 / 插件页「不透明冷色背景」**0 个**；静态扫 88 个内置 bundle 的 818 段内嵌 CSS，**硬编码冷色背景也是 0 处** |

| **0.3.0（R9 暗色）** | **44 项**（+3）。暗色从「抄宿主默认」改为自成一色「纸灯」：41 项 `dark` 换成写死字面量 + 新增三支文字色（`light` 写回宿主默认引用，浅色零改动）。体检口径随之改：`check-paper-tokens.mjs` 的「暗色零漂移」断言作废，换成「暗色值必须是暖色（`R ≥ B`）+ 文字对底色对比度达标」。真机 1600×1000 GPU 无头 Chrome 在浅色 / 暗色两种模式下各验一遍 `body` 行内覆盖 |
| **0.3.1（R9.1 文字压暗）** | 44 项（不变）。用户反馈暗色主文字偏亮：主文字 `#f6efdc`（15.14:1）→ `#ddd4bf`（11.78:1），次文字 `#d2c8b2` → `#b8ae9a`（7.91:1），链接 `#e3bd8a` → `#c9a67b`（7.63:1），三级 `#afa492` 不动（7.07:1 已贴 AAA 地板）。7:1 是下限不是目标 —— 15:1 在暖黑底上长时间阅读发白刺眼；压到主流暗色主题的 11–12:1 区间，四支仍全过 AAA。`light` 列未动，浅色零影响 |
| **0.4.0（R10 浅色换阶）** | **45 项**（+1 `label-caption`）。宿主侧零变化（`design-platform.css` 仍是 237 项、rc.5 与 rc.2 逐字节相同），本轮全是取值改动：`light` 44 项换成 Flexoki 纸白阶 + 4 支文字色自持，`dark` **一个值都没动**（44/44 与改前逐一相同，仅新增的 `label-caption` 的 dark 写回宿主默认引用 `var(--dsw-static-neutral-bluish-600)`）。体检口径再改：`check-paper-tokens.mjs` 新增「浅色对比度」12 组（前景 × 底色）—— 浅色值从 `var()` 引用变成字面量之后才查得了。三件套全过：45/45 名称存在、45/45 暗色暖度、5/5 暗色对比度、**12/12 浅色对比度**、2/2 `var()` 引用；`client-smoke` 45 项 0 告警；`paper-coverage` 扫 1468 个 bundle、44 项 alias/specific 覆盖无死覆盖 |
| **0.5.0 / R11（dsh 0.3.0-rc.2 适配）** | **46 项**（+1 `appearance-selected-border`）。宿主 `design-platform.css` 现在定义 **240** 项（237 → 240，净 +3 / −0），alias/specific 154 → 157；原 45 项名全在、默认值零漂移（`rgb()/rgba()` 被压缩为等价 hex）。新增 3 项：`appearance-selected-border` 补暖（浅 `#9f9d96` / 暗 `#a58a6b`），`appearance-selected-fill` 自动跟随，`bg-presentation-stage` 纯黑保留。宿主样式改由 ui-renderer 的 DocumentStyles 在模块 active 后挂载 —— 旧同步自检在 apply 时误报「35/45 不存在」；自检改为 MutationObserver 等待 + 150ms 稳定 + 8s 兜底，真机 0 告警、浅色 46/46 生效；`bg-overlay` 内置消费方归零但 profile 插件仍在用，保留覆盖 |

### R7 的真机验收数据（0.2.0-rc.2，2026-10-14）

1440×900 逐屏与「运行时把当时表内 37 项从 `body` 行内样式抹掉」的对照版比对：

| 项 | 结果 |
|---|---|
| 徽标文字 | 深墨 `rgb(74,52,20)` 压在徽标底 `rgb(238,228,200)` 上 **9.24:1**（宿主冷蓝 9.78:1）；浅色界面再无成片冷色 |
| 选中 vs 悬停 | 色度差 37 级（60 vs 23）；压在侧栏底上的亮度步进 1.177 vs 1.074 —— 并排一眼可分（R6 时两者 RGB 差只有 `(1,0,3)`） |
| 暗色模式 | 与不装插件逐像素比对，1,296,000 像素中差 **25 px（0.0019%）**，落在一个加载转圈的一帧上 —— 仍然零漂移 |
| 零位移 | 行内码槽每段、表格分隔线、页签下划线、徽标底、发送钮圆盘、设置选中胶囊的像素数，与未装插件版逐一致 |

### R8 的真机验收（0.2.2-rc.1，2026-11-05）

1600×1000（deviceScaleFactor 2）无头 Chrome，走 NVIDIA GPU（ANGLE / D3D11，
`UNMASKED_RENDERER_WEBGL` = `NVIDIA GeForce RTX 5060 Ti`），注入签名 cookie 打开真实 GUI 截图：

| 项 | 结果 |
|---|---|
| 自动化任务空状态 | 插画从宿主蓝灰换成纸色梯度，与页面底同温、无成片冷色；细节条 `rgb(198,184,152)` 仍清晰可读 |
| 日期 / 时间选择器选中格 | 选中底 `rgb(238,222,178)` + 描边 `rgb(150,135,105)`，选中态一眼可分、不再有冷灰圈 |
| 回归 | `node --check` 通过；`check-paper-tokens.mjs` 41/41、41/41、16/16；`client-smoke.mjs` 41 项、0 告警；`paper-coverage.mjs` 无「空覆盖」提示 |

### R9 的暗色验收（0.2.2-rc.2，2026-11-12）

同一条 GPU 路径（NVIDIA RTX 5060 Ti / ANGLE D3D11），在与真机同一页面上先摘掉插件行内覆盖、
加 `body[data-ds-dark-theme]` 得到**宿主暗色基线**（`--dsw-alias-bg-base` = `#151517`，与宿主 CSS 一致，
说明对照可信），再把候选值写回行内做同屏对比：

| 项 | 结果 |
|---|---|
| 方向对比 | A 暖灰去蓝 / B 墨夜纸 / C 纸灯 各拍首页 + 插件页；选定 C（明度略抬、棕味更重） |
| 暗色落位 | `bg-base` `#1c1a16`、`label-primary` `#ddd4bf`、`link` `#c9a67b`，与 `PAPER_TOKENS` dark 列逐项一致 |
| 对比度 | 正文 11.78:1、次要 7.91:1、三级 7.07:1、链接 7.63:1、徽标文字 14.87:1 —— 全部 ≥ AAA 的 7:1 |
| 浅色回归 | `light` 列零改动；新增三支文字色的 `light` 值等于宿主默认引用，浅色外观不变 |
| 纯 alpha 层 | 侧栏 `sidebar-glass-*`、`border-l*`、`interactive-bg-*` 仍不覆盖，叠在暖底上自动变暖 |

### R10 的浅色验收（0.2.2-rc.5，2026-11-24）

参考图是一张 Obsidian 写作界面截图。先按坐标采样定色（统计整图主色 + 逐区取众数），
确认它是 Flexoki：画布 `#fffcf0` 占 **71.25%** 像素、侧栏 `#f2f0e5` 占 21.14%、
分隔线 `#e6e4d9`、正文 `#100f0f`、次要文字 `#6f6e69`、H2 橙 `#bc5215`（像素众数 809 个）、
H3 黄 `#ad8301`。然后按这套阶重算整表，用真机 GUI 验收（1600×1000，注入签名 cookie 的无头浏览器
打开真实界面截图，同一会话前后各拍一遍）：

| 项 | 结果 |
|---|---|
| 画布落位 | 渲染后 `getComputedStyle` 取样 `#fffcf0`（与参考图画布逐位相同），改前是 `#faf6e3` |
| 侧栏落位 | `#f2f0e5`（与参考图侧栏逐位相同），改前是 `#f6f0d4` |
| 卡面 / 输入框 | `#f9f6eb` + `#eceadf` 描边。**取 q0 会糊**：第一版把 `input-major` 也设成 `#fffcf0`，截图里输入框只剩阴影、与画布连成一片 —— 纸面已无更亮档，卡面必须往深里走半档（这条是本次唯一一处"纸面到顶"的实际代价） |
| 按钮 / 徽标 | 「预览版」徽标底 `#f4e5d3` + 文字 `#71310d`；主按钮 `#a94a13` + 白字；空输入框的发送钮是 accent 40% 透明态 `#ddb598` |
| 菜单 / 浮层 | 工作区右键菜单为纸面 `#fffcf0` + 发丝描边，无冷色 |
| 文字温度 | 宿主冷灰 `#0f1115` / `#61666b` / `#81858c` / `#adb2b8` 四支全部换成暖中性档；placeholder 从发青的 `#adb2b8` 变 `#b7b5ac`（亮度 178.3 → 178.7） |
| 暗色回归 | `dark` 列 44/44 值与改前逐一相同（脚本逐项断言，非目测）；新增的 `label-caption` 的 dark 走宿主默认引用 |
| 回归 | `node --check` 通过；`check-paper-tokens.mjs` 45/45 名称 + 45/45 暖度 + 5/5 暗色对比度 + **12/12 浅色对比度**；`client-smoke.mjs` 45 项 0 告警；`paper-coverage.mjs` 无空覆盖 |

### R11 的 0.3.0-rc.2 适配（2026-12-14）

dsh 升级到 0.3.0-rc.2 后，控制台出现
`[dsh-paper-theme] 35/45 个 token 在当前宿主样式表里不存在…`。排查结论：**不是 token 被改名**。

- 45 项 token 在 `design-platform.css` 里全部仍在（240 项、alias/specific 157 项、0 删除 / 净增 3），
  原 45 项浅/暗默认值零漂移；真机 `body` 行内样式与 computed 值 45/45 命中本表，覆盖没有失效。
- 告警来自自检时序：0.3.0 起 ui-theme 的 CSS 不再在插件 apply 前挂载，而是由 ui-renderer 的
  DocumentStyles 在模块 active 后写进 `<style data-plugin="…">`；真机实测约 2.5s 才插入
  `design-platform.css`，同步自检当时只看到零散样式（10/45），于是误报 35/45 不存在。
- 自检改为：先查一次；不全就等 MutationObserver 报样式变化、宿主样式表挂载后稳定 150ms 再下结论，
  另有 8s 兜底；仍读不到宿主样式表时跳过而不是误报。真正的 token 删除仍会告警（改名副本回归通过）。
- 新增 3 项的处理：`appearance-selected-border` 补暖（浅 `#9f9d96`、暗 `#a58a6b`）；
  `appearance-selected-fill` 引用 `button-ghost-active-fill` 自动跟随；`bg-presentation-stage`
  是演示舞台纯黑，保留。

| 项 | 结果 |
|---|---|
| 真机浅色 | 46/46 名称存在于宿主样式表；body inline + computed 46/46 命中本表 |
| 设置 → 外观 | 选中「浅色」方块：底 `rgb(230,228,217)`、描边 `rgb(159,157,150)`（= `#9f9d96`）；非选中方块跟随纸色 `#f2f0e5` |
| 控制台 | 0 条 `[dsh-paper-theme]` 告警、0 条 console error/warning |
| 回归脚本 | `check-paper-tokens`：46/46 名称、46/46 暗色暖度、5/5 暗色对比度、12/12 浅色对比度、2/2 `var()` 引用；`client-smoke`：三段时序 0 告警；`paper-coverage`：仅提示 `bg-overlay` 在内置宿主无消费方（保留理由见上） |

配色板（`E:\dsh\paper-recolor\board.html`）把宿主真 CSS + 本表 light 值一起渲染，用来一次性
比对中性阶、强调色、Markdown 文字面与改前/改后同屏 —— 改色阶时比反复开真机快。

## 已知失效模式

- `overrideTokens` 的 `validateOverrides` 只校验值是不是 `{ light, dark }` 字符串对，
  **不校验 token 名**：宿主把某个 token 改名后，覆盖层既不报错也不生效 —— 静默失效。
  插件启动时会扫样式表自检，缺了就打印一条 console 警告（见 `verifyTokens`）。
- **暗色不再跟宿主走**（R9 起是有意为之）：`dark` 列写死，宿主改暗色默认值本表不会跟随。
  这是「暗色也做纸色」的必然代价 —— 宿主没有暖色 ramp 可以引用。
- **对比度自检靠脚本**：文字与底色是否仍然可读，由 `check-paper-tokens.mjs` 的对比度项把关
  （暗色 5 组 + 浅色 12 组，R10 起补），改任何一个文字色 / 强调色 / 徽标底色都要跑一次。
  脚本看不见的是**字号**：10–11px 的小字（会话时间戳这类）到 3.2:1 也不违规，但长时间看会累。
- **纸面到顶**（R10 起）：`bg-base` 是 `#fffcf0`，相对亮度 0.972，离宿主纯白只差 0.028。
  宿主侧任何"比底更亮一档"的意图（卡片、输入框、浮出的按钮）都只能改成往深里走；
  再想提亮画布就只能往纯白靠，那就不是纸了。
- **消费方消失自检也抓不到**：宿主删掉某个 token 的唯一 `var()` 引用后，覆盖照旧注册、
  不报错，只是不再有任何视觉效果。`paper-coverage.mjs` 专治这一项。
- 自检判据读的是页面已挂载的样式表；0.3.0 起 ui-theme 的样式表在插件 apply 之后才挂载（见 R11），
  自检会用 MutationObserver 等它稳定后再核对，8s 仍未挂载/读不到就跳过而不是误报。
