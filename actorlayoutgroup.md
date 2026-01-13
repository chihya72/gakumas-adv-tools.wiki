# actorlayoutgroup - 角色布局配置命令

`actorlayoutgroup` 是 ADV 脚本中的布局命令，用于**让已定义的角色出现在场景中，并配置其位置、旋转和缩放**。角色ID必须先通过 `actorgroup` 命令定义后才能使用。

## 命令格式

```
[actorlayoutgroup 
  layouts=[actorlayout 
    id=自定义角色ID 
    transform=\{JSON变换配置\}
  ] 
  clip=\{时间轴配置\}
]
```

## 核心概念

### 工作流程

1. **定义阶段**：使用 `actorgroup` 定义角色ID并加载模型（如 `fktn`、`amao`、`hmsz`）
2. **布局阶段**：使用 `actorlayoutgroup` 让角色出现并设置位置
3. **使用阶段**：在其他命令中直接引用该ID

```
[actorgroup actors=[actor id=fktn body=mdl_chr_fktn... face=... hair=...]]  ← 定义角色ID
[actorlayoutgroup layouts=[actorlayout id=fktn transform=\{...\}]]          ← 让角色出现
[message name=琴音 ...]                                                      ← 使用ID（隐式）
[voice actorId=fktn ...]                                                    ← 使用ID（显式）
[actorfacialoverridemotion id=fktn ...]                                     ← 使用ID（显式）
```

### 命令依赖关系

**正确的命令顺序**：
1. 先使用 `[actorgroup]` 定义角色ID并加载3D模型
2. 再使用 `[actorlayoutgroup]` 让角色出现在场景中
3. 最后使用其他角色命令控制该角色

**依赖该角色ID的命令**：
- `[message]` - 对话文本
- `[voice]` - 语音播放
- `[actormotion]` - 角色动作
- `[actorfacialmotion]` - 面部表情动画
- `[actorfacialoverridemotion]` - 面部表情覆盖
- `[actortween]` - 角色补间动画
- `[actoradditivemotion]` - 角色叠加动画
- `[actordisabletalk]` - 禁用对话动画
- `[actoreyeblink]` - 眨眼动画

## 参数详解

### layouts - 布局数组

包含一个或多个 `actorlayout` 配置，每个配置对应一个角色。

#### 单角色示例
```
layouts=[actorlayout id=fktn transform=\{...\}]
```

#### 多角色示例
```
layouts=[
  actorlayout id=hume transform=\{...\},
  actorlayout id=jsna transform=\{...\},
  actorlayout id=hmsz transform=\{...\}
]
```

### id - 角色标识符

**作用**：引用已通过 `actorgroup` 定义的角色ID

**重要说明**：
- 该ID必须在 `actorgroup` 中已定义
- 不能使用未定义的ID，否则角色不会出现
- 通常使用角色名字的缩写（如 `amao`、`fktn`、`hmsz`）

**常见角色ID映射**：
| ID | 角色 | ID | 角色 |
|----|------|----|------|
| `amao` | 有村麻央 | `fktn` | 藤田琴音 |
| `hmsz` | 秦谷美铃 | `hrnm` | 姬崎莉波 |
| `ttmr` | 月村手毬 | `jsna` | 十王星南 |
| `hume` | 花海佑芽 | `hski` | 花海咲季 |
| `atbm` | 雨夜燕 | `kcna` | 仓本千奈 |
| `kllj` | 葛城莉莉娅 | `nasr` | 根绪亚纱里 |
| `shro` | 筱泽广 | `ssmk` | 紫云清夏 |

### transform - 空间变换配置

JSON 格式的3D变换参数，定义角色在场景中的**位置**、**旋转**和**缩放**。

#### 完整结构
```json
{
  "position": {"x": 0.02, "y": 0.0, "z": 2.23},    // 位置（米）
  "rotation": {"x": 0.0, "y": -34.0, "z": 0.0},    // 旋转（度）
  "scale": {"x": 1.0, "y": 1.0, "z": 1.0}          // 缩放（倍数）
}
```

#### position - 位置坐标
- **x**：左右位置（负值向左，正值向右）
- **y**：上下位置（通常为 `0.0`）
- **z**：前后位置（正值向前，负值向后）

**常用值参考**：
- 单人居中：`{"x": 0.0, "y": 0.0, "z": 2.0}`
- 双人布局：
  - 左侧：`{"x": -1.5, "y": 0.0, "z": 2.0}`
  - 右侧：`{"x": 1.5, "y": 0.0, "z": 2.0}`

#### rotation - 旋转角度
- **x**：俯仰角度（通常为 `0.0`）
- **y**：水平旋转（面向相机的角度）
  - `-34.0` = 略微向左转
  - `0.0` = 正面朝向相机
  - `34.0` = 略微向右转
- **z**：翻滚角度（通常为 `0.0`）

**常用值参考**：
- 正面：`{"x": 0.0, "y": 0.0, "z": 0.0}`
- 左侧45度：`{"x": 0.0, "y": -45.0, "z": 0.0}`
- 右侧45度：`{"x": 0.0, "y": 45.0, "z": 0.0}`

#### scale - 缩放比例
- **x**、**y**、**z**：各轴缩放倍数（通常都为 `1.0`）

**常用值参考**：
- 标准大小：`{"x": 1.0, "y": 1.0, "z": 1.0}`
- 放大10%：`{"x": 1.1, "y": 1.1, "z": 1.1}`

### clip - 时间轴配置

控制布局变化的时间和过渡效果。**所有带时间轴的命令都使用统一的 Clip 格式。**

> 📖 **详细文档**：[Clip 时间轴格式](Clip时间轴格式) - 包含完整的属性说明、使用模式和实现示例

**时间轴特点**：actorlayoutgroup 的 `clip._duration` 通常为 **0**（瞬时定位），通过不同 `_startTime` 切换角色或调整位置。需要平滑移动时应使用 `actortween` 命令。

**角色切换技巧**：在不同时间点使用 actorlayoutgroup 可实现场景中角色的切换或重新定位，使用 `transition` 过渡效果可遮挡角色切换的瞬间

## 💡 使用示例

### 示例 1: 单角色场景 - 基础定义

```
[actorlayoutgroup 
  layouts=[actorlayout 
    id=fktn 
    transform=\{"position":\{"x":0.02,"y":0.0,"z":2.23\},"rotation":\{"x":0.0,"y":-34.0,"z":0.0\},"scale":\{"x":1.0,"y":1.0,"z":1.0\}\}
  ] 
  clip=\{"_startTime":0.0,"_duration":0.0,...\}
]

[message text=最喜欢你了！！！！ name=琴音 ...]
[voice actorId=fktn ...]
[actorfacialoverridemotion id=fktn ...]
```

**效果**：定义角色 `fktn`，位于画面中央偏右 2.23 米处，略微左转 34 度。

### 示例 2: 多角色场景 - 学生会

```
[actorgroup 
  actors=[actor id=hume body=mdl_chr_hume-schl-0000_body ...] 
  actors=[actor id=jsna body=mdl_chr_jsna-schl-0000_body ...] 
  actors=[actor id=hmsz body=mdl_chr_hmsz-schl-0000_body ...]
]

[actorlayoutgroup 
  layouts=[actorlayout 
    id=hume 
    transform=\{"position":\{"x":1.23,"y":0.0,"z":-5.44\},"rotation":\{"x":0.0,"y":88.66,"z":0.0\},"scale":\{"x":1.0,"y":1.0,"z":1.0\}\}
  ] 
  clip=\{"_startTime":0.0,"_duration":0.0,...\}
]

[actorlayoutgroup 
  layouts=[actorlayout 
    id=hmsz 
    transform=\{"position":\{"x":1.40,"y":0.0,"z":-5.20\},"rotation":\{"x":0.0,"y":155.38,"z":0.0\},"scale":\{"x":1.0,"y":1.0,"z":1.0\}\}
  ] 
  clip=\{"_startTime":7.44,"_duration":0.0,...\}
]

[actorlayoutgroup 
  layouts=[actorlayout 
    id=jsna 
    transform=\{"position":\{"x":1.47,"y":0.0,"z":-4.87\},"rotation":\{"x":0.0,"y":168.0,"z":0.0\},"scale":\{"x":1.0,"y":1.0,"z":1.0\}\}
  ] 
  clip=\{"_startTime":14.49,"_duration":0.0,...\}
]

[message text=大家辛苦啦～♪ name=佑芽 ...]
[voice actorId=hume ...]
```

**效果**：三个角色在不同时间点出现在场景中，各自有独立的位置和朝向。

### 示例 3: 动态更新位置

```
# 初始位置
[actorlayoutgroup 
  layouts=[actorlayout 
    id=fktn 
    transform=\{"position":\{"x":0.02,"y":0.0,"z":2.23\},"rotation":\{"x":0.0,"y":-34.0,"z":0.0\},"scale":\{"x":1.0,"y":1.0,"z":1.0\}\}
  ] 
  clip=\{"_startTime":0.0,"_duration":0.0,...\}
]

# 8.79秒后更新位置（保持不变）
[actorlayoutgroup 
  layouts=[actorlayout 
    id=fktn 
    transform=\{"position":\{"x":0.02,"y":0.0,"z":2.23\},"rotation":\{"x":0.0,"y":-34.0,"z":0.0\},"scale":\{"x":1.0,"y":1.0,"z":1.0\}\}
  ] 
  clip=\{"_startTime":8.79,"_duration":0.0,...\}
]

# 配合 actortween 实现平滑移动
[actortween 
  id=fktn 
  from=\{"position":\{"x":0.02,"y":0.0,"z":2.23\},...\} 
  to=\{"position":\{"x":0.02,"y":0.0,"z":2.23\},"rotation":\{"x":0.0,"y":-36.8,"z":0.0\},...\} 
  ease=InOutSine 
  clip=\{"_startTime":3.0,"_duration":0.29,...\}
]
```

**效果**：角色位置在不同时间点可以被重新定义，配合 `actortween` 可实现平滑过渡。

## 实战技巧

### 1. 快速调整角色位置

```txt
原始:
transform=\{"position":\{"x":0.02,"y":0.0,"z":2.23\}

向左移动1米:
transform=\{"position":\{"x":-0.98,"y":0.0,"z":2.23\}

向前移动0.5米:
transform=\{"position":\{"x":0.02,"y":0.0,"z":2.73\}
```

### 2. 调整角色朝向

```txt
原始（左转34度）:
"rotation":\{"x":0.0,"y":-34.0,"z":0.0\}

改为正面:
"rotation":\{"x":0.0,"y":0.0,"z":0.0\}

改为右转45度:
"rotation":\{"x":0.0,"y":45.0,"z":0.0\}
```

### 3. 多角色对称布局

```json
// 左侧角色
{"position":{"x":-1.5,"y":0.0,"z":2.0},"rotation":{"x":0.0,"y":20.0,"z":0.0}}

// 右侧角色
{"position":{"x":1.5,"y":0.0,"z":2.0},"rotation":{"x":0.0,"y":-20.0,"z":0.0}}
```

### 4. 更新布局而不改变状态

有时需要在时间轴上"重新声明"布局（即使参数相同），以确保后续命令的同步：

```
[actorlayoutgroup layouts=[actorlayout id=fktn transform=\{...(相同参数)...\}] 
  clip=\{"_startTime":23.5,"_duration":0.0,...\}
]
```

这在镜头切换或场景转换时很常见。

## 注意事项

1. **ID定义顺序**：必须先通过 `actorgroup` 定义角色ID，再使用 `actorlayoutgroup` 让角色出现
2. **JSON转义**：在 ADV 脚本中，JSON 的 `{` 需要转义为 `\{`，`}` 转义为 `\}`
3. **坐标系统**：使用 Unity 左手坐标系（Y轴向上，Z轴向前）
4. **角色模型**：`actorgroup` 加载模型 → `actorlayoutgroup` 设置位置 → 角色出现
5. **重复定义**：同一角色ID可以在不同时间点重新设置布局（镜头切换、场景转换）
6. **duration通常为0**：布局变化通常是瞬时的（`_duration: 0.0`），平滑移动应使用 `actortween`
7. **不出现的角色**：只在 `actorgroup` 中定义但未使用 `actorlayoutgroup` 的角色不会显示在场景中

## 实验探索

### 常见位置预设

| 场景类型 | x | y | z | rotation.y | 说明 |
|---------|---|---|---|-----------|------|
| 单人居中 | 0.0 | 0.0 | 2.0 | 0.0 | 正面朝向相机 |
| 单人偏右 | 0.02 | 0.0 | 2.23 | -34.0 | 略微左转 |
| 双人左侧 | -1.5 | 0.0 | 2.0 | 20.0 | 向右看 |
| 双人右侧 | 1.5 | 0.0 | 2.0 | -20.0 | 向左看 |
| 远景后方 | 0.0 | 0.0 | -5.0 | 0.0 | 背景角色 |

### 调试技巧

1. **可视化位置**：修改 x、z 值时，以 0.5 米为步长调整
2. **旋转角度**：以 15 度为步长调整 rotation.y
3. **测试多角色**：先设置两个角色对称布局，再逐步调整
4. **参考现有脚本**：在 `gakumas-data/data/` 中搜索类似场景

## 相关命令

- [actorgroup](actorgroup) - 加载角色模型（必须在 `actorlayoutgroup` 之前）
- [actortween](actortween) - 角色位置/旋转的平滑补间动画
- [camerasetting](camerasetting) - 相机位置和角度（与角色布局配合使用）
- [actormotion](actormotion) - 角色动作（使用 `id` 参数引用）
- [actorfacialoverridemotion](actorfacialoverridemotion) - 面部表情（使用 `id` 参数引用）

## 相关资源

- [actorfacialoverridemotion](actorfacialoverridemotion) - 面部表情覆盖命令
- [actormotion 文档](actormotion) - 角色动作系统
- [ADV脚本命令总览](ADV命令总览) - 所有命令列表
