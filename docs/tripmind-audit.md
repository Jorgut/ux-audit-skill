# TripMind 案例页 UX 审查对照

2026-12-06。任务是理解案例、找到并打开原型、查看局部重排并尝试撤销。审查对象是作品集访客使用的网页和网页中的原型。

## 基线

- [线上案例](https://altn.vision/projects/tripmind) 从 [Works](https://altn.vision/works) 的 TripMind 卡片进入。ALTN VISION 本地基线为 `3b60dcdc221c604ef7cacdba38f57a850eda1ae9`。线上 HTML 与该版本字节一致，SHA-256 为 `d228c3129e15ceccf129264818e9d6bd1f18f8d962cd1cff917050429b82cab5`。另核对案例 CSS、Web 和 iPhone 入口 HTML、Web 入口 JS，四者均逐字节匹配。其他资源与服务端版本没有逐项核对。
- 可重复对照使用 Chrome 158.0.8127.108，从 Git 对象提供只读临时预览。视口用 1440×900、390×844、320×844 CSS px，外部请求在预览中阻断，因此地图和服务端行为有覆盖限制。iPhone 入口是图片加热点的网页演示。线上交互补验拦截写请求。线上独立入口会跳转到无扩展名的 URL，补验以 Change D3–D4 控件出现作为就绪条件。
- ux-audit 基线为 `391ade3c4a6444e6017401edb7f50150398d41eb`。根目录 SKILL.md 是入口，实际规则在 `skills/ux-audit/`。已读 README、两份 references 和 reporting 中的示例。该提交没有仓库 AGENTS.md，也没有单独的示例目录。

## 第一轮：现有流程

| 场景 | 证据 |
| --- | --- |
| 桌面 1440×900 | 首屏说明了可检查的偏好规则和局部重排。点击 See the interaction 到第 03 节，嵌入 Web 原型出现。Change D3–D4 → See the diff → Confirm & replan → Use this plan 可操作，提案显示改动两天、保护五天。完成后未找到 Undo，见 UX-01。Open Web 会打开独立页面。 |
| 窄屏 390×844 | 同一入口跳到原型。选择 iPhone 16 Pro，点击 Change D3–D4 → Apply proposal → Undo plan change，初始三个热点恢复。 |
| 键盘 | 桌面和窄屏均从最后一个设备按钮按 Tab 到 Open Web，Shift+Tab 回到设备按钮。案例与独立入口可达，嵌入入口被跳过，见 UX-02。 |

**UX-01 · Medium · Web 重排完成后缺少可见的 Undo。** 沿桌面路径应用重排，返回计划后用按钮角色查询未找到 Undo。远离页面内其他流程的初次访客无法直接撤销刚提交的局部改动，与案例对撤销的说明不一致。对应现有「用户控制与自由」和任务流程完成状态。本结论针对上述路径。修复后用同一路径验证 Undo 恢复原计划。

## 原始说明与现有规则的差异

- `interface-review` 先固定变更范围，读 diff 两侧并追到实际呈现界面，用前后证据归因。现有 ux-audit 能描述现状，没有对应的变更归因步骤。 [原始说明](https://raw.githubusercontent.com/jakubkrehel/skills/main/skills/interface-review/SKILL.md)
- `break` 从组件实际能接收的输入和状态选场景，在临时页面复用真实组件。现有流程已要求检查加载、错误和恢复，但没有给出组件级的状态选择和触发办法。本次保留原页面上下文，因为宿主与 iframe 的焦点边界和备用入口就是检查对象。 [原始说明](https://raw.githubusercontent.com/jakubkrehel/skills/main/skills/break/SKILL.md) · [场景说明](https://raw.githubusercontent.com/jakubkrehel/skills/main/skills/break/scenarios.md)
- `better-layout` 特别检查真实内容变长时的换行、截断和控件可达性，并从布局失效处选择宽度。现有清单已含 320 CSS px 回流、文本缩放和焦点遮挡，缺少将实际长文本与关键组件放在同一窄容器内检查的提示。 [原始说明](https://raw.githubusercontent.com/jakubkrehel/skills/main/skills/better-layout/SKILL.md) · [响应式细则](https://raw.githubusercontent.com/jakubkrehel/skills/main/skills/better-layout/spacing-and-adaptivity.md)

## 第二轮：组件状态与真实 diff

| 场景 | 触发、观察与影响 | 对照判断 |
| --- | --- | --- |
| UX-02 · Medium · 第 03 节 iframe 无顺序键盘入口 | 原型加载后，最后一个设备按钮与 Open Web 之间，Tab 和 Shift+Tab 都跳过 iframe。从内部第一个按钮 Shift+Tab 会返回设备按钮，另一次从内部向前 Tab 28 次到 Open Web。纯键盘用户须离开内嵌体验，换用独立入口。 | 第一轮已见，键盘可操作性已有覆盖。第二轮明确了双向入口和出口。对比真实提交 `cc4f217ead3343043f6ea813a77e70a027c2f656` → `3a230b96006b8d4b02b3efd5459fbdae26d41dee`。同一 1440×900 视口下，旧版从最后一个设备按钮按 Tab 进入 iframe 内的 Plan，新版到 Open Web。diff 将静态 iframe 换成延迟挂载的 iframe 并加入 `tabindex="-1"`。当前基线仍复现。修复后从宿主两侧复查进入和退出。 |
| UX-03 · Medium · 第 03 节加载时失去预览，失败后缺少页面内恢复提示 | 在临时预览中延迟 Web 原型文档请求。挂起时海报已消失，嵌入区只剩标题栏与空白内容，释放请求后 Change D3–D4 可用。新会话阻断该文档后，海报仍消失，iframe 落到 Chromium 错误文档。故障仍开启时，通过 Open iPhone viewport 完成了 Change、Apply、Undo。等待者缺少就地进度，失败后需要猜测哪个入口可继续。 | 现有规则已覆盖弱网、失败及恢复，本次补上主动触发和保留故障验证备用入口。等待和失败是同一个恢复问题。复验应分别确认挂起、恢复和失败时的反馈，并实际操作备用入口。 |
| 320×844 · 实际长文案 | 案例第 03 节标题、操作说明、Pixel 9 Pro Fold 和备用链接用原始文案测试。标题和设备名可换行，页面宽度与 scrollWidth 均为 320 CSS px。未观察到可报告的文案溢出。 | 两次检查均未生成文案缺陷。320 px 默认 Web iframe 的按钮中央可被固定栏拦截。补验在其他滚动位置找到可命中的区域，详见下节。 |

## 更新后复跑

使用相同 Git 对象、Chrome、视口和触发方式。更新后的清单从任务中的嵌入和异步依赖触发检查，从实际 Git diff 触发回归检查。重复观察到键盘跳过 iframe、延迟期间空白且释放后恢复、失败时海报丢失并可经 iPhone 备用路径操作。保留 UX-02 和 UX-03 各一条。320 px 的正常换行、iframe 能退出、iPhone 备用路径成功均保留为结果，问题数未增加。这验证的是同一场景可重复执行，其他页面和独立审查者尚未复验。

## 补验：窄屏命中区域与线上入口

- **320×844，默认 Web 嵌入，临时预览。** iframe 内部视口为 306×179 CSS px。将 Change D3–D4 自动滚到视口中间时，命中的是 Review & book 固定栏。调整内部滚动位置后，用真实鼠标坐标成功打开 Change D3–D4，随后点击 See the diff、Confirm & replan 和 Use this plan。应用后仍未找到 Undo，与 UX-01 合并。线上相同宽度也测得 306×179，并能调整滚动位置打开 Change D3–D4。保留固定栏遮挡的观察证据，不将一次中央点失效记为入口不可用。
- **390×844，线上 iPhone 视口。** 设备按钮后的 Tab 仍跳到 Open Web。鼠标可在嵌入中完成 Change D3–D4 → Apply proposal → Undo plan change。Open iPhone viewport 打开独立 iPhone 页，Change D3–D4 能打开提案。
- **1440×844，线上独立 Web。** Open Web 打开独立页。Change D3–D4 可启动提案，浏览器显示正在检查路线、住宿和天气。此项验证到启动为止。

## 未验证

真实手机与折叠屏、读屏、200% 浏览器缩放、全部主题和语言、地图及后端服务、所有失败类型、390 px 线上默认 Web 的完整操作，及本次范围外提交的回归。模拟请求故障的结果适用于本次触发条件。
