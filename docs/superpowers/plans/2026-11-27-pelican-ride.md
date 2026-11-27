# 鹈鹕骑行（Pelican Ride）Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 单文件 Three.js 网页游戏：卡通鹈鹕在写实海边公路骑行，可加速/跳跃/转向躲车、捡鱼，闲置自动巡航看风景，入场运镜。

**Architecture:** 无尽跑酷模型——鹈鹕固定在 z≈0，世界物体（车辆/鱼/路标/棕榈）按速度向 +z 滚动并回收。状态机 `intro → ready → playing ⇄ idle(子状态) → crashed → playing`。全部几何体程序化生成，DOM 覆盖层做 HUD/面板，`window.__PELICAN__` 调试钩子供 Playwright 断言。

**Tech Stack:** Three.js 0.160.0（jsdelivr CDN + importmap，动态 import 带失败兜底）、原生 JS/CSS 内联、WebAudio 合成音效、Playwright MCP 验证。

**Spec:** `docs/2026-11-27-pelican-ride-design.md`

## Global Constraints

- 单文件 `index.html`，内联 JS/CSS；双击 file:// 可玩（因此不能用本地多模块文件）。
- 唯一外部依赖：`https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js`，动态 import + catch 显示中文错误覆盖层。
- 桌面键盘 + 移动触屏均可玩；目标 60fps；无外部模型/贴图/音频资源。
- UI 文案中文。项目目录 `/Users/sxmmer/intime/pelican-ride/`，git 仓库在此目录内。
- 测试方式：`python3 -m http.server 8765 --directory /Users/sxmmer/intime/pelican-ride`（后台），Playwright MCP 打开 `http://localhost:8765/`，用 `browser_console_messages`（无 error）、`browser_evaluate`（断言 `__PELICAN__`）、`browser_take_screenshot` + Read 目检。
- 每个任务结束 git commit，消息末尾加 `Co-Authored-By: Claude Code <noreply@anthropic.com>`。

## 核心常量（全任务共用，实现时放入顶部 CONFIG）

| 项 | 值 |
|---|---|
| 路面范围 | x ∈ [-6, 6]；玩家转向夹取 x ∈ [-5.2, 5.2] |
| 车道 | 同向 x = 1.8 / 4.2（车速 8–12），对向 x = -1.8 / -4.2（车速 10–14） |
| 速度 | 巡航 14，min 8，max 30；加速 10/s²，刹车 16/s²，无输入时向巡航回归 2/s² |
| 转向 | 按住时横向 8 u/s；车身倾斜 roll = -方向×0.25 |
| 跳跃 | vy₀ = 8.5，g = -22（顶点≈1.64，滞空≈0.77s）；仅地面可跳 |
| 玩家碰撞盒 | halfW 0.5，halfL 0.9 |
| 轿车 | halfW 0.9，halfL 2.0，高 1.3（可跳过）；卡车 halfW 1.1，halfL 3.2，高 2.4（跳不过） |
| 追尾相机 | pos(x×0.55, 4.3, 8.8) → lookAt(x×0.7, 1.6, -8)，lerp 5×dt；FOV 62 + 速度比×8 |
| 生成 | 车 z=-150，间隔 1.2–2.4s ÷ 难度系数（1 + min(distance/1000, 1)）；鱼每 2–4s 一串 3–5 个 |
| 闲置 | 5s 无输入进入；自动巡航 + 简单避车；任意输入立即退出 |
| 入场 | 7s CatmullRom 运镜；结束显示"按任意键出发" |
| 得分 | floor(distance) + fish×50；最佳里程存 localStorage `pelican-best` |
| dt | 每帧 clamp ≤ 0.05s |

## 调试钩子（Task 1 建立骨架，后续任务补齐）

```js
window.__PELICAN__ = {
  // getters: state('intro'|'ready'|'playing'|'crashed'), speed, x, y, score, fish,
  //          distance, idle(bool), carCount, fishCount, cameraPos()[x,y,z],
  //          wheelSpin()(rad), headYaw()(rad)
  skipIntro(), start(), reset(), forceIdle(),
  spawnCar(x, z, dir),   // dir: 1 同向, -1 对向
  spawnFish(x, z),
  setInput(name, down),  // 'accel'|'brake'|'left'|'right'|'jump'
}
```

## Review Focus

1. **CDN 加载失败** → 显示中文错误覆盖层而非白屏（Task 1 测）。
2. **撞车/重开时按键仍按住** → 状态切换必须清空输入标志，无卡住的加速（Task 5 测）。
3. **空中连按空格** → 不可二段跳，落地后才可再跳（Task 4 测）。
4. **转向冲出路面** → x 夹取在 [-5.2, 5.2]，不会骑进海里（Task 4 测）。
5. **闲置巡航撞车** → 自动避车，看风景不会死；任意键立即接管（Task 8 测）。
6. **移动端按钮触发页面滚动/缩放** → touch-action:none，按钮只控制游戏（Task 9 测）。

---

### Task 1: 脚手架 + 渲染循环 + 状态机 + 调试钩子

**Files:**
- Create: `index.html`（本任务后所有任务都改这一个文件）
- Create: `.gitignore`（忽略截图临时目录）

**Interfaces:**
- Produces: `window.__PELICAN__`（见上表，本任务先实现 state/speed/x/y/distance getters + start/reset/setInput，其余后续任务补）；内部 `state`、`input` 对象、`update(dt)`、`render()`、CONFIG 常量块、`showFatal(msg)` 错误覆盖层函数。

- [ ] **Step 1: git init + 起测试服务器**

`git init` 于项目目录；后台运行 `python3 -m http.server 8765 --directory /Users/sxmmer/intime/pelican-ride`。

- [ ] **Step 2: 写失败断言**

Playwright 打开 `http://localhost:8765/`，`browser_evaluate`: `() => window.__PELICAN__?.state`。
Expected: undefined（页面还不存在/404）。

- [ ] **Step 3: 实现骨架**

HTML：`<canvas>` 全屏、HUD/覆盖层容器（先空）、importmap、内联 module 脚本。脚本结构：CONFIG → 状态变量（初始 state='playing'，Task 7 改为 'intro'）→ 动态 `import('three')` 带 catch 调 `showFatal('资源加载失败，请检查网络后刷新')` → renderer（antialias、PCFSoftShadowMap、ACESFilmicToneMapping、SRGB）→ scene + 雾 + 半球光/方向光（带阴影）→ 相机 → resize 监听 → `requestAnimationFrame` 循环（dt clamp 0.05，调 update/render）→ 键盘监听写入 input（↑W=accel ↓S=brake ←A=left →D=right Space=jump，preventDefault 方向键/空格）→ `__PELICAN__` 骨架。占位地面平面保证画面非空。

- [ ] **Step 4: 验证**

刷新页面：console 无 error；evaluate `__PELICAN__.state === 'playing'`；截图见渲染画面（非白屏）。
错误兜底测试：evaluate 调用内部 showFatal 不可达时，用 `browser_run_code_unsafe` 拦截 CDN 请求后刷新，断言页面出现"加载失败"文案；测完解除拦截。

- [ ] **Step 5: Commit** `feat: scaffold renderer, state machine, debug hook`

---

### Task 2: 海边环境

**Files:** Modify `index.html`（新增 ENV 段）

**Interfaces:**
- Produces: `buildEnvironment(scene)` 返回 `{ update(dt, speed) }`；内部回收池：路标线/棕榈/礁石/护栏柱；海鸥组。`__PELICAN__.envInfo()` 返回 `{ palms, markings, gulls }` 计数。

- [ ] **Step 1: 写失败断言**

evaluate `__PELICAN__.envInfo?.()` → Expected: undefined。

- [ ] **Step 2: 实现环境**

天空：渐变穹顶 ShaderMaterial（顶蓝→地平线暖白）+ 太阳圆盘 + 几朵压扁球云。海面：左侧 400×400 PlaneGeometry(64×64 段)，每帧顶点正弦波动画，Phong 高光深蓝；岸边白色泡沫条。沙滩条带。公路：深灰长平面 + 中央双黄线 + 白色边线 + 滚动虚线车道标（对象池回收）。右侧棕榈（弯曲干+放射叶，2–3 种变体）、礁石、护栏柱；远景雾中群山 + 红白灯塔（静态远景）；海鸥（两片三角翼拍动）绕飞。所有滚动件在 `update(dt, speed)` 中按 speed 移动、越界回收。

- [ ] **Step 3: 验证**

刷新：console 无 error；`envInfo().palms > 0 && markings > 0`；间隔 0.5s 两次 evaluate 海面某顶点 y 值不同（波浪在动）；截图目检：左海右路、棕榈、远山灯塔、阴影方向一致。

- [ ] **Step 4: Commit** `feat: coastal environment with animated ocean`

---

### Task 3: 卡通鹈鹕 + 自行车

**Files:** Modify `index.html`（新增 PELICAN 段）

**Interfaces:**
- Produces: `buildPelican()` 返回 `{ group, update(dt, speed, steerDir, idle), head, wheels, pedals, crashPose(t) }`；group 位于 (x, y, 0)，朝向 -z。`__PELICAN__` 补 `wheelSpin()`、`headYaw()` getters。

- [ ] **Step 1: 写失败断言**

evaluate `__PELICAN__.wheelSpin?.()` → Expected: undefined。

- [ ] **Step 2: 实现模型**

自行车：两轮（torus 胎+辐条）、圆柱车架、车把、座垫、曲柄+脚踏。鹈鹕（卡通比例）：白色圆身、弯颈、大头、标志性长橙喙+下垂嘴囊（压扁球）、黑眼+高光、小翅膀扶把、尾羽、橙脚踩在脚踏上（腿用圆柱每帧在髋↔脚之间定位）。脚踏旋转角速度 ∝ speed；车轮同步转；身体随踩踏轻微起伏；转向时整车 roll 倾斜。`crashPose(t)`：整车翻倒旋转 + 白色羽毛片飞散（Task 5 调用）。idle 时 head 转向海侧（Task 8 传参）。

- [ ] **Step 3: 验证**

刷新：console 无 error；截图目检鹈鹕骑车形态（嘴囊/翅膀扶把/脚蹬可辨认）；evaluate 间隔 0.3s 两次 `wheelSpin()` 值不同（速度>0 时在蹬）。

- [ ] **Step 4: Commit** `feat: cartoon pelican on bicycle with pedaling animation`

---

### Task 4: 操控 + 物理 + 世界滚动

**Files:** Modify `index.html`（新增 INPUT/PHYSICS 段，接入 update）

**Interfaces:**
- Consumes: Task 1 input 对象、Task 2 env.update、Task 3 pelican.update
- Produces: `update(dt)` 完整物理：speed/x/y/vy、distance 积分、世界滚动分发；`__PELICAN__` 补 speed/x/y/distance 真实值。

- [ ] **Step 1: 写失败断言**

evaluate：按住 accel 1s 后 `__PELICAN__.speed > 15` → Expected: FAIL（当前 speed 恒为巡航值）。

- [ ] **Step 2: 实现物理**

按 CONFIG：accel/brake/回归巡航；转向 x += dir×8×dt 并夹取 [-5.2, 5.2]；跳跃仅当 y===0 时 vy=8.5，重力积分，落地 y=0、vy=0；distance += speed×dt；env/pelican 按 speed 更新；相机追尾 lerp + FOV 随速度。

- [ ] **Step 3: 验证（含 Review Focus 3/4）**

Playwright 按键序列 + evaluate 断言：
- 按住 ArrowUp 1s → speed > 15；松开 3s → speed 回落趋近 14。
- 按住 ArrowLeft 3s → x === -5.2（夹取，不越界）；ArrowRight 6s → x === 5.2。
- 按 Space → 0.2s 后 y > 0.5；空中再按 Space → vy 不重置（y 轨迹无第二次上升）；1s 后 y === 0。
- distance 随时间增长。console 无 error。

- [ ] **Step 4: Commit** `feat: riding physics, steering, jump, world scroll`

---

### Task 5: 车辆 + 碰撞 + 摔倒结算 + 重开

**Files:** Modify `index.html`（新增 TRAFFIC 段 + 结算面板 DOM）

**Interfaces:**
- Consumes: pelican.crashPose(t)、state 机
- Produces: `spawnCar(x, z, dir)`、车辆池 update、碰撞检测、`crash()`、`reset()`；`__PELICAN__` 补 carCount、spawnCar、reset；结算面板 DOM（里程/得分/小鱼/最佳 + "再来一次"按钮，R 键重开）。

- [ ] **Step 1: 写失败断言**

evaluate `__PELICAN__.spawnCar?.(0, -2, 1)` → Expected: undefined。

- [ ] **Step 2: 实现**

程序化车辆：轿车（车身+座舱+轮+灯，多色）、卡车（大货箱，跳不过）。同向车相对速度 = playerSpeed - carSpeed，对向 = playerSpeed + carSpeed；z > 15 回收。生成器按 CONFIG 间隔/难度，生成前检查同车道邻近已有车避免无解车墙。碰撞：AABB 重叠且 playerY < 车高 → crash()：state='crashed'、清空全部 input 标志、速度归零、crashPose 动画、羽毛飞散、面板显示成绩、最佳里程写 localStorage。reset()：清车/鱼、speed=巡航、x=1.8、y=0、distance/score/fish=0、state='playing'、input 清空。

- [ ] **Step 3: 验证（含 Review Focus 2）**

- evaluate `spawnCar(__PELICAN__.x, -2, 1)` → 0.5s 内 state==='crashed'，面板可见，input 全 false（evaluate 内部 input 快照或 setInput 后撞车再查）。
- 撞车时按住 ArrowUp → crash 后 speed===0 且不回升；按 R → state==='playing'、distance===0、speed===14。
- 跳跃过车：spawnCar(x, -6, 1) 同时起跳 → 越过不撞（时机用 evaluate 轮询 y>1.3 时车在 |dz|<2 内仍 playing）。
- 卡车不可跳：spawnCar 卡车于玩家位置 → 即使 y>1.3 也 crashed（卡车高 2.4）。
- console 无 error；截图目检车辆形态与摔倒画面。

- [ ] **Step 4: Commit** `feat: traffic, collision, crash panel, restart`

---

### Task 6: 小鱼收集 + HUD + 得分

**Files:** Modify `index.html`（新增 FISH 段 + HUD DOM）

**Interfaces:**
- Produces: `spawnFish(x, z)`、鱼串生成器、拾取判定；HUD（速度 km/h、里程 m、得分、🐟×n）；`__PELICAN__` 补 fish/score/fishCount/spawnFish。

- [ ] **Step 1: 写失败断言**

evaluate `__PELICAN__.spawnFish?.(0, -2)` → Expected: undefined。

- [ ] **Step 2: 实现**

小鱼：橙蓝小鱼（锥身+三角尾），y≈0.8 上下浮动+自转；每 2–4s 在随机车道生成 3–5 个一串（间距 2.5）；拾取半径 1.3 → fish+1、score=floor(distance)+fish×50、金色粒子+叮声（音效 Task 9，先留 hook `sfx.pickup()` 空实现）。HUD DOM 每帧更新文本。

- [ ] **Step 3: 验证**

- evaluate `spawnFish(__PELICAN__.x, -2)` → 0.5s 内 fish===1、score≥50；HUD 🐟 文本含 1。
- 鱼串生成：等 5s → fishCount > 0。
- 截图目检 HUD 与鱼形态。console 无 error。

- [ ] **Step 4: Commit** `feat: fish collectibles, scoring, HUD`

---

### Task 7: 入场运镜 + 准备覆盖层

**Files:** Modify `index.html`（新增 INTRO 段；初始 state 改 'intro'）

**Interfaces:**
- Produces: 7s CatmullRom 相机路径 + lookAt 插值；ready 覆盖层（标题"鹈鹕骑行" + "按任意键出发"）；`__PELICAN__` 补 cameraPos/skipIntro/start；任意键 intro→skip 到 ready，ready→playing。

- [ ] **Step 1: 写失败断言**

刷新后 evaluate `__PELICAN__.state` → Expected: 'playing'（FAIL，目标 'intro'）。

- [ ] **Step 2: 实现**

路径点：(-70,45,-120) → (-40,18,-60) → (-15,6,-15) → (0,4.3,8.8)，lookAt 从海岸 (0,0,-40) 渐变到鹈鹕 (0,1.5,0)，easeInOut；intro 期间世界以巡航速度滚动、鹈鹕原地踩踏。结束 → state='ready'，覆盖层淡入。intro 中任意键 → 相机直达终点、state='ready'；ready 中任意键/点击 → 覆盖层淡出、state='playing'、无缝接追尾相机。

- [ ] **Step 3: 验证**

- 刷新 → state==='intro'；0.5s 与 2s 两次 cameraPos() 不同（运镜中）；截图目检高空海景帧。
- 等 8s → state==='ready'，覆盖层文案可见；截图。
- 按任意键 → state==='playing'，相机≈追尾位；再刷新用 skipIntro() → 'ready'。
- console 无 error。

- [ ] **Step 4: Commit** `feat: cinematic intro camera and ready overlay`

---

### Task 8: 闲置自动巡航

**Files:** Modify `index.html`（新增 IDLE 段）

**Interfaces:**
- Consumes: lastInputTime（Task 4 输入处记录）、pelican.update 的 idle 参数、相机
- Produces: idle 子状态（5s 无输入）：速度缓动到巡航、自动避车转向、相机侧移看海、鹈鹕转头；`__PELICAN__` 补 idle getter、forceIdle()。

- [ ] **Step 1: 写失败断言**

evaluate `__PELICAN__.forceIdle?.()` → Expected: undefined。

- [ ] **Step 2: 实现**

playing 且 5s 无输入 → idle=true。自动避车：候选 x ∈ {-4.2,-1.8,1.8,4.2}，选前方 z∈[-35,5] 无车且离当前 x 最近者，x 以 4 u/s 缓动过去；速度缓动到 14。相机目标偏移 (-3.2, +0.8, +1.0) 并多看海侧；pelican head yaw 转向海侧。任意输入 → idle=false、lastInputTime=now、相机回追尾。idle 期间物理/碰撞照常（避车应保证不撞）。

- [ ] **Step 3: 验证（含 Review Focus 5）**

- forceIdle() → idle===true；截图目检相机侧移+鹈鹕转头看海。
- idle 中 evaluate setInput('accel', true) 再 false → idle===false。
- 压力测试：forceIdle() 后等 20s（期间自然生成车辆）→ state 仍 'playing'（自动避车没撞）。
- console 无 error。

- [ ] **Step 4: Commit** `feat: idle auto-cruise with scenery camera and auto-dodge`

---

### Task 9: 触屏 + 音效 + 打磨 + 终验

**Files:** Modify `index.html`（新增 TOUCH/AUDIO 段 + 打磨）

**Interfaces:**
- Produces: 触屏按钮（左下◀▶、右下跳跃/加速，pointer 事件写 input，touch-action:none，仅粗指针设备显示）；WebAudio：海浪噪声循环+风声随速、pickup 叮、jump 嗖、crash 闷响，首次手势后创建 AudioContext，静音按钮；sfx hook 接实。

- [ ] **Step 1: 写失败断言**

移动视口（390×844）刷新 → evaluate 触屏按钮元素存在且可见 → Expected: FAIL（尚未实现）。

- [ ] **Step 2: 实现**

按钮 pointerdown/up/cancel/leave 写 input（与键盘同一标志位）；ready 覆盖层支持点击开始。AudioContext 懒创建（首次 keydown/pointerdown），全部合成无素材；静音按钮切换 gain。打磨：难度曲线、生成节奏、相机手感、鹈鹕细节按截图迭代。

- [ ] **Step 3: 验证（含 Review Focus 6）**

- 移动视口：按钮可见；`browser_click` 加速按钮按住 → speed 上升；点跳跃 → y>0；页面无滚动（evaluate scrollY===0）。
- 桌面视口：按钮隐藏；首次按键后 evaluate AudioContext 存在且 state==='running'；静音按钮可切换。
- 完整流程终验：刷新 → intro → ready → 开始 → 加速/转向/跳 → 吃鱼 → 撞车 → 重开 → 闲置看风景 → 接管。每阶段截图目检 + console 无 error。
- file:// 直开验证：Playwright 打开 `file:///Users/sxmmer/intime/pelican-ride/index.html` → 正常进入 intro（CDN 模块跨域可用）。

- [ ] **Step 4: Commit** `feat: touch controls, synthesized audio, polish`

---

## Self-Review 记录

- Spec 覆盖：真实场景→T2；卡通鹈鹕→T3；加速/跳/转向→T4；躲车+撞车结算→T5；收集→T6；入场运镜→T7；闲置巡航→T8；移动端→T9；单文件/CDN 兜底→T1。无缺口。
- 类型一致性：`__PELICAN__` 各 getter/方法在 Interfaces 块中逐任务补齐，名称统一；`spawnCar(x,z,dir)`、`setInput(name,down)` 全文一致。
- Review Focus 6 条均已落到 owning task 的验证步骤。
- 比例：计划只钉常量/接口/断言，模型与视觉细节留给实现者按截图迭代，非代码转录。