# ROGUE DOME · 穹顶叛变

![cover](cover.png)

**在线试玩 / Play online: <https://SHBT2025.github.io/weilaifpsm4/>**

**版本 / Version: v1.4（2026-12-24）**

## 中文

纯代码生成的网页 FPS。整个游戏是一个 HTML 文件，Three.js r128 与后处理管线全部内联，除页面内嵌的一段站长自用流量统计脚本外，没有任何外部模型、贴图、音频或网络请求。机械犬、无人机、武器与第一人称手臂、建筑立面、载具、磁浮列车、爆炸特效和全部材质贴图都在运行时由代码生成。

- **玩法**：切断三处上行中继，然后前往东南停机坪撤离。敌人是无人机与机械犬，武器是脉冲步枪、电磁手枪和 EMP 脉冲。
- **v1.1 新增**：地图物品可破坏并带物理（汽油桶、悬浮车会爆炸，玻璃会碎，杂物会被打飞）；梯子、楼梯、电梯和可进入大楼，能走到空中轻轨站台；城市外圈新增四个街区。
- **v1.2 新增**：修复偶发闪屏与大块黑斑（两处 NaN 顶点）和站在高平台上画面持续抖动；武器视图缩小到右下角，右键开镜改为狙击镜；轻轨轨道变成可走的实体，列车迎面撞上直接撞死，擦到车身会扣血。
- **v1.3 新增**：游戏更名为《ROGUE DOME · 穹顶叛变》（其余文案如「未来都市」「第 9 区」不变）；鼠标灵敏度改为 ×0.05 ~ ×5.00 的等比对数滑块（每拖 10% 行程视角速度约变 1.6 倍，默认 ×1.00 在 65% 位置，并显示极慢 / 偏慢 / 标准 / 偏快 / 极快）；新增隐藏武器「光剑」——五栋可进入大楼「顶楼数下来第二层」的房间后侧各放一只军用金属箱，打坏后掉出光剑，走近拾取后按 3（或 Q 循环）装备。光剑默认长 1.5 m，右键循环 3 m → 5 m → 1.5 m；左键五套劈砍招式（斜劈 / 右横斩 / 上撩 / 左横斩 / 突刺）轮换；能量 100 单位，1.5 m 待机与空挥不耗能，劈砍命中任何东西扣一次能耗（2.0 / 2.8 / 3.6），3 m / 5 m 档位待机持续耗能（1.2 / 2.5 每秒）；耗尽自动熄刀，到完好的悬浮车旁按住 E 接汽车电池充能（20 单位/秒，充到 10 重新点亮）。
- **v1.4 新增**：首页标题下方新增醒目的「使用 MiniMax M4 纯代码生成」声明；左侧操作按钮下方新增作者与链接信息（2026年 12月 · 作者 SHBT2025、GitHub 开源地址、作者 抖音号 TE_earth、YouTube 频道），两个链接点击后均在新窗口打开；矮屏窗口下首页自动压缩排版，保证内容完整可见。
- **操作**：WASD 移动，鼠标转视角，左键射击（光剑：劈砍），右键举枪瞄准（光剑：调节长度 1.5 → 3 → 5 m），R 换弹，Q 或 1/2/3 切换步枪、手枪与光剑（3 号需先找到光剑），按住 E 切断中继 / 汽车旁给光剑充能（电梯厅里按 E 呼叫电梯 / 选层），F 电磁脉冲，空格跳跃，Shift 冲刺，C 蹲下，Esc 或 P 暂停。朝梯子走过去即可攀爬，W / S 上下。触屏设备有虚拟摇杆与按钮。
- **离线可玩**：下载 `index.html`，用桌面浏览器直接打开即可。

## English

A fully code-generated web FPS shipped as a single HTML file. Three.js r128 and the post-processing pipeline are inlined; there are no external models, textures or audio files, and no network requests apart from the site owner's own traffic-analytics script embedded in the page. The mech hounds, drones, weapons and first-person arms, building facades, vehicles, maglev train, explosion effects and every material texture are generated procedurally at runtime.

- **Gameplay**: cut three uplink relays, then extract at the south-east landing pad. Enemies are drones and mech hounds; you carry a pulse rifle, an EM pistol and an EMP.
- **New in v1.1**: destructible props with physics (fuel drums and hover cars explode, glass shatters, loose props get knocked around); ladders, stairs, lifts and enterable buildings lead up to the maglev station; four new districts around the city.
- **New in v1.2**: fixed the intermittent flicker and large black patches (two NaN vertex sources) and the constant screen shake when standing still on a raised platform; the weapon view is smaller and tucked into the bottom-right corner, with a scope overlay on right click; the maglev track is now solid and walkable — a head-on hit from the train kills instantly, a side hit costs health.
- **New in v1.3**: renamed to ROGUE DOME · 穹顶叛变 (all other copy such as "未来都市" and "第 9 区" is unchanged); mouse sensitivity is now a logarithmic ×0.05 – ×5.00 slider (every 10% of travel changes look speed by about 1.6×, default ×1.00 sits at 65%, with a 极慢 / 偏慢 / 标准 / 偏快 / 极快 readout); new hidden weapon "光剑" (lightsaber) — each of the five enterable buildings hides a military crate in the back corner of the room on the second floor from the top; break the crate to drop the saber, walk over it to pick it up and press 3 (or Q to cycle) to equip. The blade is 1.5 m by default; right click cycles 3 m → 5 m → 1.5 m; left click chains five swings (diagonal slash / right slash / rising slash / left slash / thrust). Energy holds 100 units: no drain while idle or swinging at 1.5 m, each hit costs 2.0 / 2.8 / 3.6, and the 3 m / 5 m settings drain 1.2 / 2.5 per second while held; at zero the blade shuts off — hold E next to an intact hover car to charge from its battery (20 units/s, relights at 10).
- **New in v1.4**: a prominent "使用 MiniMax M4 纯代码生成" badge now sits right under the game title on the home screen; below the left-hand menu buttons there is now an author block (2026年 12月 · 作者 SHBT2025, the GitHub link, Douyin ID TE_earth and the YouTube channel) whose links open in a new tab; the title layout compacts itself on short windows so nothing is cut off.
- **Controls**: WASD move, mouse look, left click fire (saber: slash), right click aim down sights (saber: cycle blade length 1.5 → 3 → 5 m), R reload, Q or 1/2/3 switch rifle, pistol and saber (3 needs the saber found first), hold E to cut a relay / charge the saber next to a car (press E at a lift to call it / pick a floor), F EMP, Space jump, Shift sprint, C crouch, Esc or P pause. Walk into a ladder to climb it, W / S to go up and down. Touch devices get a virtual stick and on-screen buttons.
- **Offline**: download `index.html` and open it in a desktop browser.

## 说明 / Notes

- 由 MiniMax M4 在 MiniMax Code 中生成。
- 需要支持 WebGL 2 的桌面浏览器和键鼠。
- 本仓库只放构建产物 `index.html`；分模块源码与构建脚本在本地工程里。
- 已验证：无头 Chrome 全流程自测（切三处中继 → 撤离 → 阵亡 → 重开）通过；爬梯、走楼梯、坐电梯到轻轨站台通过；可破坏物与爆炸物理通过；外圈街区走通；低画质路径无报错；光剑专项测试（金属箱位置与室内判定、打坏掉落、拾取与 HUD、右键调长、待机/命中耗能、空挥不耗能、五套招式命中敌人与可破坏物、耗尽熄刀、汽车电池充能、重开重置）全部通过；本轮另做 NaN 扫描（2,426,580 个顶点坏值 0）与全图 13,194 个站立点抖动扫描（抖动 0）；v1.4 首页在 1280×720、1366×768、1920×1080、1024×600 四档窗口下无溢出、无重叠，两处外链均为新窗口打开。
- 已知不足：只在软件渲染下跑过，真实显卡帧率未测；阴影贴图隔帧更新，移动物体的影子晚一帧。

---

Generated with MiniMax M4. Built as a single self-contained HTML file with Three.js r128; no external assets apart from the site owner's analytics script.
