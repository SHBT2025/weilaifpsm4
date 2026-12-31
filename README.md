# ROGUE DOME · 穹顶叛变

![cover](cover.png)

**在线试玩 / Play online: <https://SHBT2025.github.io/weilaifpsm4/>**

**版本 / Version: v2.5（2026-12-31）**

**联机版服务器 / Online server: <https://9.axxxt.com/>**（源码仓库：[SHBT2025/roguedome-online](https://github.com/SHBT2025/roguedome-online)）

## 中文

纯代码生成的网页 FPS。整个游戏是一个 HTML 文件，Three.js r128 与后处理管线全部内联，除页面内嵌的一段站长自用流量统计脚本外，没有任何外部模型、贴图、音频或网络请求。机械犬、无人机、武器与第一人称手臂、建筑立面、载具、磁浮列车、爆炸特效和全部材质贴图都在运行时由代码生成。

- **玩法**：切断三处上行中继，然后前往东南停机坪撤离。敌人是无人机与机械犬，武器是脉冲步枪、电磁手枪和 EMP 脉冲。
- **v1.1 新增**：地图物品可破坏并带物理（汽油桶、悬浮车会爆炸，玻璃会碎，杂物会被打飞）；梯子、楼梯、电梯和可进入大楼，能走到空中轻轨站台；城市外圈新增四个街区。
- **v1.2 新增**：修复偶发闪屏与大块黑斑（两处 NaN 顶点）和站在高平台上画面持续抖动；武器视图缩小到右下角，右键开镜改为狙击镜；轻轨轨道变成可走的实体，列车迎面撞上直接撞死，擦到车身会扣血。
- **v1.3 新增**：游戏更名为《ROGUE DOME · 穹顶叛变》（其余文案如「未来都市」「第 9 区」不变）；鼠标灵敏度改为 ×0.05 ~ ×5.00 的等比对数滑块（每拖 10% 行程视角速度约变 1.6 倍，默认 ×1.00 在 65% 位置，并显示极慢 / 偏慢 / 标准 / 偏快 / 极快）；新增隐藏武器「光剑」——五栋可进入大楼「顶楼数下来第二层」的房间后侧各放一只军用金属箱，打坏后掉出光剑，走近拾取后按 3（或 Q 循环）装备。光剑默认长 1.5 m，右键循环 3 m → 5 m → 1.5 m；左键五套劈砍招式（斜劈 / 右横斩 / 上撩 / 左横斩 / 突刺）轮换；能量 100 单位，1.5 m 待机与空挥不耗能，劈砍命中任何东西扣一次能耗（2.0 / 2.8 / 3.6），3 m / 5 m 档位待机持续耗能（1.2 / 2.5 每秒）；耗尽自动熄刀，到完好的悬浮车旁按住 E 接汽车电池充能（20 单位/秒，充到 10 重新点亮）。
- **v1.4 新增**：首页标题下方新增醒目的「使用 MiniMax M4 纯代码生成」声明；左侧操作按钮下方新增作者与链接信息（2026年 12月 · 作者 SHBT2025、GitHub 开源地址、作者 抖音号 TE_earth、YouTube 频道），两个链接点击后均在新窗口打开；矮屏窗口下首页自动压缩排版，保证内容完整可见。
- **v1.5 新增（联机版）**：首页按钮区新增「联机版」按钮，进入人类抵抗军阵营——随机在 5 栋大楼的室内出生点出生，单房间最多 20 人（管理员可调），阵亡后 5 秒冷却在随机室内出生点重新部署。第 1 波开始后无限波，每波结束休息 30 秒，每波机器数量递增（机械狗与无人机都变多）而单台数值不变；所有人类同时阵亡则退回第 1 波重来，其他玩家可随时加入继续打。机器狗会探路冲进建筑室内搜寻人类，发现目标会通知周围机器包抄；机器玩家击毁后直接从另一台机器身上复活。游戏无需注册即可直接参战，需要记录分数时可用用户名 + 密码（均 8 位以上、无邮箱验证）注册账号。按住 `Tab` 查看战况与每人统计（击杀/死亡/积分/存活/延迟、机器方单位数、人类存活数、波次与阶段）。标题画面背景大楼楼顶的广告牌「AxxxT.com」是隐藏入口：点击它可加入机器大军并选择控制机械狗（近战扑击）或无人机（远程射击），按 `L` 发信号呼叫周围机器。管理员账号在大厅登录后可进入上帝视角观察整个战区、查看在线人数与阵营、踢人、修改人数上限与每波机器配置、即时加减机器狗/无人机、立即开波或重置。
- **v1.6 新增（联机版更新 + 修复）**：
  - 波次改版：每 3 分钟固定倒计时，到点必来下一波（无论场上旧机器是否清完，旧机器保留，场上 AI 总数上限 80）；顶部/HUD/大厅/计分板/管理员面板显示「下波 m:ss」；清场只发一次奖励并播报，不再切换休息阶段。
  - 机器狗 AI：全图随机巡逻（约 55% 街道 + 45% 各楼各层，不蹲守固定点）；被人类攻击时通知 38m 内队友支援；修复机器狗卡住/不会走楼梯与包抄点跑偏的问题。
  - 机器狗玩家重做：背挂小口径机枪（左键连发，300 发，服务器权威扣弹并逐发回执），右键或 F 扑击（更快更猛，撞碎玻璃/撞飞或引爆道具，命中人类附带击退与震屏），P 键切换第一/第三人称视角（Q 键保持切枪不变）；被击毁换机复活后弹药补满。
  - 补给点 28 处（楼内每层楼梯口 23 处 + 街道 5 处，黄色补给箱/光柱/地面环/雷达黄点）：人类靠近自动补满步枪弹匣与备弹；机器狗靠近自动补满机枪弹药。
  - 联机光剑：修复联机模式下打碎武器箱掉出的光剑无法拾取的问题。
  - 其他修复：爆炸焦痕不再悬浮贴在楼梯中间；注册规则放宽为用户名 3~24 位（字母/数字/下划线/中文/短横线/点）、密码 6~72 位（无组合复杂度要求，替代 v1.5 的 8 位要求），并修复注册请求偶发失败/卡住的问题。
- **v2.4 新增（修复）**：黑色柱子门「空气墙」——管线架（两根黑色立柱 + 横梁 + 顶部管线）原先用一个整体外包盒做碰撞，把两柱之间整条空间堵死，看着是门却走不进去；现在只给两根立柱和头顶的横梁/管线加紧凑碰撞盒，全图 6 处都能从门洞中间穿过去。联机模式 HUD 延迟读数改为取最近 5 次采样的中位数（原先的指数平滑会被一次网络尖峰顶高），采样间隔 2.5s → 1s 且改由墙钟定时器驱动（不再受帧率影响，丢一次 pong 会自动重发）。（v1.7~v2.3 的版本说明未回填到本 README，那几轮只在联机仓库写了发布说明。）
- **v2.5 新增（联机角色重做）**：联机模式里其他玩家的角色不再是「方块人」，换成正式的抵抗军士兵模型——头盔面罩、胸甲、肩甲、背包、护膝战靴、双手持枪，会投影；走动时大腿摆动、屈膝、躯干前倾，站着不动时只有呼吸起伏；离得远（>130m）时只显示名字标签。（v1.7~v2.3 的版本说明未回填到本 README，那几轮只在联机仓库写了发布说明。）
- **操作**：WASD 移动，鼠标转视角，左键射击（光剑：劈砍），右键举枪瞄准（光剑：调节长度 1.5 → 3 → 5 m），R 换弹，Q 或 1/2/3 切换步枪、手枪与光剑（3 号需先找到光剑），按住 E 切断中继 / 汽车旁给光剑充能（电梯厅里按 E 呼叫电梯 / 选层），F 电磁脉冲，空格跳跃，Shift 冲刺，C 蹲下，Esc 或 P 暂停（联机版：按住 Tab 看战况；机器狗左键 = 机枪、右键或 F = 扑击、P = 切换第一/第三人称视角、L = 呼叫支援；单机时 P 仍为暂停）。朝梯子走过去即可攀爬，W / S 上下。触屏设备有虚拟摇杆与按钮。
- **离线可玩**：下载 `index.html`，用桌面浏览器直接打开即可。

## English

A fully code-generated web FPS shipped as a single HTML file. Three.js r128 and the post-processing pipeline are inlined; there are no external models, textures or audio files, and no network requests apart from the site owner's own traffic-analytics script embedded in the page. The mech hounds, drones, weapons and first-person arms, building facades, vehicles, maglev train, explosion effects and every material texture are generated procedurally at runtime.

- **Gameplay**: cut three uplink relays, then extract at the south-east landing pad. Enemies are drones and mech hounds; you carry a pulse rifle, an EM pistol and an EMP.
- **New in v1.1**: destructible props with physics (fuel drums and hover cars explode, glass shatters, loose props get knocked around); ladders, stairs, lifts and enterable buildings lead up to the maglev station; four new districts around the city.
- **New in v1.2**: fixed the intermittent flicker and large black patches (two NaN vertex sources) and the constant screen shake when standing still on a raised platform; the weapon view is smaller and tucked into the bottom-right corner, with a scope overlay on right click; the maglev track is now solid and walkable — a head-on hit from the train kills instantly, a side hit costs health.
- **New in v1.3**: renamed to ROGUE DOME · 穹顶叛变 (all other copy such as "未来都市" and "第 9 区" is unchanged); mouse sensitivity is now a logarithmic ×0.05 – ×5.00 slider (every 10% of travel changes look speed by about 1.6×, default ×1.00 sits at 65%, with a 极慢 / 偏慢 / 标准 / 偏快 / 极快 readout); new hidden weapon "光剑" (lightsaber) — each of the five enterable buildings hides a military crate in the back corner of the room on the second floor from the top; break the crate to drop the saber, walk over it to pick it up and press 3 (or Q to cycle) to equip. The blade is 1.5 m by default; right click cycles 3 m → 5 m → 1.5 m; left click chains five swings (diagonal slash / right slash / rising slash / left slash / thrust). Energy holds 100 units: no drain while idle or swinging at 1.5 m, each hit costs 2.0 / 2.8 / 3.6, and the 3 m / 5 m settings drain 1.2 / 2.5 per second while held; at zero the blade shuts off — hold E next to an intact hover car to charge from its battery (20 units/s, relights at 10).
- **New in v1.4**: a prominent "使用 MiniMax M4 纯代码生成" badge now sits right under the game title on the home screen; below the left-hand menu buttons there is now an author block (2026年 12月 · 作者 SHBT2025, the GitHub link, Douyin ID TE_earth and the YouTube channel) whose links open in a new tab; the title layout compacts itself on short windows so nothing is cut off.
- **New in v1.5 (online mode)**: a new "联机版" button on the home screen joins the human resistance — you spawn at a random indoor spawn point inside one of the five enterable buildings, up to 20 humans per single room (admin-adjustable), and after dying you redeploy at a random indoor spawn after a 5-second cooldown. From wave 1 the waves never end, with a 30-second rest after each wave and a growing number of mech hounds and drones (their individual stats stay the same); if every human is dead at once the humans lose and the match restarts from wave 1, while other players can drop in at any time. Mech hounds pathfind into building interiors to hunt humans and call nearby robots to flank when they find one; a destroyed robot player respawns directly in another robot. No registration is needed to play; to keep score, register with a username and password (both 8+ characters, no e-mail verification). Hold `Tab` for the scoreboard (per-player kills/deaths/score/alive/ping, robot units, living humans, wave and phase). The billboard "AxxxT.com" on the roof of the background tower on the title screen is a hidden entrance: click it to join the robot army and pick a mech hound (melee lunge) or a drone (ranged bolts); press `L` to signal nearby robots. An admin account (configured only on the server) can log in from the lobby and enter a god-view to watch the whole zone, see online players and their factions, kick players, change the human cap and per-wave robot settings, add/remove hounds and drones instantly, and start the wave or reset.
- **New in v1.6 (online update & fixes)**:
  - Wave rework: fixed 3-minute countdown — the next wave always arrives on time even if old robots are still alive (old robots stay; total AI capped at 80); the top HUD, lobby, scoreboard and admin panel show "下波 m:ss"; clearing the field grants the bonus once and announces it without switching back to a rest phase.
  - Mech-hound AI: random patrols across the whole map (~55% streets, 45% building floors, no camping); when a human attacks a hound, allies within 38 m are alerted; fixed hounds getting stuck / failing to use stairs and flank points drifting away.
  - Robot-player rework: back-mounted light machine gun (left click, 300 rounds, server-authoritative ammo with per-shot ack), right click or F to lunge (faster and harder — shatters glass, knocks props away or sets off explosives, knocks back and shakes the screen of a hit human), P toggles first/third-person view (Q still cycles weapons); respawning in another robot refills the ammo.
  - 28 supply stations (23 at stair landings on every floor of the 5 buildings + 5 on the streets; yellow crate / light beam / floor ring / radar dots): humans nearby get a full rifle magazine and reserve; mech hounds nearby get a full MG belt.
  - Online saber: fixed dropped sabers (from broken weapon crates) not being pickable in online mode.
  - Other fixes: explosion scorch marks no longer float in the middle of stairs; registration relaxed to usernames of 3–24 characters (letters/digits/underscore/Chinese/hyphen/dot) and passwords of 6–72 characters (no complexity rules, replacing the 8-character rule from v1.5), plus a fix for registration requests occasionally failing or hanging.
- **New in v2.4 (fixes)**: the invisible wall at the black "pipe-rack" gates — the rack (two black posts + beam + pipes on top) used a single bounding-box collider that sealed the whole space between the posts, so a gate you could see was impossible to walk through; it now only collides on the two posts and the overhead beam/pipes, and all 6 racks can be walked through. In online mode the HUD ping readout now shows the median of the last 5 samples (the old exponential average was pushed up by a single network spike), samples every 1s on a wall-clock timer instead of every 2.5s on the frame loop (so a low frame rate no longer stretches the interval), and resends a ping when a pong is lost. (Release notes for v1.7–v2.3 were never back-filled into this README; those rounds only documented the online server repo.)
- **New in v2.5 (online character rework)**: other players in online mode are no longer block figures — they are now proper resistance soldiers with a helmet and visor, chest plate, pauldrons, backpack, knee pads, boots and a two-handed rifle, casting shadows; while moving the thighs swing, the knees bend and the torso leans, and when standing still only breathing shows; beyond 130 m only the name tag is drawn. (Release notes for v1.7–v2.3 were never back-filled into this README; those rounds only documented the online server repo.)
- **Controls**: WASD move, mouse look, left click fire (saber: slash), right click aim down sights (saber: cycle blade length 1.5 → 3 → 5 m), R reload, Q or 1/2/3 switch rifle, pistol and saber (3 needs the saber found first), hold E to cut a relay / charge the saber next to a car (press E at a lift to call it / pick a floor), F EMP, Space jump, Shift sprint, C crouch, Esc or P pause (online mode: hold Tab for the scoreboard; as a mech hound, left click fires the MG, right click or F lunges, P toggles first/third-person view, L sends a signal; in single-player P still pauses). Walk into a ladder to climb it, W / S to go up and down. Touch devices get a virtual stick and on-screen buttons.
- **Offline**: download `index.html` and open it in a desktop browser.

## 说明 / Notes

- 由 MiniMax M4 在 MiniMax Code 中生成。
- 需要支持 WebGL 2 的桌面浏览器和键鼠。
- 本仓库只放构建产物 `index.html`；分模块源码与构建脚本在本地工程里。
- 已验证：无头 Chrome 全流程自测（切三处中继 → 撤离 → 阵亡 → 重开）通过；爬梯、走楼梯、坐电梯到轻轨站台通过；可破坏物与爆炸物理通过；外圈街区走通；低画质路径无报错；光剑专项测试（金属箱位置与室内判定、打坏掉落、拾取与 HUD、右键调长、待机/命中耗能、空挥不耗能、五套招式命中敌人与可破坏物、耗尽熄刀、汽车电池充能、重开重置）全部通过；本轮另做 NaN 扫描（2,426,580 个顶点坏值 0）与全图 13,194 个站立点抖动扫描（抖动 0）；v1.4 首页在 1280×720、1366×768、1920×1080、1024×600 四档窗口下无溢出、无重叠，两处外链均为新窗口打开；v1.5 联机服务端/协议/浏览器端到端共 153 + 61 + 89 项测试全部通过（波次与休息、室内出生、阵亡重生、机器狗寻路进楼与呼叫包抄、机器玩家 L 信号/扑击/换机复活、注册登录与战绩、Tab 计分板、管理员面板与踢人、屋顶广告牌隐藏入口与点击判定），单机回归（光剑 62 项 PASS、场景/物理 16 项 PASS）全部通过。
- v1.6 回归：联机服务端房间测试 202 项、WebSocket 协议测试 67 项、浏览器端到端 107 项、机器狗寻路诊断 30 项全部通过；单机光剑回归 62 项 PASS、场景/物理 16 项 PASS；诊断确认楼梯中段爆炸不再产生悬浮焦痕（室内平地与街面焦痕仍正常贴地）、单机与联机光剑掉落拾取均正常。覆盖：3 分钟固定倒计时波次（到点必来/旧机器保留/maxBots 上限/清场奖励仅一次）、28 处补给点渲染与人类自动补弹、机器狗 HUD 机枪行/左键连发扣弹/F 与右键扑击/P 第一第三人称切换/换机复活补满弹药、受伤呼叫 38m 队友、巡逻随机分布、新注册规则（用户名 3~24 位含点/短横线/中文、密码 6~72 位无组合要求）与联机光剑拾取。生产环境（https://9.axxxt.com）实测：首页哈希与构建一致、15 项 HTTP/HTTPS/WSS 检查、15 项浏览器冒烟、8 项新功能检查（28 处补给点/新注册规则/机器狗初始 300 发/帧携带下一波时间）以及真实页面走到补给点自动补满步枪（30/240）并显示「下波 3:00」全部通过；GitHub Pages 页面哈希一致且浏览器冒烟 15 项通过。
- v2.4 回归：单机全流程自测（verify）无失败项、光剑专项（saber）全部通过、越界回归 16/16、管线架专项 25/25；联机服务端 / 协议 / 浏览器端到端 458 + 72 + 158 项与机器狗诊断 34 项全部通过（联机版发布说明见 roguedome-online 仓库 README 的「v2.4 修复」）。
- v2.5 回归：单机全流程自测（verify）无失败项、光剑专项（saber）全部通过、越界回归 16/16、管线架专项 25/25；联机服务端 / 协议 / 浏览器端到端 458 + 72 + 160 项（新增 2 项人类角色模型与步态）、延迟模拟 18 项与机器狗诊断 34 项全部通过。
- 已知不足：只在软件渲染下跑过，真实显卡帧率未测；阴影贴图隔帧更新，移动物体的影子晚一帧。

---

Generated with MiniMax M4. Built as a single self-contained HTML file with Three.js r128; no external assets apart from the site owner's analytics script.
