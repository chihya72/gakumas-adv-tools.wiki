# Clip 时间轴格式

`clip` 参数是 ADV 脚本中**所有时间相关命令的统一时间轴格式**，用于控制命令的执行时机、持续时间和动画效果。

## 核心发现

通过对 gakumas-data 中大量 txt 文件的系统分析，我们发现：

> **✅ 所有命令的 clip 时间轴格式是统一的！**
>
> 无论是 `actormotion`、`actorfacialoverridemotion`、`message` 还是其他任何命令，它们的 clip 参数都遵循相同的核心结构。

## 格式结构

### 基础格式（9个通用属性）

所有命令**100%包含**的核心属性：

```json
{
  "_startTime": 0.0,          // 开始时间（秒）
  "_duration": 0.8,           // 持续时间（秒）
  "_easeInDuration": 0.0,     // 淡入时长（秒）
  "_easeOutDuration": 0.0,    // 淡出时长（秒）
  "_blendInDuration": -1.0,   // 混合淡入时长（秒，-1.0 表示不混合）
  "_blendOutDuration": -1.0,  // 混合淡出时长（秒，-1.0 表示不混合）
  "_mixInEaseType": 1,        // 混入缓动类型（整数枚举）
  "_mixOutEaseType": 1,       // 混出缓动类型（整数枚举）
  "_timeScale": 1.0           // 时间缩放（1.0 = 正常速度）
}
```

### 扩展格式（12个属性）

某些命令在需要更精细控制时，会添加3个额外属性：

```json
{
  // ... 上述9个基础属性 ...
  "_clipIn": 0.0,             // 裁剪起始点（秒）
  "_mixInCurve": {            // 混入曲线（Unity AnimationCurve）
    "serializedVersion": "2",
    "m_Curve": [],
    "m_PreInfinity": 2,
    "m_PostInfinity": 2,
    "m_RotationOrder": 4
  },
  "_mixOutCurve": {           // 混出曲线（Unity AnimationCurve）
    "serializedVersion": "2",
    "m_Curve": [],
    "m_PreInfinity": 2,
    "m_PostInfinity": 2,
    "m_RotationOrder": 4
  }
}
```

## 属性详解

### 时间控制属性

| 属性 | 类型 | 说明 | 常见值 |
|------|------|------|--------|
| `_startTime` | float | 命令在时间轴上的开始时间 | 0.0 ~ 数百秒 |
| `_duration` | float | 命令的持续时间 | 0.0（瞬时）~ 数十秒 |
| `_timeScale` | float | 时间缩放，影响播放速度 | 1.0（正常速度） |
| `_clipIn` | float | 从动画的哪个时间点开始播放 | 通常为 0.0 |

### 动画过渡属性

| 属性 | 类型 | 说明 | 常见值 |
|------|------|------|--------|
| `_easeInDuration` | float | 开始时的淡入时长 | 0.0 ~ 1.0 |
| `_easeOutDuration` | float | 结束时的淡出时长 | 0.0 ~ 1.0 |
| `_blendInDuration` | float | 与前一个命令的混合时长 | -1.0（不混合）或 0.0 ~ 1.0 |
| `_blendOutDuration` | float | 与下一个命令的混合时长 | -1.0（不混合）或 0.0 ~ 1.0 |

### 缓动曲线属性

| 属性 | 类型 | 说明 | 常见值 |
|------|------|------|--------|
| `_mixInEaseType` | int | 混入缓动类型（枚举） | 1（线性）、4（其他曲线） |
| `_mixOutEaseType` | int | 混出缓动类型（枚举） | 1（线性）、4（其他曲线） |
| `_mixInCurve` | object | 自定义混入曲线 | Unity AnimationCurve 对象 |
| `_mixOutCurve` | object | 自定义混出曲线 | Unity AnimationCurve 对象 |

## 格式变体

### 变体 A：基础格式

**使用场景**：简单操作、瞬时设置、无需动画插值

**示例**：
```
[message text=... clip={"_startTime":0.8,"_duration":4.02,"_easeInDuration":0.0,...}]
[camerasetting setting={...} clip={"_startTime":0.0,"_duration":0.0,...}]
```

### 变体 B：扩展格式

**使用场景**：复杂动画、需要精细控制曲线的情况

**示例**：
```
[actorfacialoverridemotion id=amao setting={...} 
  clip={"_startTime":11.44,"_duration":6.02,"_clipIn":0.0,"_mixInCurve":{...},...}]
[actormotion id=amao motion=... 
  clip={"_startTime":11.44,"_duration":1.77,"_clipIn":0.0,"_mixInCurve":{...},...}]
```

## 命令格式使用情况

### 只使用扩展格式的命令

这些命令总是需要精细的动画控制：

- `actorfacialoverridemotion` - 面部表情覆盖
- `actoradditivemotion` - 角色叠加动画
- `backgroundlayoutgroup` - 背景布局
- `bgmstop` - BGM停止（带淡出）
- `transition` - 过渡效果
- `shake` - 震动效果
- `se` - 音效
- `actorlooktarget` / `actorlooktargettween` - 注视控制
- `actorrenderer` - 渲染器控制
- `cameratween` - 相机补间

### 同时使用两种格式的命令

根据具体需求动态选择：

- `actormotion` - 角色动作（简单动作用基础，复杂动作用扩展）
- `actorfacialmotion` - 面部动画
- `message` - 消息对话框
- `voice` - 语音
- `camerasetting` - 相机设置
- `actorlayoutgroup` - 角色布局
- `backgroundsetting` - 背景设置
- `bgmplay` - BGM播放
- `fade` - 淡入淡出

## 实用技巧

### 1. 瞬时执行

设置 `_duration` 为 `0.0`：

```json
{"_startTime":0.0,"_duration":0.0,...}
```

### 2. 平滑过渡

使用非零的 `_easeInDuration` 和 `_easeOutDuration`：

```json
{"_startTime":10.0,"_duration":2.0,"_easeInDuration":0.5,"_easeOutDuration":0.5,...}
```

### 3. 命令重叠

通过调整 `_startTime`，让多个命令同时执行：

```
[actormotion id=amao motion=... clip={"_startTime":5.0,"_duration":2.0,...}]
[actorfacialmotion id=amao motion=... clip={"_startTime":5.0,"_duration":0.5,...}]
[voice voice=... clip={"_startTime":5.1,"_duration":3.6,...}]
```

### 4. 混合动画

设置 `_blendInDuration` 和 `_blendOutDuration` 为正值，实现平滑混合：

```json
{"_blendInDuration":0.7,"_blendOutDuration":0.7,...}
```

## 解析器实现建议

### 1. 基础解析器

只解析9个通用属性：

```python
def parse_clip(clip_json):
    return {
        'start_time': clip_json['_startTime'],
        'duration': clip_json['_duration'],
        'ease_in': clip_json['_easeInDuration'],
        'ease_out': clip_json['_easeOutDuration'],
        'blend_in': clip_json['_blendInDuration'],
        'blend_out': clip_json['_blendOutDuration'],
        'mix_in_type': clip_json['_mixInEaseType'],
        'mix_out_type': clip_json['_mixOutEaseType'],
        'time_scale': clip_json['_timeScale']
    }
```

### 2. 扩展解析器

检测并解析额外的3个属性：

```python
def parse_clip_extended(clip_json):
    clip = parse_clip(clip_json)
    
    # 检测是否为扩展格式
    if '_clipIn' in clip_json:
        clip['clip_in'] = clip_json['_clipIn']
        clip['mix_in_curve'] = clip_json.get('_mixInCurve')
        clip['mix_out_curve'] = clip_json.get('_mixOutCurve')
    
    return clip
```

### 3. 格式检测

判断使用的是哪种格式：

```python
def is_extended_format(clip_json):
    return '_clipIn' in clip_json
```

## 常见值参考

### _blendInDuration / _blendOutDuration

- `-1.0` - 不进行混合（最常见）
- `0.0` - 立即混合，无过渡时间
- `0.7` - 标准混合时长（常见于动作过渡）
- `1.0+` - 较长的混合时间

### _mixInEaseType / _mixOutEaseType

- `1` - 线性缓动（最常见）
- `4` - 自定义曲线（配合 `_mixInCurve` / `_mixOutCurve` 使用）

### _timeScale

- `1.0` - 正常速度（几乎所有情况）
- `<1.0` - 慢动作（极少见）
- `>1.0` - 快动作（极少见）

## 数据来源

本文档基于对 gakumas-data 中大量 txt 文件的系统分析得出，包括：
- 分析了 20+ 种不同命令
- 检查了 3000+ 个 clip 时间轴实例
- 验证了格式的一致性和变体规律

详细分析脚本和数据可参考：
- [analyze_clip_timeline.py](../analyze_clip_timeline.py)
- [clip_timeline_format_report.md](../clip_timeline_format_report.md)

## 相关页面

- [[actormotion]] - 角色动作命令
- [[actorfacialoverridemotion]] - 面部表情覆盖命令
- [[message]] - 消息对话框命令
- [[camerasetting]] - 相机设置命令
- [[transition]] - 过渡效果命令

---

📝 **最后更新**：2026-01-02  
🔍 **数据版本**：基于 gakumas-data 分析
