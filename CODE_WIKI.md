# Liquid Glass JS — Code Wiki

> Apple Liquid Glass 风格的 WebGL 玻璃效果前端库，由 Armagan Amcalar 开发，MIT 许可证。

---

## 目录

1. [项目概述](#1-项目概述)
2. [项目架构总览](#2-项目架构总览)
3. [文件结构与职责](#3-文件结构与职责)
4. [核心类详解](#4-核心类详解)
   - 4.1 [Container 类](#41-container-类)
   - 4.2 [Button 类](#42-button-类)
5. [WebGL 渲染管线](#5-webgl-渲染管线)
   - 5.1 [独立玻璃渲染流程](#51-独立玻璃渲染流程)
   - 5.2 [嵌套玻璃渲染流程](#52-嵌套玻璃渲染流程)
   - 5.3 [片段着色器核心算法](#53-片段着色器核心算法)
6. [控制系统](#6-控制系统)
7. [CSS 架构](#7-css-架构)
8. [依赖关系](#8-依赖关系)
9. [数据流与状态管理](#9-数据流与状态管理)
10. [项目运行方式](#10-项目运行方式)
11. [浏览器兼容性](#11-浏览器兼容性)
12. [关键设计决策](#12-关键设计决策)

---

## 1. 项目概述

**Liquid Glass JS** 是一个零依赖（除 html2canvas 外）的纯 JavaScript 前端库，使用 WebGL 着色器在网页上实现 Apple Liquid Glass 风格的玻璃效果。它提供：

- 三种形状类型：圆角矩形（rounded）、正圆（circle）、胶囊/药丸形（pill）
- 实时折射、模糊和遮罩效果
- 嵌套玻璃系统：子元素采样父容器的渲染输出
- 实时参数调节面板
- 响应式设计与移动端适配

---

## 2. 项目架构总览

```
┌─────────────────────────────────────────────────────────────────┐
│                        index.html                               │
│  (Demo 页面：HTML 结构 + 外部资源引入)                           │
├─────────┬──────────┬──────────────┬──────────────┬──────────────┤
│styles.css│glass.css │  demo.css    │controls.css  │  html2canvas │
│(基础样式)│(玻璃样式) │(Demo 布局)   │(控制面板样式) │  (CDN 引入)  │
├─────────┴──────────┴──────────────┴──────────────┴──────────────┤
│                                                                 │
│  ┌─────────────────┐        ┌─────────────────┐                │
│  │  container.js   │◄───────│   button.js      │                │
│  │  (Container 类) │ 继承    │  (Button 类)     │                │
│  └────────┬────────┘        └────────┬────────┘                │
│           │                          │                          │
│           │  WebGL 渲染管线           │  嵌套玻璃渲染管线         │
│           │  (页面快照纹理)           │  (父容器纹理采样)         │
│           │                          │                          │
│  ┌────────┴──────────────────────────┴────────┐                │
│  │              controls.js                     │                │
│  │  (全局参数控制 + 控制面板玻璃容器)            │                │
│  └─────────────────────────────────────────────┘                │
│                           │                                    │
│  ┌────────────────────────┴────────────────────┐               │
│  │              demo.js                         │               │
│  │  (Demo 实例创建 + 窗口 resize 处理)           │               │
│  └──────────────────────────────────────────────┘               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**架构特点**：

- **无构建步骤**：纯 Vanilla JS，无需打包工具
- **类继承体系**：`Button` 继承 `Container`，复用 WebGL 初始化逻辑
- **静态实例管理**：`Container.instances` 维护所有玻璃实例的全局列表
- **全局快照共享**：所有独立玻璃元素共享同一个页面快照（`Container.pageSnapshot`）
- **事件驱动更新**：通过 `window.glassControls` 全局对象 + `updateAllGlassInstances()` 统一更新

---

## 3. 文件结构与职责

| 文件 | 类型 | 职责 |
|------|------|------|
| `container.js` | JS 核心库 | `Container` 类：玻璃容器基类，包含 WebGL 初始化、着色器编译、渲染循环、页面快照捕获 |
| `button.js` | JS 核心库 | `Button` 类：继承 Container，增加文本渲染、点击事件、嵌套玻璃着色器、动态纹理更新 |
| `controls.js` | JS 控制系统 | 全局参数对象 `window.glassControls`、滑块事件绑定、随机化功能、控制面板玻璃容器初始化、移动端切换 |
| `demo.js` | JS Demo | 创建 Demo 页面中的各种按钮和容器实例，处理窗口 resize 时的快照重新捕获 |
| `index.html` | HTML | Demo 页面入口，包含 SEO 元数据、控制面板 HTML、内容区域、脚本引入 |
| `styles.css` | CSS | 基础页面样式：布局、排版、图片、渐变横幅 |
| `glass.css` | CSS | 玻璃组件样式：`.glass-container`、`.glass-button`、`.glass-button-text` 等语义类 |
| `demo.css` | CSS | Demo 布局样式：固定定位的 Demo 面板、行布局 |
| `controls.css` | CSS | 控制面板样式：滑块、复选框、随机化按钮、移动端响应式适配 |

---

## 4. 核心类详解

### 4.1 Container 类

**文件**：[container.js](file:///workspace/container.js)

`Container` 是玻璃效果的基础类，负责创建 WebGL 画布、编译着色器、管理渲染循环和子元素。

#### 静态属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `Container.instances` | `Array<Container>` | 所有 Container 实例的全局列表，用于批量更新 |
| `Container.pageSnapshot` | `HTMLCanvasElement \| null` | 页面快照画布，由 html2canvas 生成，所有独立玻璃实例共享 |
| `Container.isCapturing` | `boolean` | 标记是否正在捕获页面快照，防止并发捕获 |
| `Container.waitingForSnapshot` | `Array<Container>` | 等待快照完成后初始化 WebGL 的实例队列 |

#### 实例属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `width` | `number` | `0` | 容器宽度（像素），从 DOM 获取 |
| `height` | `number` | `0` | 容器高度（像素），从 DOM 获取 |
| `borderRadius` | `number` | `48` | 圆角半径（像素） |
| `type` | `string` | `'rounded'` | 形状类型：`'rounded'`、`'circle'`、`'pill'` |
| `tintOpacity` | `number` | `0.2` | 色调叠加不透明度（0-1） |
| `canvas` | `HTMLCanvasElement` | — | WebGL 渲染画布 |
| `element` | `HTMLDivElement` | — | DOM 容器元素 |
| `gl` | `WebGLRenderingContext` | — | WebGL 上下文 |
| `gl_refs` | `Object` | `{}` | WebGL 资源引用（uniform 位置、缓冲区、纹理等） |
| `webglInitialized` | `boolean` | `false` | WebGL 是否已初始化 |
| `children` | `Array` | `[]` | 子元素列表 |
| `render` | `Function` | — | 渲染函数，由 `startRenderLoop()` 创建 |

#### 构造函数参数

```javascript
new Container({
  borderRadius: 48,    // 圆角半径
  type: 'rounded',     // 形状类型
  tintOpacity: 0.2     // 色调不透明度
})
```

#### 关键方法

| 方法 | 参数 | 返回值 | 说明 |
|------|------|--------|------|
| `addChild(child)` | `Container \| Button` | 子元素 | 添加子元素，设置嵌套玻璃关系，更新容器尺寸 |
| `removeChild(child)` | `Container \| Button` | `void` | 移除子元素，清理关系，更新容器尺寸 |
| `updateSizeFromDOM()` | — | `void` | 从 DOM 获取实际尺寸，更新 canvas/WebGL viewport/uniforms；根据 type 调整圆角和尺寸 |
| `init()` | — | `void` | 初始化流程：创建 DOM 元素 → 设置画布 → 获取尺寸 → 处理页面快照 |
| `createElement()` | — | `void` | 创建 div 容器和 canvas 元素，添加 CSS 类 |
| `setupCanvas()` | — | `void` | 获取 WebGL 上下文（`preserveDrawingBuffer: true`） |
| `getPosition()` | — | `{x, y}` | 获取画布中心点的视口坐标 |
| `capturePageSnapshot()` | — | `void` | 使用 html2canvas 捕获页面快照（忽略玻璃元素），完成后初始化所有等待的实例 |
| `initWebGL()` | — | `void` | 将页面快照转为 Image 对象，调用 `setupShader()` |
| `setupShader(image)` | `Image` | `void` | 编译顶点/片段着色器，创建 WebGL 程序，设置缓冲区、纹理、uniforms，启动渲染循环 |
| `startRenderLoop()` | — | `void` | 创建渲染函数，绑定 scroll 事件，执行首次渲染 |
| `createProgram(gl, vsSource, fsSource)` | `WebGLRenderingContext, string, string` | `WebGLProgram \| null` | 编译着色器并链接程序 |
| `compileShader(gl, type, source)` | `WebGLRenderingContext, number, string` | `WebGLShader \| null` | 编译单个着色器 |

#### `gl_refs` 对象结构

`gl_refs` 存储所有 WebGL 资源引用，便于渲染循环中快速访问：

```javascript
{
  gl,                    // WebGLRenderingContext
  texture,               // WebGLTexture - 页面快照纹理
  textureSizeLoc,        // u_textureSize uniform 位置
  scrollYLoc,            // u_scrollY uniform 位置
  positionLoc,           // a_position attribute 位置
  texcoordLoc,           // a_texcoord attribute 位置
  resolutionLoc,         // u_resolution uniform 位置
  pageHeightLoc,         // u_pageHeight uniform 位置
  viewportHeightLoc,     // u_viewportHeight uniform 位置
  blurRadiusLoc,         // u_blurRadius uniform 位置
  borderRadiusLoc,       // u_borderRadius uniform 位置
  containerPositionLoc,  // u_containerPosition uniform 位置
  warpLoc,               // u_warp uniform 位置
  edgeIntensityLoc,      // u_edgeIntensity uniform 位置
  rimIntensityLoc,       // u_rimIntensity uniform 位置
  baseIntensityLoc,      // u_baseIntensity uniform 位置
  edgeDistanceLoc,        // u_edgeDistance uniform 位置
  rimDistanceLoc,         // u_rimDistance uniform 位置
  baseDistanceLoc,        // u_baseDistance uniform 位置
  cornerBoostLoc,        // u_cornerBoost uniform 位置
  rippleEffectLoc,       // u_rippleEffect uniform 位置
  tintOpacityLoc,        // u_tintOpacity uniform 位置
  imageLoc,              // u_image uniform 位置
  positionBuffer,        // WebGLBuffer - 顶点位置
  texcoordBuffer         // WebGLBuffer - 纹理坐标
}
```

---

### 4.2 Button 类

**文件**：[button.js](file:///workspace/button.js)

`Button` 继承 `Container`，增加按钮文本、点击交互和嵌套玻璃渲染能力。

#### 继承关系

```
Container (基类)
   │
   └── Button (子类)
         - 增加文本渲染
         - 增加点击事件
         - 覆写 initWebGL() 支持嵌套玻璃
         - 使用独立的嵌套玻璃片段着色器
         - 使用 requestAnimationFrame 驱动的渲染循环
```

#### 构造函数参数

```javascript
new Button({
  text: 'Button',       // 按钮文本
  size: 48,             // 字体大小（像素），同时影响按钮尺寸
  type: 'rounded',      // 形状类型
  onClick: null,        // 点击回调，参数为按钮文本
  warp: false,          // 是否启用中心扭曲效果
  tintOpacity: 0.2      // 色调不透明度
})
```

#### 额外实例属性

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `text` | `string` | `'Button'` | 按钮文本内容 |
| `fontSize` | `number` | `48` | 字体大小 |
| `onClick` | `Function \| null` | `null` | 点击事件处理器 |
| `warp` | `boolean` | `false` | 是否启用中心扭曲 |
| `parent` | `Container \| null` | `null` | 父容器引用 |
| `isNestedGlass` | `boolean` | `false` | 是否作为嵌套玻璃元素 |
| `textElement` | `HTMLDivElement` | — | 文本 DOM 元素 |

#### 关键方法

| 方法 | 参数 | 返回值 | 说明 |
|------|------|--------|------|
| `setSizeFromText()` | — | `void` | 根据文本和类型计算按钮尺寸；circle 强制正方形，pill 计算胶囊比例，rounded 根据文本度量 |
| `setupAsNestedGlass()` | — | `void` | 标记为嵌套玻璃元素，若 WebGL 已初始化则重新初始化 |
| `measureText(text, fontSize)` | `string, number` | `TextMetrics` | **静态方法**：使用离屏 Canvas 测量文本宽度 |
| `createTextElement()` | — | `void` | 创建文本 DOM 元素（`.glass-button-text`），绝对定位居中 |
| `setupClickHandler()` | — | `void` | 绑定 click 事件到容器元素，调用 `onClick(text)` |
| `initWebGL()` | — | `void` | **覆写**：根据 `isNestedGlass` 选择独立渲染或嵌套渲染路径 |
| `initNestedGlass()` | — | `void` | 初始化嵌套玻璃：等待父容器就绪后调用 `setupDynamicNestedShader()` |
| `setupDynamicNestedShader()` | — | `void` | 编译嵌套玻璃专用着色器，创建动态纹理（从父容器 canvas 采样），启动嵌套渲染循环 |
| `startNestedRenderLoop()` | — | `void` | 使用 `requestAnimationFrame` 每帧从父容器 canvas 更新纹理并渲染 |

#### 尺寸计算逻辑

| 类型 | 宽度 | 高度 | 圆角 |
|------|------|------|------|
| `circle` | `fontSize × 2.5` | `fontSize × 2.5` | `width / 2`（50%） |
| `pill` | `文本宽度 + fontSize × 2` | `fontSize + fontSize × 1.2` | `height / 2`（半高） |
| `rounded` | `文本宽度 + fontSize × 2` | `fontSize + fontSize × 1.5` | `fontSize` |

---

## 5. WebGL 渲染管线

### 5.1 独立玻璃渲染流程

独立玻璃元素（不属于任何容器的 Button 或独立 Container）的渲染流程：

```
1. html2canvas 捕获页面快照（忽略所有 .glass-container / .glass-button 元素）
         │
2. 快照转为 Image → 创建 WebGL 纹理
         │
3. 编译顶点着色器 + 片段着色器 → 链接程序
         │
4. 设置顶点缓冲区（全屏四边形：2个三角形）
         │
5. 设置 uniforms（分辨率、纹理尺寸、滚动位置、玻璃参数等）
         │
6. 渲染循环：
   ├─ 更新 scrollY uniform
   ├─ 更新 containerPosition uniform
   └─ gl.drawArrays(TRIANGLES, 0, 6)
```

### 5.2 嵌套玻璃渲染流程

嵌套在父容器中的 Button 的渲染流程：

```
1. 等待父容器 WebGL 初始化完成
         │
2. 编译嵌套玻璃专用片段着色器
         │
3. 创建空纹理（尺寸匹配父容器 canvas）
         │
4. 设置 uniforms（增加 buttonPosition、containerPosition、containerSize）
         │
5. requestAnimationFrame 渲染循环：
   ├─ gl.texSubImage2D() 从父容器 canvas 读取当前帧
   ├─ 更新按钮和容器位置 uniforms
   └─ gl.drawArrays(TRIANGLES, 0, 6)
```

**关键区别**：嵌套玻璃使用 `requestAnimationFrame` 持续渲染（而非 scroll 事件驱动），因为需要每帧从父容器 canvas 采样最新渲染结果。

### 5.3 片段着色器核心算法

#### 形状距离函数

着色器中定义了三种 SDF（Signed Distance Field）函数用于形状计算和遮罩：

| 函数 | 签名 | 说明 |
|------|------|------|
| `roundedRectDistance(coord, size, radius)` | 返回 `float` | 圆角矩形 SDF：负值在内部，正值在外部 |
| `circleDistance(coord, size, radius)` | 返回 `float` | 正圆 SDF：从中心到边缘的距离减去半径 |
| `pillDistance(coord, size, radius)` | 返回 `float` | 胶囊形 SDF：基于线段投影的胶囊几何体 |

#### 形状检测函数

| 函数 | 签名 | 说明 |
|------|------|------|
| `isPill(size, radius)` | 返回 `bool` | 判断条件：圆角≈高度50% 且 宽度>高度+4px |
| `isCircle(size, radius)` | 返回 `bool` | 判断条件：圆角≈最小维度50% 且 宽高差<4px |

#### 折射效果计算

着色器中的折射效果由三层叠加组成：

```
总折射 = 基础折射 + 角落折射 + 纹理折射
```

1. **基础折射（baseRefraction）**：
   - `baseIntensity = 1 - exp(-normalizedDistance × baseDistance)` — 中心到边缘的渐变
   - `edgeIntensity = exp(-normalizedDistance × edgeDistance)` — 边缘增强
   - `rimIntensity = exp(-normalizedDistance × rimDistance)` — 边缘光效果
   - `totalIntensity = baseComponent + edgeIntensity × edgeIntensity + rimIntensity × rimIntensity`
   - `baseRefraction = shapeNormal × totalIntensity`

2. **角落折射（cornerRefraction）**：
   - `cornerBoost = exp(-cornerNormalized × 0.3) × cornerBoost` — 角落增强
   - `cornerRefraction = shapeNormal × cornerBoost`

3. **纹理折射（textureRefraction）**：
   - `rippleEffect = sin(distFromEdge × 25) × rippleEffect × rimIntensity` — 表面波纹
   - `textureRefraction = perpendicular × rippleEffect`

#### 高斯模糊

- **独立容器**：13×13 采样核（循环 -6 到 +6），圆形裁剪（距离>6 跳过）
- **嵌套按钮**：9×9 采样核（循环 -4 到 +4），圆形裁剪（距离>4 跳过），sigma 为 blurRadius/3

#### 色调叠加

1. **基础渐变**：从顶部白色 `(1,1,1)` 到底部灰色 `(0.7,0.7,0.7)` 的垂直渐变
2. **采样渐变**：从背景纹理中采样顶部、中部、底部颜色，构建三段式渐变
3. **按钮高光/阴影**：顶部 `×1.08`，底部 `×0.92` 的亮度调整

#### 形状遮罩

```glsl
float mask = 1.0 - smoothstep(-1.0, 1.0, maskDistance);
gl_FragColor = vec4(color.rgb, mask);
```

使用 `smoothstep` 在形状边缘产生 2 像素的抗锯齿过渡。

#### Uniform 列表

| Uniform | 类型 | 说明 |
|---------|------|------|
| `u_image` | `sampler2D` | 背景纹理（页面快照或父容器纹理） |
| `u_resolution` | `vec2` | 当前元素尺寸（像素） |
| `u_textureSize` | `vec2` | 纹理尺寸（像素） |
| `u_scrollY` | `float` | 页面垂直滚动偏移 |
| `u_pageHeight` | `float` | 页面总高度 |
| `u_viewportHeight` | `float` | 视口高度 |
| `u_blurRadius` | `float` | 模糊半径 |
| `u_borderRadius` | `float` | 圆角半径 |
| `u_containerPosition` | `vec2` | 容器中心视口坐标 |
| `u_warp` | `float` | 是否启用中心扭曲（0.0 或 1.0） |
| `u_edgeIntensity` | `float` | 边缘折射强度 |
| `u_rimIntensity` | `float` | 边缘光强度 |
| `u_baseIntensity` | `float` | 中心扭曲强度 |
| `u_edgeDistance` | `float` | 边缘效果衰减距离 |
| `u_rimDistance` | `float` | 边缘光衰减距离 |
| `u_baseDistance` | `float` | 基础效果衰减距离 |
| `u_cornerBoost` | `float` | 角落增强强度 |
| `u_rippleEffect` | `float` | 波纹效果强度 |
| `u_tintOpacity` | `float` | 色调叠加不透明度 |

**嵌套玻璃额外 Uniform**：

| Uniform | 类型 | 说明 |
|---------|------|------|
| `u_buttonPosition` | `vec2` | 按钮中心视口坐标 |
| `u_containerSize` | `vec2` | 父容器尺寸 |

---

## 6. 控制系统

**文件**：[controls.js](file:///workspace/controls.js)

### 全局参数对象

```javascript
window.glassControls = {
  edgeIntensity: 0.01,    // 边缘折射强度 (0-0.1)
  rimIntensity: 0.05,     // 边缘光强度 (0-0.2)
  baseIntensity: 0.01,    // 中心扭曲强度 (0-0.05)
  edgeDistance: 0.15,      // 边缘衰减距离 (0.05-0.5)
  rimDistance: 0.8,        // 边缘光衰减距离 (0.1-2.0)
  baseDistance: 0.1,       // 基础衰减距离 (0.05-0.3)
  cornerBoost: 0.02,      // 角落增强 (0-0.1)
  rippleEffect: 0.1,      // 波纹效果 (0-0.5)
  blurRadius: 5.0,        // 模糊半径 (1-15)
  tintOpacity: 0.2,       // 色调不透明度 (0-1.0)
  warp: false,            // 中心扭曲开关
  hideButtons: false       // 隐藏所有按钮开关
}
```

### 核心函数

| 函数 | 说明 |
|------|------|
| `updateAllGlassInstances()` | 遍历 `Container.instances`，更新所有实例的 WebGL uniforms 并触发重新渲染 |
| `setupControlSliders()` | 为所有滑块和复选框绑定 input/change 事件，更新 `glassControls` 并调用 `updateAllGlassInstances()` |
| `randomizeGlassEffects()` | 在创意范围内随机生成所有玻璃参数，更新滑块 UI 和所有实例 |
| `toggleButtonsVisibility()` | 切换 Demo 布局的显示/隐藏 |
| `initializeControlsContainer()` | 为控制面板创建玻璃 Container（tintOpacity: 0.7），将控制内容嵌入玻璃容器 |
| `setupMobileToggle()` | 移动端控制面板切换：点击按钮显示/隐藏，点击外部区域关闭 |
| `initializeControls()` | 初始化入口：依次调用上述三个初始化函数 |

### 参数更新流程

```
用户操作滑块
    │
    ▼
更新 window.glassControls[prop]
    │
    ▼
调用 updateAllGlassInstances()
    │
    ▼
遍历 Container.instances
    │
    ├─ 更新 WebGL uniform 值
    │   (blurRadius, edgeIntensity, rimIntensity, ...)
    │
    └─ 调用 instance.render() 触发重绘
```

---

## 7. CSS 架构

### 样式文件分层

| 文件 | 作用域 | 关键选择器 |
|------|--------|-----------|
| `styles.css` | 全局基础 | `html, body`, `.content`, `.hero-image`, `.content-image`, `.gradient-banner` |
| `glass.css` | 玻璃组件 | `.glass-container`, `.glass-container-circle`, `.glass-container-pill`, `.glass-button`, `.glass-button-circle`, `.glass-button-text` |
| `demo.css` | Demo 布局 | `.demo-layout`, `.demo-row` |
| `controls.css` | 控制面板 | `.glass-controls`, `.control-group`, `.mobile-controls-toggle`, `.randomize-button` |

### 玻璃组件 CSS 类

| CSS 类 | 应用对象 | 说明 |
|--------|---------|------|
| `.glass-container` | 所有 Container | `position: relative; display: flex; align-items: center; justify-content: center; gap: 20px; padding: 10px` |
| `.glass-container-circle` | 圆形 Container | `aspect-ratio: 1/1; flex-shrink: 0; flex-grow: 0` |
| `.glass-container-pill` | 胶囊形 Container | `flex-shrink: 0; flex-grow: 0` |
| `.glass-button` | 所有 Button | `position: relative; box-shadow: 0 25px 50px rgba(0,0,0,0.25); cursor: pointer` |
| `.glass-button-circle` | 圆形 Button | `aspect-ratio: 1/1; flex-shrink: 0; flex-grow: 0` |
| `.glass-button-text` | 按钮文本 | `position: absolute; top: 50%; left: 50%; transform: translate(-50%,-50%); z-index: 1; pointer-events: none; color: white` |

### 响应式断点

- `@media (max-width: 768px)`：移动端适配
  - 显示控制面板切换按钮（`.mobile-controls-toggle`）
  - 控制面板默认隐藏，通过 `.mobile-visible` 类切换
  - 控制面板全屏宽度

---

## 8. 依赖关系

### 运行时依赖

| 依赖 | 版本 | 引入方式 | 用途 |
|------|------|---------|------|
| html2canvas | 1.4.1 | CDN (`cdn.jsdelivr.net`) | 捕获页面快照作为玻璃效果的背景纹理 |

### 浏览器 API 依赖

| API | 用途 |
|-----|------|
| WebGL (1.0) | 着色器编译、纹理管理、渲染循环 |
| Canvas 2D | 文本测量（`Button.measureText`） |
| `getBoundingClientRect()` | 获取元素视口坐标 |
| `requestAnimationFrame` | 嵌套玻璃的持续渲染循环 |
| `html2canvas` | 页面快照捕获 |

### 无依赖项

- 无 Node.js / npm 依赖
- 无构建工具（Webpack、Vite 等）
- 无 TypeScript
- 无框架绑定（React、Vue 等）

---

## 9. 数据流与状态管理

### 页面快照生命周期

```
应用启动
    │
    ▼
第一个 Container 创建
    │
    ▼
Container.isCapturing = true
Container.waitingForSnapshot = [this]
    │
    ▼
html2canvas(document.body, { ignoreElements: ... })
    │
    ▼
Container.pageSnapshot = snapshot canvas
Container.isCapturing = false
    │
    ▼
遍历 waitingForSnapshot → 逐个调用 initWebGL()
    │
    ▼
后续 Container 创建 → 直接使用已有 pageSnapshot
```

### 窗口 Resize 处理

```
window.resize 事件 (300ms 防抖)
    │
    ▼
重置 Container.pageSnapshot = null
Container.isCapturing = true
Container.waitingForSnapshot = Container.instances.slice()
    │
    ▼
html2canvas 重新捕获
    │
    ▼
遍历所有实例：
  ├─ 嵌套按钮：更新纹理尺寸匹配新父容器尺寸
  └─ 独立元素：更新纹理为新的页面快照
```

### 嵌套玻璃纹理流

```
父容器 Canvas (WebGL 渲染输出)
         │
         │  gl.texSubImage2D() (每帧)
         ▼
子按钮 WebGL 纹理
         │
         │  片段着色器采样
         ▼
子按钮 Canvas (最终渲染)
```

---

## 10. 项目运行方式

### 本地开发

由于 WebGL 的跨域安全限制，需要通过本地 HTTP 服务器运行：

```bash
# 克隆仓库
git clone https://github.com/dashersw/liquid-glass-js.git
cd liquid-glass-js

# 方式一：使用 npx serve
npx serve .

# 方式二：使用 Python
python3 -m http.server 8000

# 方式三：使用 Node.js
node -e "require('http').createServer((req,res)=>{const f=require('fs');const p='.'+req.url;if(p==='./')p='./index.html';f.readFile(p,(e,d)=>{res.writeHead(200);res.end(d)})}).listen(8000)"
```

### 使用方式

在 HTML 中引入库文件：

```html
<!-- 依赖 -->
<script src="https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js"></script>

<!-- 核心库（顺序重要：container.js 必须在 button.js 之前） -->
<script src="container.js"></script>
<script src="button.js"></script>
```

### 脚本加载顺序

```
1. html2canvas (CDN)        — 页面快照依赖
2. container.js             — Container 基类（必须先于 button.js）
3. button.js                — Button 子类（依赖 Container）
4. controls.js (可选)       — 控制面板系统
5. demo.js (可选)           — Demo 实例创建
```

### 构建与部署

- **无构建步骤**：所有文件可直接在浏览器中运行
- **部署**：将所有文件上传到静态文件服务器即可
- **GitHub Pages**：项目已配置为可直接部署到 GitHub Pages

---

## 11. 浏览器兼容性

| 浏览器 | 最低版本 | 状态 |
|--------|---------|------|
| Chrome | 80+ | 完全支持 |
| Firefox | 75+ | 完全支持 |
| Safari | 14+ | 完全支持 |
| Edge | 80+ | 完全支持 |

**必需 API**：

- WebGL 1.0（`canvas.getContext('webgl')`）
- ES6+ JavaScript（class、static、arrow functions、template literals）
- HTML5 Canvas API
- `requestAnimationFrame`
- `getBoundingClientRect`

---

## 12. 关键设计决策

### 1. 页面快照策略

使用 html2canvas 捕获整个页面快照作为玻璃效果的背景纹理，而非使用 CSS `backdrop-filter`。这允许：
- 在 WebGL 着色器中实现更复杂的折射和模糊效果
- 对采样内容进行形状感知的法线计算
- 实现嵌套玻璃的纹理传递

**代价**：html2canvas 捕获是异步操作，且在页面内容变化时需要重新捕获。

### 2. 静态实例管理

`Container.instances` 静态数组维护所有实例，使得 `updateAllGlassInstances()` 可以批量更新所有玻璃效果的参数。这是简单但有效的观察者模式实现。

### 3. 类继承而非组合

`Button extends Container` 的选择使得 Button 可以复用 Container 的所有 WebGL 初始化逻辑，但通过覆写 `initWebGL()` 和使用不同的片段着色器来实现嵌套玻璃的特殊渲染路径。

### 4. 两种渲染循环策略

- **独立容器**：scroll 事件驱动渲染（按需更新）
- **嵌套按钮**：`requestAnimationFrame` 持续渲染（需要每帧从父容器采样）

### 5. 形状检测在着色器中完成

形状类型（rounded/circle/pill）的判断在片段着色器中通过 `isPill()` 和 `isCircle()` 函数完成，基于尺寸和圆角比例的启发式规则。这避免了为每种形状编译不同的着色器程序。

### 6. preserveDrawingBuffer: true

WebGL 上下文创建时启用 `preserveDrawingBuffer`，使得嵌套玻璃可以通过 `gl.texSubImage2D()` 从父容器 canvas 读取渲染结果。

### 7. 全局参数 vs 实例参数

- `window.glassControls`：全局玻璃效果参数，通过滑块统一控制
- `tintOpacity`：实例级参数，每个 Container/Button 可独立设置
- 渲染时，全局参数从 `window.glassControls` 读取，`tintOpacity` 从实例属性读取

---

## 附录：完整 Uniform 参数参考

| 参数 | 范围 | 默认值 | 着色器中的用途 |
|------|------|--------|---------------|
| Edge Intensity | 0-0.1 | 0.01 | 控制边缘折射的强度 |
| Rim Intensity | 0-0.2 | 0.05 | 控制边缘光（rim light）的强度 |
| Base Intensity | 0-0.05 | 0.01 | 控制中心扭曲的强度（需 warp 启用） |
| Edge Distance | 0.05-0.5 | 0.15 | 边缘效果的指数衰减距离 |
| Rim Distance | 0.1-2.0 | 0.8 | 边缘光的指数衰减距离 |
| Base Distance | 0.05-0.3 | 0.1 | 基础效果的指数衰减距离 |
| Corner Boost | 0-0.1 | 0.02 | 角落区域的额外折射增强 |
| Ripple Effect | 0-0.5 | 0.1 | 表面波纹纹理的振幅 |
| Blur Radius | 1-15 | 5.0 | 高斯模糊的半径 |
| Tint Opacity | 0-1.0 | 0.2 | 渐变色调叠加的不透明度 |
| Warp | 0/1 | 0 | 是否启用中心扭曲效果 |
