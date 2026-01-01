# camerasetting - 相机设置命令

`camerasetting` 是 ADV 脚本中的相机控制命令，用于**设置 3D 场景中相机的位置、旋转、焦距和景深效果**。该命令直接影响观众的视角和画面的视觉效果。

## 语法结构

```
[camerasetting setting=\{JSON配置\} clip=\{时间轴配置\}]
```

## 参数详解

### setting - 相机设置

JSON 格式的相机配置，包含焦距、裁剪平面、空间变换和景深设置。

#### 完整结构
```json
{
  "focalLength": 30.0,                     // 焦距（毫米）
  "nearClipPlane": 0.1,                    // 近裁剪平面（米）
  "farClipPlane": 1000.0,                  // 远裁剪平面（米）
  "useOcclusionCulling": true,             // 是否启用遮挡剔除（可选）
  "transform": {                           // 相机空间变换
    "position": {"x": 0.0, "y": 1.3, "z": 1.6},   // 位置（米）
    "rotation": {"x": 2.0, "y": 180.0, "z": 0.0}, // 旋转（度）
    "scale": {"x": 1.0, "y": 1.0, "z": 1.0}       // 缩放（通常保持1.0）
  },
  "dofSetting": {                          // 景深设置
    "active": false,                       // 是否启用景深
    "focalPoint": 4.0,                     // 焦点距离（米）
    "fNumber": 4.0,                        // 光圈值
    "maxBlurSpread": 3.0                   // 最大模糊范围
  }
}
```

### focalLength - 焦距

**作用**：控制相机的视野范围和画面效果
- **单位**：毫米（mm）
- **常用值**：
  - `30.0` - 广角镜头，视野宽阔，适合全景或多人场景
  - `55.0` - 标准镜头，视野中等，适合特写或单人场景
  - 数值越小，视野越宽；数值越大，视野越窄

**视觉效果**：
- 广角（30mm）：画面包含更多内容，透视感强
- 标准（55mm）：接近人眼视角，适合对话特写
- 长焦（>80mm）：画面聚焦于特定区域，背景虚化更明显

### nearClipPlane & farClipPlane - 裁剪平面

**作用**：定义相机可见范围的前后边界
- **nearClipPlane**：近裁剪平面，通常为 `0.1` 米
- **farClipPlane**：远裁剪平面，通常为 `1000.0` 米
- 超出此范围的物体不会被渲染

> 💡 通常无需修改这两个值，保持默认即可。

### useOcclusionCulling - 遮挡剔除

**作用**：性能优化选项，决定是否剔除被遮挡的物体
- `true` - 启用遮挡剔除（推荐）
- `false` 或省略 - 禁用遮挡剔除

> 💡 该参数为可选项，大部分脚本中都未使用。

### transform - 空间变换

相机在 3D 空间中的位置和朝向。

#### position - 位置
- **单位**：米（m）
- **坐标系**：
  - `x`：左右位置（负值向左，正值向右）
  - `y`：上下位置（数值越大越高）
  - `z`：前后位置（数值越大离角色越远）

**常见位置模式**：
- 正面拍摄：`{"x": 0.0, "y": 1.3, "z": 1.6}`
- 侧面拍摄：`{"x": -0.88, "y": 1.3, "z": 3.55}`

#### rotation - 旋转
- **单位**：度（°）
- **坐标轴**：
  - `x`：俯仰角（向上/向下倾斜）
  - `y`：偏航角（水平旋转），重要！
  - `z`：翻滚角（画面倾斜，通常为 0）

**常用旋转角度**：
- `y: 180.0` - 相机正对角色
- `y: 145.8` - 相机从侧面观察角色
- `y: -42.0` - 相机从另一侧观察角色

> 💡 `y` 值决定了相机的水平朝向，是最常调整的参数。

#### scale - 缩放
- 通常保持 `{"x": 1.0, "y": 1.0, "z": 1.0}`
- 一般不需要修改

### dofSetting - 景深设置

景深（Depth of Field）效果可以让画面产生焦点模糊，增强视觉表现力。

#### active - 启用状态
- `true` - 启用景深效果（通常用于特写镜头）
- `false` - 禁用景深效果（通常用于全景镜头）

#### focalPoint - 焦点距离
- **作用**：相机聚焦的距离
- **单位**：米（m）
- **常用值**：`2.0` - 适合人物特写

#### fNumber - 光圈值
- **作用**：控制景深强度
- **数值越小**：景深越浅，背景虚化越强
- **数值越大**：景深越深，画面整体清晰
- **常用值**：`3.0` - 适中的景深效果

#### maxBlurSpread - 最大模糊范围
- **作用**：控制模糊区域的扩散程度
- **常用值**：`3.0`
- 通常保持默认值

### clip - 时间轴配置

控制相机切换的时机和过渡效果。**所有带时间轴的命令都使用统一的 Clip 格式。**

> 📖 **详细文档**：[Clip 时间轴格式](Clip时间轴格式) - 包含完整的属性说明、使用模式和实现示例

#### 关键参数
- `_startTime`: 开始时间（秒）
- `_duration`: 持续时间（秒）
- `_easeInDuration`: 淡入时间（秒）
- `_easeOutDuration`: 淡出时间（秒）

> 📊 **实际数据**: 根据对82个实际脚本中camerasetting命令的统计，**相机的`_duration`都是0.0**。且第一个camerasetting命令使用`_startTime:0.0`，即场景开始时立即建立初始视角。

💡 除了上述 4 个常用参数外，clip 还支持混合持续时间 (`_blendInDuration`/`_blendOutDuration`)、缓动类型 (`_mixInEaseType`/`_mixOutEaseType`)、时间缩放 (`_timeScale`) 等高级参数。详见 [Clip 时间轴格式](Clip时间轴格式)。

## 💡 使用示例

### 示例 1: 广角全景镜头

```
[camerasetting 
  setting=\{
    "focalLength":30.0,
    "nearClipPlane":0.1,
    "farClipPlane":1000.0,
    "transform":\{
      "position":\{"x":-0.01,"y":1.3,"z":1.6\},
      "rotation":\{"x":2.0,"y":180.0,"z":0.0\},
      "scale":\{"x":1.0,"y":1.0,"z":1.0\}
    \},
    "dofSetting":\{
      "active":false,
      "focalPoint":4.0,
      "fNumber":4.0,
      "maxBlurSpread":3.0
    \}
  \} 
  clip=\{"_startTime":0.0,"_duration":0.0,...\}
]
```

**效果**：30mm 广角镜头，从正面拍摄角色，无景深效果，画面清晰开阔。

**用途**：场景开场、多人对话、展示完整环境

### 示例 2: 特写镜头 + 景深

```
[camerasetting 
  setting=\{
    "focalLength":55.0,
    "nearClipPlane":0.1,
    "farClipPlane":1000.0,
    "transform":\{
      "position":\{"x":-0.01,"y":1.37,"z":1.7\},
      "rotation":\{"x":2.0,"y":180.0,"z":0.0\},
      "scale":\{"x":1.0,"y":1.0,"z":1.0\}
    \},
    "dofSetting":\{
      "active":true,
      "focalPoint":2.0,
      "fNumber":3.0,
      "maxBlurSpread":3.0
    \}
  \} 
  clip=\{"_startTime":8.966,...\}
]
```

**效果**：55mm 标准镜头，相机略微上抬 + 靠近，启用景深效果，背景虚化。

**用途**：人物特写、重要对话、情感表达

### 示例 3: 侧面观察

```
[camerasetting 
  setting=\{
    "focalLength":30.0,
    "nearClipPlane":0.1,
    "farClipPlane":1000.0,
    "transform":\{
      "position":\{"x":-0.88,"y":1.3,"z":3.55\},
      "rotation":\{"x":2.0,"y":145.8,"z":0.0\},
      "scale":\{"x":1.0,"y":1.0,"z":1.0\}
    \},
    "dofSetting":\{
      "active":false,
      "focalPoint":4.0,
      "fNumber":4.0,
      "maxBlurSpread":3.0
    \}
  \} 
  clip=\{"_startTime":17.459,...\}
]
```

**效果**：相机从侧面观察角色，视角更加动态。

**用途**：场景转换、多角度拍摄、视觉变化

### 示例 4: 遮挡剔除优化

```
[camerasetting 
  setting=\{
    "focalLength":30.0,
    "nearClipPlane":0.1,
    "farClipPlane":1000.0,
    "useOcclusionCulling":true,
    "transform":\{
      "position":\{"x":2.7,"y":1.3,"z":-3.62\},
      "rotation":\{"x":2.0,"y":-41.6,"z":0.0\},
      "scale":\{"x":1.0,"y":1.0,"z":1.0\}
    \},
    "dofSetting":\{
      "active":false,
      "focalPoint":4.0,
      "fNumber":4.0,
      "maxBlurSpread":3.0
    \}
  \} 
  clip=\{"_startTime":0.0,...\}
]
```

**效果**：启用遮挡剔除，提升渲染性能。

**用途**：复杂场景优化

## 📊 setting 详解

### 常见镜头模式

**正面全景镜头**：
```json
{
  "focalLength": 30.0,
  "transform": {
    "position": {"x": 0.0, "y": 1.3, "z": 1.6},
    "rotation": {"x": 2.0, "y": 180.0, "z": 0.0}
  },
  "dofSetting": {"active": false}
}
```
**适用场景**：场景开场、环境展示、多人对话

**正面特写镜头**：
```json
{
  "focalLength": 55.0,
  "transform": {
    "position": {"x": 0.0, "y": 1.37, "z": 1.7},
    "rotation": {"x": 2.0, "y": 180.0, "z": 0.0}
  },
  "dofSetting": {"active": true, "focalPoint": 2.0, "fNumber": 3.0}
}
```
**适用场景**：重要对话、表情特写、情感表达

**侧面观察镜头**：
```json
{
  "focalLength": 30.0,
  "transform": {
    "position": {"x": -0.88, "y": 1.3, "z": 3.55},
    "rotation": {"x": 2.0, "y": 145.8, "z": 0.0}
  },
  "dofSetting": {"active": false}
}
```
**适用场景**：场景转换、角度变化、动态视角

### 镜头模式对比表

| 模式 | 焦距 | 景深 | Y旋转 | Z位置 | 适用场景 |
|------|------|------|-------|-------|---------|
| 正面全景 | 30.0 | 禁用 | 180.0 | 1.6 | 场景开场、环境展示 |
| 正面特写 | 55.0 | 启用 | 180.0 | 1.7 | 重要对话、表情特写 |
| 侧面全景 | 30.0 | 禁用 | 145.8 | 3.55 | 场景转换、角度变化 |
| 侧面特写 | 55.0 | 启用 | 146.1 | 3.65 | 侧面表情、动态视角 |

### 镜头参数组合规则

1. **焦距与景深配合**：
   - 30mm 广角 + 禁用景深 = 全景清晰
   - 55mm 标准 + 启用景深 = 特写虚化

2. **位置与旋转配合**：
   - Y旋转决定水平朝向（最重要）
   - X/Z位置配合Y旋转形成完整视角
   - Y位置通常固定在1.3-1.4米（眼睛高度）

3. **景深参数配合**：
   - `focalPoint: 2.0` + `fNumber: 3.0` 是通用配置
   - 数值越小，虚化越强

## 实战技巧

### 1. 修改现有镜头

在 `gakumas-data/data/` 中找到任意 ADV 文件：

```txt
原始（广角镜头）:
[camerasetting setting=\{"focalLength":30.0,"transform":\{"position":\{"x":0.0,"y":1.3,"z":1.6\}

修改为特写镜头:
[camerasetting setting=\{"focalLength":55.0,"transform":\{"position":\{"x":0.0,"y":1.37,"z":1.7\}
```

### 2. 添加景深效果

```txt
原始（无景深）:
"dofSetting":\{"active":false,"focalPoint":4.0,"fNumber":4.0

修改为启用景深:
"dofSetting":\{"active":true,"focalPoint":2.0,"fNumber":3.0
```

### 3. 调整相机角度

```json
// 正面拍摄
"rotation": {"x": 2.0, "y": 180.0, "z": 0.0}

// 侧面拍摄
"rotation": {"x": 2.0, "y": 145.8, "z": 0.0}
```

### 4. 使用时机

- 场景开始时设置初始镜头（`_startTime:0.0`）
- 对话切换时调整镜头角度
- 重要情节时切换特写镜头

## 相关资源

- [Clip时间轴格式](Clip时间轴格式) - 时间轴系统详解
- [dof](dof) - 独立的景深控制命令
- [shake](shake) - 相机抖动效果
- [coloreffect](coloreffect) - 色彩效果
