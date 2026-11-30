# 圆润卡通建模 + 左上角联动头像 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 把鹈鹕/自行车/车辆/鱼改成圆润无硬边的卡通建模，头像移到左上角并与主世界完全联动（转向倾斜、跳跃位移、撞车摔倒飞出）。

**Architecture:** 单文件 index.html，three@0.160.0 CDN。沿用"主 pelican + 克隆头像 + 按名字逐帧同步"架构，扩展同步通道（roll/pitch/y/crash）。建模全部程序化高细分平滑曲面，碰撞盒与玩法数值不变。

**Tech Stack:** Three.js 0.160.0（SphereGeometry/CapsuleGeometry/TorusGeometry/缩放球体），原生 JS，Playwright MCP 确定性 step 测试。

**Spec:** docs/superpowers/specs/2026-11-27-round-cartoon-portrait-design.md

## Global Constraints

- 单文件 index.html；three@0.160.0 经 jsdelivr CDN + importmap；file:// 可玩。
- 不引入外部模型/贴图资源。
- 玩法数值不变：CONFIG 全部、碰撞盒 halfW/halfL/height（sedan 0.9/2.0/1.0，truck 1.1/3.2/2.4）、playerHalfW 0.5/playerHalfL 0.9。
- 角色/车辆材质 flatShading:false（平滑）；环境去 flatShading 硬面。
- 所有现有 __PELICAN__ 钩子保留；新增 pitch/portraitRoll/portraitPitch/portraitY/crashT。
- 测试用 ?v=N 防缓存；pauseLoop=true + step(1/60) 确定性物理；waitForFunction(__PELICAN__?.step)。
- 提交署名：Co-Authored-By: Claude Code <noreply@anthropic.com>

## Review Focus

1. **转向时头像不倾斜**：input.left/right 持续若干帧后，portraitRoll 应≈主 group.rotation.z（非 0）。→ Task 4 测试。
2. **撞车后头像仍直立**：crash 后 step 若干帧，portraitRoll 应大幅偏离 0（摔倒翻滚），crashT 递增。→ Task 5 测试。
3. **跳跃时头像无位移**：起跳后 portraitY>0，落地归 0。→ Task 4 测试。
4. **重开后头像姿态残留**：reset 后 portraitRoll/portraitPitch/portraitY 归 0、crashT 归 0。→ Task 5 测试。
5. **建模仍有硬边/像素感**：截图自检鹈鹕与车辆圆润；材质 flatShading 全 false。→ Task 1/2/3 截图 + 材质断言。

---

### Task 1: 圆润鹈鹕 + 自行车建模

**Files:**
- Modify: `index.html` buildPelican()（约 447-723 行）

**Interfaces:**
- Consumes: CONFIG.lean；现有 group/bike/bird/head/eyes/wheels/crank 命名节点。
- Produces: 圆润模型，命名节点不变（wheelF/wheelR/crank/head/eyeL/eyeR）；新增命名节点 `body`（鹈鹕身体，供 pitch 视觉可选）；返回对象新增 `pitch:()=>pitch`（Task 4 用，本任务先占位返回 0）。

- [ ] **Step 1: 写失败测试（材质平滑 + 无硬边几何）**

Playwright evaluate（?v=t1，pauseLoop）：
```js
// 断言：pelican 子树所有 MeshStandardMaterial.flatShading === false
// 断言：不存在 ConeGeometry/低细分 Box 用于鸟身（通过遍历 geometry.type 统计，ConeGeometry 数量 === 0）
const P = window.__PELICAN__;
let flat = 0, cones = 0;
P.scene.traverse(o => { if (o.isMesh) { if (o.material?.flatShading) flat++; if (o.geometry?.type === 'ConeGeometry') cones++; } });
return { flat, cones };
```
需先暴露 `__PELICAN__.scene = scene`（本任务加）。Expected: flat>0 或 cones>0（当前尾羽/呆毛用 Cone）→ FAIL。

- [ ] **Step 2: 运行确认失败**

- [ ] **Step 3: 重做圆润建模**

替换 buildPelican 内几何：
- 身体/肚皮/头骨：SphereGeometry 细分提到 48×32，比例更圆鼓。
- 颈：CapsuleGeometry(0.11, 0.24, 8, 16) 替代圆柱。
- 喙：上喙用缩放球体（SphereGeometry(0.09,24,16) scale(1.4,0.5,3.2)）+ 圆喙尖球；嘴囊大圆球 scale(0.9,1.0,2.1)。
- 尾羽/呆毛：压扁拉长球体（叶片状）替代 ConeGeometry。
- 翅膀/翅尖：圆润椭球；腿 CapsuleGeometry；脚用缩放球体替代 Box。
- 车架 tube 细分 16；座垫/脚踏/把手用缩放球/胶囊替代 Box；轮胎 TorusGeometry(0.34,0.06,16,40)。
- 所有 MeshStandardMaterial 不设 flatShading（默认 false）。
- 返回对象加 `pitch: () => 0`（占位）。
- 暴露 `window.__PELICAN__.scene = scene`。

- [ ] **Step 4: 运行确认通过**（flat===0 且 cones===0）

- [ ] **Step 5: 截图自检圆润**（browser_take_screenshot 主视角 + 头像），确认无硬边。

- [ ] **Step 6: Commit** `feat: rounded smooth pelican and bicycle model`

---

### Task 2: 圆润车辆 + 鱼 + 环境去硬面

**Files:**
- Modify: `index.html` makeCar()（787-842）、makeFish()（942-957）、buildEnvironment 材质（253/354/373）

**Interfaces:**
- Consumes: CAR_COLORS、carPool/getCar、spawnCar。
- Produces: 圆润车/鱼；userData.halfW/halfL/height 数值不变。

- [ ] **Step 1: 写失败测试**

```js
// 车辆子树无 BoxGeometry 硬边车身（车身用球/胶囊），flatShading 全 false
// 鱼无 ConeGeometry
const P = window.__PELICAN__;
P.autoSpawn = false; P.spawnCar(1.8, -30, 1, 'sedan'); P.spawnCar(-1.8, -40, -1, 'truck');
let boxes = 0, flat = 0, fishCone = 0;
P.scene.traverse(o => { if (o.isMesh) { if (o.material?.flatShading) flat++; } });
// 统计车池几何
return { flat, /* 车 body 几何类型 */ };
```
Expected: flat>0（海/山/岩 flatShading）→ FAIL。

- [ ] **Step 2: 运行确认失败**

- [ ] **Step 3: 实现**

- 轿车：车身用横放胶囊/缩放球体拼圆润轮廓（主体 SphereGeometry scale 成椭球 + 驾驶舱圆球），车灯小圆球；轮子圆柱细分 24 + 圆轮毂。halfW/halfL/height 保持 0.9/2.0/1.0。
- 卡车：驾驶室圆角（缩放球/胶囊），货箱用圆角椭球体；保持 1.1/3.2/2.4。
- 鱼：身体椭球替代 Cone，尾圆叶状球，眼细分提升。
- 环境：海/岩石/山材质 flatShading:false；棕榈树干细分提升。

- [ ] **Step 4: 运行确认通过**（flat===0）

- [ ] **Step 5: 截图自检车辆/鱼圆润**

- [ ] **Step 6: Commit** `feat: rounded cars, fish, smooth environment`

---

### Task 3: 头像移到左上角

**Files:**
- Modify: `index.html` CSS #portrait（40-51）、portraitRenderer.setSize（734）

**Interfaces:**
- Consumes: #portrait/#portrait-canvas DOM。
- Produces: 左上角 132px 头像卡片（移动端 96px）。

- [ ] **Step 1: 写失败测试**

```js
const r = document.getElementById('portrait').getBoundingClientRect();
return { left: r.left, top: r.top, width: r.width };
```
Expected: left>innerWidth/2（当前在右）→ FAIL。

- [ ] **Step 2: 运行确认失败**

- [ ] **Step 3: 实现**

CSS：`#portrait { left:16px; top:70px; right:auto; width:132px; height:132px; }`
移动端 `@media(max-width:480px){ #portrait{ width:96px;height:96px;top:64px; } }`
portraitRenderer.setSize(132,132,false)。

- [ ] **Step 4: 运行确认通过**（left<100 且 width===132）

- [ ] **Step 5: Commit** `feat: move portrait to top-left`

---

### Task 4: 头像联动 — 转向倾斜 / 跳跃位移 / 俯仰

**Files:**
- Modify: `index.html` buildPelican update()（663-693）、renderPortrait()（757-766）、__PELICAN__ 钩子

**Interfaces:**
- Consumes: pelican.group.rotation.z（roll）、pelican.group.position.y、input.accel/brake、vy。
- Produces: `pelican.pitch()` 真实值；`__PELICAN__.pitch/portraitRoll/portraitPitch/portraitY`；renderPortrait 同步 roll/pitch/y。

- [ ] **Step 1: 写失败测试**

```js
const P = window.__PELICAN__;
P.skipIntro(); P.start(); P.pauseLoop = true; P.autoSpawn = false;
P.setInput('left', true);
for (let i=0;i<30;i++) P.step(1/60);
const roll = P.portraitRoll, mainRoll = P.groupRoll;
P.setInput('left', false);
// 跳跃
P.setInput('jump', true); P.step(1/60); P.setInput('jump', false);
for (let i=0;i<10;i++) P.step(1/60);
const jumpY = P.portraitY;
return { roll, mainRoll, jumpY };
```
需暴露 `__PELICAN__.groupRoll`（=group.rotation.z）。Expected: roll===0（当前头像不倾斜）→ FAIL。

- [ ] **Step 2: 运行确认失败**

- [ ] **Step 3: 实现**

- buildPelican：新增 `let pitch=0`；update 内按 input 计算目标 pitch（accel≈-0.12、brake≈+0.10、空中按 vy*0.02 微调），平滑插值 `pitch += (target-pitch)*min(1,dt*6)`；`group.rotation.x = pitch`（注意与 crashPose 的 rotation.x 不冲突——crash 时由 crashPose 接管）。返回 `pitch:()=>pitch`。
  - 注意：update 签名需能读 input；改为 update(dt, spd, steerDir, idle, accel, brake, vy) 或在闭包外读全局 input/vy（buildPelican 在 input 定义之后，可直接读全局 input/vy）。选用直接读全局 input/vy，签名不变。
- renderPortrait：
  ```js
  portraitModel.rotation.z = pelican.group.rotation.z;
  portraitModel.rotation.x = pelican.pitch();
  portraitModel.position.y = pelican.group.position.y * 0.35;
  ```
- 钩子：`__PELICAN__.pitch=pelican.pitch; groupRoll getter; portraitRoll getter=portraitModel.rotation.z; portraitPitch getter; portraitY getter=portraitModel.position.y`。

- [ ] **Step 4: 运行确认通过**（roll≈mainRoll≠0；jumpY>0）

- [ ] **Step 5: 截图自检转向倾斜**

- [ ] **Step 6: Commit** `feat: portrait leans with steering and jumps with player`

---

### Task 5: 头像联动 — 撞车摔倒飞出 + 重开复位

**Files:**
- Modify: `index.html` buildPelican crashPose/resetPose（694-720）、renderPortrait、__PELICAN__ 钩子

**Interfaces:**
- Consumes: state==='crashed'、crashTime、pelican.crashPose。
- Produces: 头像克隆件独立 crash 翻滚 + 羽毛；`__PELICAN__.crashT`；reset 后头像姿态归零。

- [ ] **Step 1: 写失败测试**

```js
const P = window.__PELICAN__;
P.skipIntro(); P.start(); P.pauseLoop = true; P.autoSpawn = false;
P.spawnCar(P.x, -2, 1, 'sedan'); // 触发碰撞
for (let i=0;i<5;i++) P.step(1/60);
const crashed = P.state;
for (let i=0;i<40;i++) P.step(1/60);
const roll = P.portraitRoll, crashT = P.crashT;
P.reset();
const after = { roll: P.portraitRoll, pitch: P.portraitPitch, y: P.portraitY, crashT: P.crashT };
return { crashed, roll, crashT, after };
```
Expected: crashed==='crashed' 但 roll===0（头像不摔）→ FAIL。

- [ ] **Step 2: 运行确认失败**

- [ ] **Step 3: 实现**

- crashPose 改为可作用于传入 group（默认主 group）：`function crashPose(t, targetGroup=group, targetFeathers=feathers)`，翻滚/羽毛逻辑用参数。
- 头像克隆件建一份羽毛（按名字 `pFeathers` 收集），renderPortrait 内：
  ```js
  if (state === 'crashed') { pelican.crashPose(crashTime, portraitModel, pFeathers); }
  else { portraitModel.rotation.set(pelican.pitch(), 0, pelican.group.rotation.z); portraitModel.position.y = pelican.group.position.y*0.35; }
  ```
  注意 crash 时 portraitModel.rotation 由 crashPose 写，非 crash 时由 Task 4 通道写。
- resetPose 同样支持克隆件复位；reset() 调用时一并复位头像（renderPortrait 非 crash 分支自然归位，crashT 由 crashTime 重置）。
- 钩子：`__PELICAN__.crashT getter = crashTime`。

- [ ] **Step 4: 运行确认通过**（crashed 且 roll 大幅≠0、crashT>0；reset 后全 0）

- [ ] **Step 5: 截图自检撞车头像摔倒**

- [ ] **Step 6: Commit** `feat: portrait tumbles and flies out on crash, resets cleanly`

---

### Task 6: 全量回归 + 最终截图

**Files:**
- 无新增（验证）

- [ ] **Step 1: 回归测试**（加速到 30、左夹取 -5.2、跳跃峰值≈1.85 落地 0、吃鱼 +1、撞车/重开干净、闲置 60s 无碰撞）

- [ ] **Step 2: console 0 error 确认**

- [ ] **Step 3: 最终截图**（主视角圆润鹈鹕 + 左上角头像；转向倾斜；撞车摔倒）

- [ ] **Step 4: Commit（如有微调）** `chore: visual polish and regression verified`