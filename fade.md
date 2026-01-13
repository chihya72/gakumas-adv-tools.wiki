# fade - 淡入淡出控制命令

`fade` 是 ADV 脚本中的**屏幕淡入淡出控制命令**，用于**控制整个场景画面的透明度变化**，实现淡入淡出效果。该命令常用于场景过渡、开场和结束场景。

## 语法结构

```
[fade from=起始值 to=结束值 clip=\{时间轴配置\}]
```

## 核心概念

### 淡入淡出的作用

`fade` 命令通过控制屏幕覆盖层的透明度实现视觉过渡效果：

- **淡入（Fade In）**：从黑屏到正常画面（`from=1 to=0`）
- **淡出（Fade Out）**：从正常画面到黑屏（`from=0 to=1`）

**常见使用场景**：
- **场景开始**：淡入效果，让画面从黑屏逐渐显示
- **场景结束**：淡出效果，让画面逐渐变黑
- **场景转换**：先淡出再淡入，实现平滑的场景切换
- **特殊效果**：配合其他命令实现时间流逝、回忆等效果

### 透明度值系统

`fade` 命令使用 **0-1** 的数值表示透明度：

- **0**：完全透明（黑屏覆盖层不可见，正常显示场景画面）
- **1**：完全不透明（黑屏覆盖层完全遮挡场景，画面全黑）
- **0.5**：半透明（场景显示，但被半透明黑屏遮挡）

**视觉效果**：
```
from=1, to=0  →  黑屏 → 正常画面（淡入）
from=0, to=1  →  正常画面 → 黑屏（淡出）
from=0, to=0  →  始终正常显示
from=1, to=1  →  始终黑屏
```

## 参数详解

### from - 起始值

**作用**：淡入淡出效果的起始透明度值

**取值范围**：`0.0` - `1.0`

**常用值**：
- `0` - 起始时完全透明（正常画面）
- `1` - 起始时完全不透明（黑屏）
- `0.5` - 起始时半透明

**使用场景**：
- 场景开始时设置为 `1`（从黑屏开始）
- 淡出效果时设置为 `0`（从正常画面开始）

### to - 结束值

**作用**：淡入淡出效果的结束透明度值

**取值范围**：`0.0` - `1.0`

**常用值**：
- `0` - 结束时完全透明（正常画面）
- `1` - 结束时完全不透明（黑屏）
- `0.5` - 结束时半透明

**使用场景**：
- 淡入效果时设置为 `0`（结束时显示正常画面）
- 场景结束时设置为 `1`（结束时变为黑屏）

### clip - 时间轴配置

控制淡入淡出的时间和时长。**所有带时间轴的命令都使用统一的 Clip 格式。**

> 📖 **详细文档**：[Clip 时间轴格式](Clip时间轴格式) - 包含完整的属性说明、使用模式和实现示例

**关键参数**：
- `_startTime` - 淡入淡出开始的时间点（秒）
- `_duration` - 淡入淡出持续时间（秒）
- `_easeInDuration` / `_easeOutDuration` - 缓动时间（通常为 `0.0`）

**常用 duration 值**：
- `0.3` - 快速过渡（0.3秒）
- `0.5` - 较快过渡（0.5秒）
- `0.8` - 标准过渡（0.8秒，最常用）
- `1.0` - 缓慢过渡（1.0秒）
- `2.0` - 非常缓慢的过渡（2.0秒）

**典型 clip 结构**：
```json
{
  "_startTime": 0.0,
  "_duration": 0.8,
  "_clipIn": 0.0,
  "_easeInDuration": 0.0,
  "_easeOutDuration": 0.0,
  "_blendInDuration": -1.0,
  "_blendOutDuration": -1.0,
  "_mixInEaseType": 1,
  "_mixInCurve": {"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4},
  "_mixOutEaseType": 1,
  "_mixOutCurve": {"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4},
  "_timeScale": 1.0
}
```

## 💡 使用示例

### 示例 1: 场景开始 - 标准淡入

```
[fade from=1 to=0 clip=\{"_startTime":0.0,"_duration":0.8,"_clipIn":0.0,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixInCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_mixOutEaseType":1,"_mixOutCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_timeScale":1.0\}]
```

**效果**：场景从黑屏开始，在0.8秒内逐渐显示正常画面

**用途**：场景开场、章节开始、新场景引入

**时间轴**：
- 0.0秒：黑屏（`from=1`）
- 0.8秒：完全显示（`to=0`）

### 示例 2: 场景结束 - 快速淡出

```
[fade from=0 to=1 clip=\{"_startTime":50.5,"_duration":0.5,"_clipIn":0.0,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixInCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_mixOutEaseType":1,"_mixOutCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_timeScale":1.0\}]
```

**效果**：在50.5秒时，画面在0.5秒内从正常显示逐渐变为黑屏

**用途**：场景结尾、章节结束、戏剧性转场

**时间轴**：
- 50.5秒：正常画面（`from=0`）
- 51.0秒：完全黑屏（`to=1`）

### 示例 3: 快速淡入 - 开门场景

```
[fade from=1 to=0 clip=\{"_startTime":0.0,"_duration":0.3,"_clipIn":0.0,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixInCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_mixOutEaseType":1,"_mixOutCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_timeScale":1.0\}]
```

**效果**：快速淡入（0.3秒），适合突然进入场景的情况

**用途**：开门、突然苏醒、快速转场

### 示例 4: 只保留黑屏（无过渡）

```
[fade from=0 clip=\{"_startTime":2.5438946963,"_duration":0.3,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixOutEaseType":1,"_timeScale":1.0\}]
```

**效果**：省略 `to` 参数时，从正常画面开始淡入淡出效果（具体行为依赖于实现）

**用途**：特殊场景过渡

**注意**：通常建议明确指定 `to` 参数以确保效果符合预期。

### 示例 5: 场景转换序列

```
# 第一步：淡出当前场景
[fade from=0 to=1 clip=\{"_startTime":30.0,"_duration":0.8,...\}]

# 第二步：切换背景、角色等（在黑屏期间）
[backgroundsetting ...]
[actorlayoutgroup ...]

# 第三步：淡入新场景
[fade from=1 to=0 clip=\{"_startTime":31.5,"_duration":0.8,...\}]
```

**效果**：完整的场景转换流程，平滑过渡到新场景

**用途**：跨场景切换、时间跳跃、地点变换

**时间轴**：
- 30.0秒：开始淡出
- 30.8秒：完全黑屏
- 30.8-31.5秒：在黑屏期间切换场景
- 31.5秒：开始淡入
- 32.3秒：完全显示新场景

## 实战技巧

### 1. 选择合适的过渡时间

根据场景的节奏和氛围选择 `clip._duration` 值：

```txt
快节奏/紧急场景:
duration=0.3

标准场景转换:
duration=0.8

缓慢/情感场景:
duration=1.0 - 2.0

戏剧性效果:
duration=2.0+
```

### 2. 淡入淡出的标准模式

**场景开始（淡入）**：
```
[fade from=1 to=0 clip=\{"_startTime":0.0,"_duration":0.8,...\}]
```

**场景结束（淡出）**：
```
[fade from=0 to=1 clip=\{"_startTime":场景结束时间,"_duration":0.8,...\}]
```

**场景切换（淡出+淡入）**：
```
[fade from=0 to=1 clip=\{"_startTime":T1,"_duration":0.8,...\}]
# 在黑屏期间更换场景元素
[fade from=1 to=0 clip=\{"_startTime":T2,"_duration":0.8,...\}]
```

### 3. 与其他命令的配合

**配合背景切换**：
```
[fade from=0 to=1 clip=\{"_startTime":10.0,"_duration":0.5,...\}]
[backgroundsetting setting=\{新背景\} clip=\{"_startTime":10.6,...\}]
[fade from=1 to=0 clip=\{"_startTime":11.0,"_duration":0.5,...\}]
```

**配合角色切换**：
```
[fade from=0 to=1 clip=\{"_startTime":15.0,"_duration":0.3,...\}]
[actorlayoutgroup layouts=[...新角色...] clip=\{"_startTime":15.4,...\}]
[fade from=1 to=0 clip=\{"_startTime":15.5,"_duration":0.3,...\}]
```

**配合过渡效果（transition）**：
```
# 先用 fade 遮挡
[fade from=0 to=1 clip=\{"_startTime":20.0,"_duration":0.3,...\}]
# 在遮挡期间使用 transition 命令切换场景
[transition type=... clip=\{"_startTime":20.4,...\}]
# 再用 fade 显示
[fade from=1 to=0 clip=\{"_startTime":21.0,"_duration":0.3,...\}]
```

### 4. 时间轴设计技巧

**黑屏缓冲时间**：在淡出和淡入之间留出足够时间加载新场景：
```
淡出结束时间 + 0.5-1.0秒 = 淡入开始时间
```

**避免闪烁**：确保 `to=1` 的淡出完成后再切换场景元素。

**平滑体验**：淡入淡出的时间应该与对话、音乐等其他元素协调。

### 5. 特殊效果创意

**闪回效果**：
```
# 快速淡出
[fade from=0 to=1 clip=\{"_startTime":T,"_duration":0.2,...\}]
# 切换到回忆场景
[backgroundsetting ...]
# 快速淡入
[fade from=1 to=0 clip=\{"_startTime":T+0.3,"_duration":0.2,...\}]
```

**醒来效果**：
```
# 从黑屏缓慢淡入，模拟睁眼
[fade from=1 to=0 clip=\{"_startTime":0.0,"_duration":2.0,...\}]
```

**失去意识效果**：
```
# 缓慢淡出到黑屏，模拟晕倒
[fade from=0 to=1 clip=\{"_startTime":T,"_duration":1.5,...\}]
```

## 注意事项

1. **参数必须性**：通常应该同时指定 `from` 和 `to` 参数以确保效果明确

2. **时间轴协调**：`fade` 的 `_startTime` 和 `_duration` 必须与其他命令协调，避免视觉冲突

3. **黑屏状态持续**：淡出到黑屏（`to=1`）后，画面会保持黑屏状态直到下一个 `fade` 命令

4. **初始状态**：场景开始时，如果不使用 `fade`，画面默认为正常显示（相当于 `from=0 to=0`）

5. **性能考虑**：频繁的淡入淡出可能影响流畅度，建议合理使用

6. **与其他视觉效果的优先级**：`fade` 是全屏效果，会覆盖在所有其他视觉元素之上

7. **缓冲时间**：在场景切换时，建议在淡出完成和淡入开始之间留出 0.5-1.0 秒的黑屏缓冲时间，确保新场景元素完全加载

## 相关命令

- [transition](transition) - 场景转换效果命令（提供更多样化的转场效果）
- [backgroundsetting](backgroundsetting) - 背景设置命令（常与 fade 配合使用）
- [actorlayoutgroup](actorlayoutgroup) - 角色布局命令（场景切换时更换角色）
- [camerasetting](camerasetting) - 相机设置命令（场景切换时更换视角）

## 相关资源

- [Clip 时间轴格式](Clip时间轴格式) - 时间轴系统详解
- [TransitionEditor](TransitionEditor) - 编辑器中的转场效果编辑器
- 查看 `gakumas-data/data/` 目录中的实际场景文件了解更多使用示例

---

**最后更新**：2026年1月13日
