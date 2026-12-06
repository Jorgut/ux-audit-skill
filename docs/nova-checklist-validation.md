# NOVA 跨案例复验

2026-12-06。用 ALTN VISION 的 NOVA 详细案例页复跑 TripMind 更新后的 UX 清单。范围为从案例到 HMI 原型的入口、嵌入边界及加载恢复。只读预览直接取自 Git 对象 `3b60dcdc221c604ef7cacdba38f57a850eda1ae9`。使用 Chrome 158.0.8127.108，视口为 1440×900 和 320×900 CSS px，外部资源请求阻断。未调查实际车辆行为。

## 关键组件状态

| 检查 | 触发和观察 | 判断 |
| --- | --- | --- |
| 相邻 iframe 的焦点 | 两个宽度下，从 Open cockpit prototype 按 Tab 进入第一个 iframe 的 Back to NOVA case study，反向返回宿主链接。320 px 下从底部链接连续按 Shift+Tab，先进入第二个 iframe 的 Demo Console，穿过内部控件后进入第一个 iframe 的 Demo Console。再按 Tab 进入第二个 iframe 的首个链接。 | 两个方向均有跨 iframe 的证据。只按一次 Shift+Tab 会看到焦点还在第二个 iframe 的内部，不能据此记录跳过或陷阱。将这一点补入清单。 |
| 窄屏和真实长文案 | 在 320 px 切换 EN 和中文。第二个原型的长说明分别为 24 px 和 26 px 高，容器和内容宽度同为 274 px，页面 scrollWidth 为 320 px。 | 两种实际文案均换行，未观察到横向溢出。 |
| 嵌入等待及失败 | 在 1440 px 先挂起两个 iframe 的文档请求。等待期间内嵌区未加载，说明仍显示如何操作 NAV / DRIVE。释放后，原型的 Demo Console 可见。另开会话，仅阻断嵌入文档，两处落到 Chromium 错误文档，宿主仍显示操作说明；点击 Open live HMI 后独立文档返回 200。 | 一条加载与恢复问题。等待期间缺少就地状态提示，失败后访客需要从案例其他位置寻找入口。独立文档可打开，Demo Console 的点击仍被加载遮罩拦住。预览同时拦截外部资源，备用路径能否完成操作仍未验证。 |

## 实际 UI diff

复查 `f51ef8d83553aadeede347fc17c2a7867efae75f` → `35a9471f151f8279ea3489a73aa36a32cf482d8a`。在 1440×900 对照相同操作。提交在详细案例页替换了两个 Open live HMI 的地址和两个 iframe 的文档地址。旧版两个 iframe 与可见的 Open live HMI 均请求不存在的 `/projects/work/navigation-v6/index.html`，均返回 404。新版三个实际请求均返回 200，并渲染出原型控件。另一处相同文案的链接只核对了源码。这个 diff 修复已有的入口故障。本次模拟的异常反馈问题没有由该 diff 引入。

## 验证边界

二次复查用同一浏览器验证了相邻 iframe 和模拟故障的不同结果，新增的清单提示只收紧焦点判断。独立审查者、线上部署一致性、外部地图与原型内完整 NAV / DRIVE 流程未验证。

## 独立复验

第二位审查者使用同一份清单和固定提交，在隔离 Chrome 中复跑。开始前只给出规则、案例路径和提交范围。

- 在 1440×900 对照两个 iframe 和两个 Open live HMI 链接。修复前四个请求均返回 404，修复后均返回 200。两个 iframe 均显示 NOVA HMI、地图引擎和画布，座舱模式的查询参数仍保留。补齐了首次复查中只通过源码核对的第二个独立入口。
- 另测地图引擎依赖故障。挂起两种地图引擎脚本时，原型显示 `Loading real map layers` 状态。阻断后出现 `Concept preview unavailable: no supported map engine could be loaded.`，视图按钮均不可操作，界面没有重试入口。保持阻断条件并用键盘打开独立页，独立页出现同一错误。它与只阻断 iframe 文档是两种触发条件，备用入口只加载成功不足以证明用户可继续操作。
- 地图加载完成后，正向和反向均通过键盘进出两个 iframe，乘客媒体的 MUSIC、PODCASTS、VIDEO 可见焦点。主 HMI 内的 NAV / DRIVE 未出现在焦点顺序。案例页在 1440×900 下把 HMI iframe 渲染为约 411 px 高，而 demo 的 `max-height:420px` 规则隐藏了视图切换控件。说明仍要求使用 NAV / DRIVE。这个状态同时影响鼠标和键盘用户，归为嵌入尺寸造成的任务操作缺失。该样式不在所审链接修复的 diff 中。
- 同一宿主宽度下，主 HMI 与乘客座舱的内部视口分别为 731×411 和 667×375。只阻断嵌入文档时，宿主维持原操作说明；保持阻断并用 Enter 打开独立页后，地图加载完成，DRIVE 可用。这个结果补齐了首次预览因外部依赖受限而未验证的备用路径。
