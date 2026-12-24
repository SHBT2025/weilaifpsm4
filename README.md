# NEON BREACH · 晴空断线

![cover](cover.png)

**在线试玩 / Play online: <https://SHBT2025.github.io/weilaifpsm4/>**

**版本 / Version: v1.2（2026-12-24）**

## 中文

纯代码生成的网页 FPS。整个游戏是一个 HTML 文件，Three.js r128 与后处理管线全部内联，除页面内嵌的一段站长自用流量统计脚本外，没有任何外部模型、贴图、音频或网络请求。机械犬、无人机、武器与第一人称手臂、建筑立面、载具、磁浮列车、爆炸特效和全部材质贴图都在运行时由代码生成。

- **玩法**：切断三处上行中继，然后前往东南停机坪撤离。敌人是无人机与机械犬，武器是脉冲步枪、电磁手枪和 EMP 脉冲。
- **v1.1 新增**：地图物品可破坏并带物理（汽油桶、悬浮车会爆炸，玻璃会碎，杂物会被打飞）；梯子、楼梯、电梯和可进入大楼，能走到空中轻轨站台；城市外圈新增四个街区。
- **v1.2 新增**：修复偶发闪屏与大块黑斑（两处 NaN 顶点）和站在高平台上画面持续抖动；武器视图缩小到右下角，右键开镜改为狙击镜；轻轨轨道变成可走的实体，列车迎面撞上直接撞死，擦到车身会扣血。
- **操作**：WASD 移动，鼠标转视角，左键射击，右键举枪瞄准，R 换弹，Q 或 1/2 切换步枪与手枪，按住 E 切断中继（电梯厅里按 E 呼叫电梯 / 选层），F 电磁脉冲，空格跳跃，Shift 冲刺，C 蹲下，Esc 或 P 暂停。朝梯子走过去即可攀爬，W / S 上下。触屏设备有虚拟摇杆与按钮。
- **离线可玩**：下载 `index.html`，用桌面浏览器直接打开即可。

## English

A fully code-generated web FPS shipped as a single HTML file. Three.js r128 and the post-processing pipeline are inlined; there are no external models, textures or audio files, and no network requests apart from the site owner's own traffic-analytics script embedded in the page. The mech hounds, drones, weapons and first-person arms, building facades, vehicles, maglev train, explosion effects and every material texture are generated procedurally at runtime.

- **Gameplay**: cut three uplink relays, then extract at the south-east landing pad. Enemies are drones and mech hounds; you carry a pulse rifle, an EM pistol and an EMP.
- **New in v1.1**: destructible props with physics (fuel drums and hover cars explode, glass shatters, loose props get knocked around); ladders, stairs, lifts and enterable buildings lead up to the maglev station; four new districts around the city.
- **New in v1.2**: fixed the intermittent flicker and large black patches (two NaN vertex sources) and the constant screen shake when standing still on a raised platform; the weapon view is smaller and tucked into the bottom-right corner, with a scope overlay on right click; the maglev track is now solid and walkable — a head-on hit from the train kills instantly, a side hit costs health.
- **Controls**: WASD move, mouse look, left click fire, right click aim down sights, R reload, Q or 1/2 switch rifle and pistol, hold E to cut a relay (press E at a lift to call it / pick a floor), F EMP, Space jump, Shift sprint, C crouch, Esc or P pause. Walk into a ladder to climb it, W / S to go up and down. Touch devices get a virtual stick and on-screen buttons.
- **Offline**: download `index.html` and open it in a desktop browser.

## 说明 / Notes

- 由 MiniMax M4 在 MiniMax Code 中生成。
- 需要支持 WebGL 2 的桌面浏览器和键鼠。
- 本仓库只放构建产物 `index.html`；分模块源码与构建脚本在本地工程里。
- 已验证：无头 Chrome 全流程自测（切三处中继 → 撤离 → 阵亡 → 重开）通过；爬梯、走楼梯、坐电梯到轻轨站台通过；可破坏物与爆炸物理通过；外圈街区走通；低画质路径无报错；本轮另做 NaN 扫描（2,397,012 个顶点坏值 0）与全图 13,149 个站立点抖动扫描（抖动 0）。
- 已知不足：只在软件渲染下跑过，真实显卡帧率未测；阴影贴图隔帧更新，移动物体的影子晚一帧。

---

Generated with MiniMax M4. Built as a single self-contained HTML file with Three.js r128; no external assets apart from the site owner's analytics script.
