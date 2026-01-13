# backgroundgroup - 背景组

`backgroundgroup` 是 ADV 场景中用于**定义和管理背景资源**的指令。它在每个场景文件的开头声明，用于加载该场景中会用到的所有背景资源。

## 语法结构

```
[backgroundgroup backgrounds=[background id=背景ID src=背景资源路径] backgrounds=[background id=背景ID src=背景资源路径] ...]
```

## 参数详解

### backgrounds - 背景数组

包含一个或多个 `background` 配置，每个配置定义一个背景。

### background 子参数

#### id - 背景标识符

自定义的唯一标识符，用于后续命令引用该背景。

**注意**：同一场景内ID必须唯一。

**常见ID命名**：`bg1`、`bg2`（通用标识）、`P`（主要背景）、`corridor`、`station`（使用场景名称）等。

#### src - 背景资源路径

指向实际的背景图片/模型资源。

## 背景类型

根据资源路径，背景可以分为以下几类：

### 1. 3D 场景背景
使用 `env_3d_` 前缀，通常是学校内的场景。

**常见 3D 背景：**
- `env_3d_adv_classroom-00-00-noon` - 教室（正午）
- `env_3d_adv_courtyard-00-00-noon` - 庭院（正午）
- `env_3d_adv_corridor-00-00-noon` - 走廊（正午）
- `env_3d_adv_councilroom-00-00-noon` - 学生会室（正午）
- `env_3d_adv_danceroom-00-00-noon` - 舞蹈室（正午）
- `env_3d_adv_hallway-00-00-noon` - 大厅（正午）
- `env_3d_adv_waitingroom-00-00-noon` - 等候室（正午）

### 2. 2D 场景背景
使用 `env_2d_` 前缀，包括宿舍、校外场景和特殊场景。

**宿舍场景：**
- `env_2d_adv_dormitory-*room-00-night` - 各角色的宿舍房间（夜晚）
- `env_2d_adv_dormitory-gate-00-noon` - 宿舍大门（正午）

**校外场景：**
- `env_2d_adv_outschool-station-00-noon` - 车站（正午）
- `env_2d_adv_outschool-aquarium-00-noon` - 水族馆（正午）
- `env_2d_adv_outschool-cafe-seat-00-noon` - 咖啡厅座位（正午）
- `env_2d_adv_outschool-karaoke-in-00-noon` - 卡拉OK包间（正午）
- `env_2d_adv_outschool-sports-facilities-00-noon` - 体育设施（正午）
- `env_2d_adv_outschool-townstreet-00-night` - 街道（夜晚）

**特殊场景：**
- `env_2d_adv_other-autograph-session-00-noon` - 签名会场景
- `env_2d_adv_other-dream-00-noon` - 梦境场景
- `env_2d_adv_other-sky-00-noon` - 天空场景
- `env_2d_adv_other-howling-over-the-world-*` - 特殊事件背景（如"世界尽头"系列）

## 💡 使用示例

### 示例 1: 单一背景场景

最简单的情况，场景只使用一个背景：

```
[backgroundgroup backgrounds=[background id=bg1 src=env_3d_adv_courtyard-00-00-noon]]
```

在这个例子中：
- 定义了一个ID为 `bg1` 的背景
- 使用的是学校庭院的3D场景（正午时分）

### 示例 2: 多背景场景

当场景需要切换多个背景时，可以在开头一次性声明所有背景：

```
[backgroundgroup backgrounds=[background id=corridor src=env_3d_adv_corridor-00-00-noon] backgrounds=[background id=station src=env_2d_adv_outschool-station-00-noon] backgrounds=[background id=aquarium src=env_2d_adv_outschool-aquarium-00-noon]]
```

在这个例子中：
- 定义了三个不同的背景
- 分别为走廊、车站和水族馆
- 后续可以通过 `backgroundsetting` 指令切换这些背景

### 示例 3: 带动画背景的场景

某些场景可能包含需要动画效果的背景：

```
[backgroundgroup backgrounds=[background id=P src=env_3d_adv_classroom-00-00-noon] backgrounds=[background id=animate src=env_2d_adv_other-autograph-session-00-noon]]
```

### 示例 4: 复杂多场景示例

特殊事件中可能使用多个背景来构建复杂场景：

```
[backgroundgroup backgrounds=[background id=kichi src=env_2d_adv_other-howling-over-the-world-base-00-night] backgrounds=[background id=room src=env_2d_adv_other-howling-over-the-world-base-01-night] backgrounds=[background id=haikyo src=env_2d_adv_other-howling-over-the-world-street-00-night]]
```

## 实战技巧

### 1. 背景ID命名

背景ID可以自定义，常见的命名模式：
- `bg1`, `bg2` - 通用标识
- `P` - 主要背景
- `corridor`, `station` - 使用场景名称

**注意**：同一场景中每个背景的ID必须唯一。

### 2. 背景资源路径规则

背景资源路径遵循以下命名模式：

```
env_[维度]_adv_[位置类型]-[具体位置]-[变体]-[时间]
```

**路径组成部分**：

| 部分 | 说明 | 可选值 |
|------|------|--------|
| 维度 | 场景类型 | `2d`, `3d` |
| 位置类型 | 场景大类 | `classroom`, `dormitory`, `outschool`, `other` |
| 具体位置 | 详细位置 | 各种场景名称 |
| 变体 | 同场景不同版本 | `00`, `01` 等 |
| 时间 | 时间段 | `noon`, `night` 等 |

**示例解析**：

| 资源路径 | 维度 | 类型 | 位置 | 变体 | 时间 | 说明 |
|----------|------|------|------|------|------|------|
| `env_3d_adv_classroom-00-00-noon` | 3D | 校内 | 教室 | 00-00 | 正午 | 3D教室场景 |
| `env_2d_adv_dormitory-hmszroom-00-night` | 2D | 宿舍 | 美铃房间 | 00 | 夜晚 | 美铃宿舍夜景 |
| `env_2d_adv_outschool-station-00-noon` | 2D | 校外 | 车站 | 00 | 正午 | 校外车站 |
| `env_2d_adv_other-sky-00-noon` | 2D | 特殊 | 天空 | 00 | 正午 | 天空背景 |

## 实战技巧

### 1. 背景ID命名

背景ID可以自定义，常见的命名模式：
- `bg1`, `bg2` - 通用标识
- `P` - 主要背景
- `corridor`, `station` - 使用场景名称

**注意**：同一场景中每个背景的ID必须唯一。

### 2. 背景资源路径规则

背景资源路径遵循以下命名模式：

```
env_[维度]_adv_[位置类型]-[具体位置]-[变体]-[时间]
```

**路径组成部分**：

| 部分 | 说明 | 可选值 |
|------|------|--------|
| 维度 | 场景类型 | `2d`, `3d` |
| 位置类型 | 场景大类 | `classroom`, `dormitory`, `outschool`, `other` |
| 具体位置 | 详细位置 | 各种场景名称 |
| 变体 | 同场景不同版本 | `00`, `01` 等 |
| 时间 | 时间段 | `noon`, `night` 等 |

**示例解析**：

| 资源路径 | 维度 | 类型 | 位置 | 变体 | 时间 | 说明 |
|----------|------|------|------|------|------|------|
| `env_3d_adv_classroom-00-00-noon` | 3D | 校内 | 教室 | 00-00 | 正午 | 3D教室场景 |
| `env_2d_adv_dormitory-hmszroom-00-night` | 2D | 宿舍 | 美铃房间 | 00 | 夜晚 | 美铃宿舍夜景 |
| `env_2d_adv_outschool-station-00-noon` | 2D | 校外 | 车站 | 00 | 正午 | 校外车站 |
| `env_2d_adv_other-sky-00-noon` | 2D | 特殊 | 天空 | 00 | 正午 | 天空背景 |

### 3. 常见场景组合

#### 学校内场景
```
[backgroundgroup backgrounds=[background id=classroom src=env_3d_adv_classroom-00-00-noon]]
```

#### 校内到校外的过渡
```
[backgroundgroup backgrounds=[background id=gate src=env_2d_adv_dormitory-gate-00-noon] backgrounds=[background id=town src=env_2d_adv_outschool-townstreet-00-night]]
```

#### 活动场景
```
[backgroundgroup backgrounds=[background id=stage src=env_3d_adv_classroom-00-00-noon] backgrounds=[background id=event src=env_2d_adv_other-autograph-session-00-noon]]
```

#### 特殊剧情场景
```
[backgroundgroup backgrounds=[background id=dream src=env_2d_adv_other-dream-00-noon] backgrounds=[background id=sky src=env_2d_adv_other-sky-00-noon]]
```

## 与其他命令的配合

### backgroundsetting

在场景中切换或调整背景时使用：

```
[backgroundsetting id=station setting={"position":{"x":0.0,"y":0.0},"scale":{"x":1.0,"y":1.0},"angle":0.0} clip={...}]
```

这里的 `id` 参数必须对应 `backgroundgroup` 中定义的背景ID。`clip` 参数控制切换的时间轴，详见 [Clip 时间轴格式](Clip时间轴格式)。

**时间轴特点**：backgroundsetting 的 `clip._duration` 通常为 **0**（瞬时切换），`_startTime` 根据剧情时间点设置。

### fade

场景开始时通常配合淡入效果：

```
[backgroundgroup backgrounds=[background id=bg1 src=env_3d_adv_classroom-00-00-noon]]
[fade from=1 to=0 clip={...}]
```

`clip` 参数控制淡入淡出的时间轴，详见 [Clip 时间轴格式](Clip时间轴格式)。

**时间轴特点**：fade 的 `clip._duration` 通常为 **0.5 或 0.8 秒**（渐变过程需要时间），场景开头的淡入通常使用 `_startTime: 0.0, _duration: 0.8`。

## 注意事项

1. **预加载所有背景**：在场景开始时，通过 `backgroundgroup` 预加载所有会用到的背景资源
2. **ID唯一性**：同一场景中，每个背景的 `id` 必须唯一
3. **资源有效性**：确保 `src` 路径指向的资源文件存在
4. **性能考虑**：避免在单个场景中加载过多背景，可能影响性能
5. **切换顺序**：多背景场景中，第一个声明的背景通常作为初始显示背景

## 常见场景组合

### 学校内场景
```
[backgroundgroup backgrounds=[background id=classroom src=env_3d_adv_classroom-00-00-noon]]
```

### 校内到校外的过渡
```
[backgroundgroup backgrounds=[background id=gate src=env_2d_adv_dormitory-gate-00-noon] backgrounds=[background id=town src=env_2d_adv_outschool-townstreet-00-night]]
```

### 活动场景
```
[backgroundgroup backgrounds=[background id=stage src=env_3d_adv_classroom-00-00-noon] backgrounds=[background id=event src=env_2d_adv_other-autograph-session-00-noon]]
```

### 特殊剧情场景
```
[backgroundgroup backgrounds=[background id=dream src=env_2d_adv_other-dream-00-noon] backgrounds=[background id=sky src=env_2d_adv_other-sky-00-noon]]
```

## � 相关命令

- [backgroundsetting](backgroundsetting) - 背景设置和切换
- [fade](fade) - 淡入淡出效果
- [camerasetting](camerasetting) - 相机设置（3D场景）

## �📚 参考资料

- 查看实际场景文件了解更多背景使用示例
- 完整的背景资源列表可以通过扫描 `gakumas-data/data/` 目录获取
