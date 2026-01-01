# actorgroup - 角色定义与模型加载命令

`actorgroup` 是 ADV 脚本中的**核心角色定义命令**，用于**定义角色ID并加载角色的3D模型资源**（包括身体、面部、发型）。这是使用任何角色相关命令的前提条件。

## 📖 命令格式

```
[actorgroup 
  actors=[actor 
    id=角色ID 
    body=身体模型 
    face=面部模型 
    hair=发型模型
  ]
]
```

## 🎯 核心概念

### 角色定义流程

`actorgroup` 是角色系统的**第一步**，必须按以下顺序执行：

1. **定义角色**：`actorgroup` - 定义ID并加载模型资源
2. **角色布局**：`actorlayoutgroup` - 让角色出现在场景中并设置位置
3. **角色控制**：`actormotion`、`actorfacialoverridemotion` 等 - 控制角色行为

```
[actorgroup actors=[actor id=fktn body=... face=... hair=...]]  ← 第一步：定义
[actorlayoutgroup layouts=[actorlayout id=fktn transform={...}]] ← 第二步：布局
[actormotion id=fktn motion=...]                                  ← 第三步：控制
```

### 命令职责

- ✅ **actorgroup 负责**：定义角色ID、加载3D模型资源
- ✅ **actorlayoutgroup 负责**：让角色出现、设置位置和朝向
- ✅ **其他命令负责**：控制角色的动作、表情、语音等

## 🧩 参数详解

### actors - 角色数组

包含一个或多个 `actor` 配置，每个配置定义一个角色。

#### 单个角色
```
actors=[actor id=fktn body=mdl_chr_fktn-casl-0000_body face=mdl_chr_fktn-base-0000_face hair=mdl_chr_fktn-base-0000_hair]
```

#### 多个角色
```
actors=[actor id=fktn ...] 
actors=[actor id=hski ...] 
actors=[actor id=ttmr ...]
```

### actor 子参数

#### id - 角色标识符

**作用**：为角色分配唯一的ID，用于后续所有命令引用

**命名规则**：
- 通常使用角色名字的缩写（`amao`、`fktn`、`hmsz` 等）
- 同一场景内必须唯一
- 区分大小写（建议使用小写）

**常见角色ID**：
| ID | 角色 | ID | 角色 |
|----|------|----|------|
| `amao` | 有村麻央 | `fktn` | 藤田琴音 |
| `hmsz` | 秦谷美铃 | `hrnm` | 姬崎莉波 |
| `ttmr` | 月村手毬 | `jsna` | 十王星南 |
| `hume` | 花海佑芽 | `hski` | 花海咲季 |
| `atbm` | 雨夜燕 | `kcna` | 仓本千奈 |
| `kllj` | 葛城莉莉娅 | `nasr` | 根绪亚纱里|
| `shro` | 筱泽广 | `ssmk` | 紫云清夏 |

#### body - 身体模型

**作用**：指定角色的身体3D模型

**命名格式**：`mdl_chr_{角色ID}-{服装类型}-{编号}_body`

**常见服装类型**：
- `schl` - 校服 (School uniform)
- `casl` - 便服 (Casual wear)
- `trng` - 训练服 (Training wear)
- `cstm` - 特殊服装 (Custom costume，特定活动/剧情服装)
- `base` - 基础模型

**重要说明**：所有模型都存储在游戏的 Unity asset 中，可以混搭使用（如A角色的face + B角色的body + C角色的hair）。

**示例**：
```
mdl_chr_fktn-casl-0000_body    # 藤田琴音 - 便服 - 编号0000
mdl_chr_hmsz-schl-0000_body    # 秦谷美铃 - 校服 - 编号0000
mdl_chr_hrnm-cstm-0094_body    # 姬崎莉波 - 定制服装 - 编号0094
```

#### face - 面部模型

**作用**：指定角色的面部3D模型

**命名格式**：`mdl_chr_{角色ID}-base-0000_face`

**特点**：
- 面部模型通常使用 `base-0000` 基础版本
- 较少有变体，大多数角色只有一个面部模型
- 面部表情通过 `actorfacialmotion` 和 `actorfacialoverridemotion` 动态控制

**示例**：
```
mdl_chr_fktn-base-0000_face    # 藤田琴音 - 基础面部
mdl_chr_hmsz-base-0000_face    # 秦谷美铃 - 基础面部
mdl_chr_hrnm-base-0000_face    # 姬崎莉波 - 基础面部
```

#### hair - 发型模型

**作用**：指定角色的发型3D模型

**命名格式**：`mdl_chr_{角色ID}-{发型类型}-{编号}_hair`

**常见发型类型**：
- `base` - 基础发型（默认）
- `cstm` - 特殊发型（特定编号的造型）

**示例**：
```
mdl_chr_fktn-base-0000_hair    # 藤田琴音 - 基础发型
mdl_chr_hrnm-base-0000_hair    # 姬崎莉波 - 基础发型
mdl_chr_hrnm-cstm-0094_hair    # 姬崎莉波 - 特殊发型 0094
```

**混搭使用**：任何角色的发型都可以用在其他角色身上（如 `id=fktn` 但使用 `mdl_chr_hmsz-base-0000_hair`）。

## 💡 使用示例

### 示例 1: 单角色场景

```
[backgroundgroup backgrounds=[background id=p src=env_3d_adv_classroom-00-00-noon]]
[actorgroup 
  actors=[actor 
    id=fktn 
    body=mdl_chr_fktn-casl-0000_body 
    face=mdl_chr_fktn-base-0000_face 
    hair=mdl_chr_fktn-base-0000_hair
  ]
]
[actorlayoutgroup layouts=[actorlayout id=fktn transform=\{...\}]]
[message text=最喜欢你了！！！！ name=琴音 ...]
```

**效果**：定义藤田琴音（便服），加载其3D模型，然后可以使用 `fktn` ID 控制该角色。

### 示例 2: 多角色场景

```
[actorgroup 
  actors=[actor 
    id=fktn 
    body=mdl_chr_fktn-casl-0000_body 
    face=mdl_chr_fktn-base-0000_face 
    hair=mdl_chr_fktn-base-0000_hair
  ] 
  actors=[actor 
    id=hski 
    body=mdl_chr_hski-schl-0000_body 
    face=mdl_chr_hski-base-0000_face 
    hair=mdl_chr_hski-base-0000_hair
  ] 
  actors=[actor 
    id=ttmr 
    body=mdl_chr_ttmr-casl-0000_body 
    face=mdl_chr_ttmr-base-0000_face 
    hair=mdl_chr_ttmr-base-0000_hair
  ]
]

[actorlayoutgroup layouts=[actorlayout id=fktn transform=\{...\}]]
[actorlayoutgroup layouts=[actorlayout id=hski transform=\{...\}]]
[actorlayoutgroup layouts=[actorlayout id=ttmr transform=\{...\}]]

[message text=大家好！ name=琴音 ...]
[voice actorId=fktn ...]
```

**效果**：定义三个角色（琴音、咲季、手毬），各自有不同的服装，可以独立控制。

### 示例 3: 特殊服装与模型混搭

```
# 使用特殊服装（同一角色的不同部件）
[actorgroup 
  actors=[actor 
    id=hrnm 
    body=mdl_chr_hrnm-cstm-0094_body 
    face=mdl_chr_hrnm-base-0000_face 
    hair=mdl_chr_hrnm-cstm-0094_hair
  ]
]

# 模型混搭（不同角色的部件组合）
[actorgroup 
  actors=[actor 
    id=custom1 
    body=mdl_chr_fktn-casl-0000_body    # 琴音的身体
    face=mdl_chr_hmsz-base-0000_face    # 美铃的面部
    hair=mdl_chr_hrnm-base-0000_hair    # 莉波的发型
  ]
]
```

**效果**：
- 第一个：姬崎莉波使用编号0094的特殊服装和发型
- 第二个：混搭不同角色的模型部件创建自定义角色（游戏支持此功能）

### 示例 4: 训练服场景

```
[actorgroup 
  actors=[actor 
    id=hski 
    body=mdl_chr_hski-trng-0000_body 
    face=mdl_chr_hski-base-0000_face 
    hair=mdl_chr_hski-base-0000_hair
  ] 
  actors=[actor 
    id=hume 
    body=mdl_chr_hume-trng-0000_body 
    face=mdl_chr_hume-base-0000_face 
    hair=mdl_chr_hume-base-0000_hair
  ]
]
```

**效果**：咲季和佑芽穿着训练服（可能在训练场景中使用）。

## 🎨 实战技巧

### 1. 快速更换服装

只需修改 `body` 参数和对应的 `hair` 参数（如果特殊发型）：

```txt
原始（便服）:
body=mdl_chr_fktn-casl-0000_body

修改为校服:
body=mdl_chr_fktn-schl-0000_body
```

### 1.5. 模型混搭创意

游戏支持混搭不同角色的 body、face、hair，可以创造独特效果：

```
# 创建混搭角色
[actorgroup 
  actors=[actor 
    id=mix1 
    body=mdl_chr_amao-schl-0000_body    # 使用麻央的身体
    face=mdl_chr_fktn-base-0000_face    # 使用琴音的面部
    hair=mdl_chr_ttmr-base-0000_hair    # 使用手毬的发型
  ]
]
```

**注意**：虽然技术上可行，但混搭可能产生视觉不协调，建议在测试模式下使用。

### 2. 多角色场景管理

按角色在场景中出现的顺序定义，便于后续布局：

```
[actorgroup 
  actors=[actor id=主角 ...]    # 第一个出场
  actors=[actor id=配角1 ...]   # 第二个出场
  actors=[actor id=配角2 ...]   # 第三个出场
]
```

### 3. 验证模型名称

模型名称必须精确匹配游戏资源，可以通过以下方式验证：
- 查看 `database/列表.txt` 中的模型列表
- 使用 Database API 查询可用模型
- 参考其他 ADV 脚本中的用法

### 4. 角色ID复用

同一角色ID在整个脚本中保持一致，即使在不同时间点：

```
# 开场
[actorgroup actors=[actor id=fktn ...]]
[actorlayoutgroup layouts=[actorlayout id=fktn ...]]

# 中间对话
[message name=琴音 ...]  # 自动关联到 fktn

# 后续动作
[actormotion id=fktn ...]  # 使用同一 ID
```

## ⚠️ 注意事项

1. **定义顺序**：`actorgroup` 必须在任何使用该角色的命令之前定义
2. **ID唯一性**：同一场景中不能有重复的角色ID
3. **模型匹配**：body、face、hair 必须属于同一角色（角色ID匹配）
4. **资源存在性**：模型名称必须在游戏资源中存在，否则角色无法显示
5. **大小写敏感**：ID和模型名称区分大小写
6. **不可省略参数**：body、face、hair 三个参数都必须提供
7. **角色不显示**：定义了 `actorgroup` 但未使用 `actorlayoutgroup` 的角色不会出现在场景中

## 🔗 相关命令

**前置命令**：
- `[backgroundgroup]` - 背景场景（通常在 actorgroup 之前）

**后续命令**（按使用顺序）：
- `[actorlayoutgroup]` - 让角色出现并设置位置 ⭐ **必须**
- `[actormotion]` - 控制角色动作
- `[actorfacialmotion]` - 控制面部表情动画
- `[actorfacialoverridemotion]` - 覆盖面部表情
- `[actortween]` - 角色补间动画（移动）
- `[actoradditivemotion]` - 角色叠加动画
- `[actordisabletalk]` - 禁用对话动画
- `[actoreyeblink]` - 眨眼动画
- `[message]` - 对话文本（引用角色名称）
- `[voice]` - 语音播放（使用 actorId）

## 📚 相关资源

- [actorlayoutgroup](actorlayoutgroup) - 角色布局与定位
- [actorfacialoverridemotion](actorfacialoverridemotion) - 面部表情覆盖
- [Database API](Database-API) - 查询可用模型资源
- [ADV命令总览](ADV命令总览) - 所有命令列表

## 💡 模型命名规范总结

| 组件 | 格式 | 示例 |
|------|------|------|
| 身体 | `mdl_chr_{id}-{type}-{num}_body` | `mdl_chr_fktn-casl-0000_body` |
| 面部 | `mdl_chr_{id}-base-0000_face` | `mdl_chr_fktn-base-0000_face` |
| 发型 | `mdl_chr_{id}-{type}-{num}_hair` | `mdl_chr_fktn-base-0000_hair` |

**服装类型缩写**：
- `schl` = 校服
- `casl` = 便服
- `trng` = 训练服
- `cstm` = 特殊服装（特定编号）
- `base` = 基础/默认

**混搭支持**：所有模型资源都存储在 Unity asset 中，body、face、hair 可以跨角色混搭使用。

## 🔍 调试技巧

### 问题：角色未显示

**可能原因**：
1. ❌ 未定义 `actorlayoutgroup`（只定义了 actorgroup）
2. ❌ 模型名称拼写错误
3. ❌ 模型资源不存在于游戏文件中
4. ❌ ID在后续命令中使用错误

**解决方案**：
```
# 确保流程完整
[actorgroup actors=[actor id=fktn ...]]          # ✅ 定义
[actorlayoutgroup layouts=[actorlayout id=fktn ...]] # ✅ 布局
[actormotion id=fktn ...]                        # ✅ 控制
```

### 问题：角色ID冲突

**错误示例**：
```
[actorgroup actors=[actor id=char1 ...] actors=[actor id=char1 ...]]  # ❌ 重复ID
```

**正确示例**：
```
[actorgroup actors=[actor id=char1 ...] actors=[actor id=char2 ...]]  # ✅ 唯一ID
```
