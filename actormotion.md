# actormotion - 角色动作控制命令

`actormotion` 是 ADV 脚本中的**角色动作控制命令**，用于**播放角色的身体动作动画**（如说话、点头、鞠躬等）。该命令控制角色的肢体动作，与表情系统独立运作。

## 语法结构

```
[actormotion id=角色ID motion=动作名称 transition=过渡时间 clip=\{时间轴配置\}]
```

## 核心概念

### 动作系统职责

ADV 中的角色动画系统分为两个独立部分：

- **actormotion**：控制**身体动作**（肢体、姿势、动作序列）
- **actorfacialmotion / actorfacialoverridemotion**：控制**面部表情**（眼睛、嘴巴、眉毛等）

两者可以**独立控制**，互不影响：
```
[actormotion id=fktn motion=mot_all_chr_cmmn_talk-015_pose]          ← 身体做说话动作
[actorfacialmotion id=fktn motion=mot_all_chr_cmmn_facial-all-egao1] ← 同时脸部微笑
```

### 动作资源命名规则

角色动作资源存储在 Unity Asset 中，命名格式：

```
mot_all_chr_cmmn_{动作类型}-{编号}_{状态}
```

**常见动作类型**：
- `talk-XXX` - 说话动作（最常用）
- `ojigi-X-XXX` - 鞠躬动作
- `pose` / `in` / `out` - 动作状态（姿势保持 / 进入 / 退出）

**示例**：
- `mot_all_chr_cmmn_talk-015_pose` - 说话动作15的持续姿势
- `mot_all_chr_cmmn_talk-013_in` - 说话动作13的进入动作
- `mot_all_chr_cmmn_ojigi-b-001_in` - B类鞠躬动作1的进入动作

## 参数详解

### id - 角色标识符

**作用**：指定要控制动作的角色ID

**要求**：
- 必须是已通过 `actorgroup` 定义的角色ID
- 必须已通过 `actorlayoutgroup` 让角色出现在场景中

**常见角色ID**：`amao`、`fktn`、`hmsz`、`hrnm`、`ttmr`、`jsna`、`hume`、`hski`、`atbm`、`kcna` 等

### motion - 动作名称

**作用**：指定要播放的动作资源名称

**格式**：Unity 动作资源路径，格式为 `mot_all_chr_cmmn_{动作类型}-{编号}_{状态}`

**常用动作**：
- `mot_all_chr_cmmn_talk-015_pose` - 标准说话姿势
- `mot_all_chr_cmmn_talk-013_in` - 说话动作13（进入）
- `mot_all_chr_cmmn_talk-005_in` - 说话动作5（进入）
- `mot_all_chr_cmmn_ojigi-b-001_in` - 鞠躬动作

> 💡 **提示**：可以通过编辑器的下拉选择器浏览所有可用动作，或查看实际场景文件获取更多动作名称。

### transition - 过渡时间（可选）

**作用**：控制从当前动作过渡到新动作的时间

**单位**：秒（s）

**常用值**：
- `0` 或省略 - 瞬间切换，无过渡
- `0.7` - 标准平滑过渡（最常用）
- `0.3` - 快速过渡
- `1.0` - 缓慢过渡

**效果对比**：
- 无过渡（`transition=0`）：动作立即切换，可能显得生硬
- 有过渡（`transition=0.7`）：动作平滑混合，更自然流畅

### clip - 时间轴配置

控制动作播放的时间和时长。**所有带时间轴的命令都使用统一的 Clip 格式。**

> 📖 **详细文档**：[Clip 时间轴格式](Clip时间轴格式) - 包含完整的属性说明、使用模式和实现示例

**关键参数**：
- `_startTime` - 动作开始播放的时间点（秒）
- `_duration` - 动作持续时间（秒）
- `_timeScale` - 播放速度（通常为 `1.0`）

**示例**：
```json
{
  "_startTime": 5.033333,
  "_duration": 2.3000001907,
  "_easeInDuration": 0.0,
  "_easeOutDuration": 0.0,
  "_blendInDuration": -1.0,
  "_blendOutDuration": -1.0,
  "_mixInEaseType": 1,
  "_mixOutEaseType": 1,
  "_timeScale": 1.0
}
```

## 💡 使用示例

### 示例 1: 基础说话动作

```
[actormotion id=amao motion=mot_all_chr_cmmn_talk-015_pose clip=\{"_startTime":0.0,"_duration":0.0333333351,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixOutEaseType":1,"_timeScale":1.0\}]
```

**效果**：有村麻央做说话动作15的姿势

**用途**：对话场景中的基础动作

### 示例 2: 平滑过渡的说话动作

```
[actormotion id=amao motion=mot_all_chr_cmmn_talk-013_in transition=0.7 clip=\{"_startTime":5.0333333333,"_duration":2.3000001907,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixOutEaseType":1,"_timeScale":1.0\}]
```

**效果**：有村麻央在5.03秒时开始以0.7秒的过渡时间切换到说话动作13，持续2.3秒

**用途**：需要自然流畅动作切换的场景

### 示例 3: 鞠躬动作

```
[actormotion id=fktn motion=mot_all_chr_cmmn_ojigi-b-001_in transition=0.7 clip=\{"_startTime":2.6330797672,"_duration":2.9289202328,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixOutEaseType":1,"_timeScale":1.0\}]
```

**效果**：藤田琴音在2.63秒时开始鞠躬动作，持续2.93秒，使用0.7秒过渡

**用途**：礼貌场景、道歉场景、正式场合

### 示例 4: 动作与表情组合

```
[actormotion id=fktn motion=mot_all_chr_cmmn_talk-005_in transition=0.7 clip=\{"_startTime":73.6869289846,"_duration":1.4666666985,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixOutEaseType":1,"_timeScale":1.0\}]
[actorfacialmotion id=fktn motion=mot_all_chr_cmmn_facial-all-jiai1-egao2_in clip=\{"_startTime":73.6869289846,"_duration":0.0333333351,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixOutEaseType":1,"_timeScale":1.0\}]
```

**效果**：藤田琴音同时播放说话动作5和慈爱微笑表情

**用途**：展示动作系统和表情系统的独立性和组合使用

### 示例 5: 瞬时切换动作

```
[actormotion id=shro motion=mot_all_chr_cmmn_talk-015_pose transition=0 clip=\{"_startTime":0.0,"_duration":0.0333333351,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixOutEaseType":1,"_timeScale":1.0\}]
```

**效果**：筱泽广瞬间切换到说话姿势，无过渡时间

**用途**：场景初始化或需要立即切换动作的情况

## 实战技巧

### 1. 选择合适的过渡时间

根据场景节奏调整 `transition` 值：

```txt
快节奏场景（战斗、紧张）:
transition=0.3

正常对话场景:
transition=0.7

缓慢、情感场景:
transition=1.0

场景初始化:
transition=0 （或省略）
```

### 2. 动作状态的选择

理解 `_in`、`_pose`、`_out` 的区别：

- **_in**：动作的进入阶段（有动态变化）
- **_pose**：动作的保持姿势（静态或循环）
- **_out**：动作的退出阶段（返回默认姿势）

**推荐使用模式**：
- 长对话：使用 `_in` 动作，持续时间覆盖对话
- 短对话/初始化：使用 `_pose` 姿势
- 动作序列：`_in` → `_pose` → `_out`

### 3. 动作与对话的时间同步

让动作与对话同时开始，增强表现力：

```
[actormotion id=fktn motion=mot_all_chr_cmmn_talk-013_in transition=0.7 clip=\{"_startTime":5.033333,...\}]
[message text=欢迎回来～ name=琴音 ...]
```

**技巧**：在重要对话前切换动作，使角色更生动。

### 4. 探索更多动作

**方法1**：使用编辑器的下拉选择器
- 编辑器会自动加载所有可用动作资源
- 可按类型筛选和预览

**方法2**：参考实际场景文件
- 查看 `gakumas-data/data/` 目录下的场景文件
- 搜索 `actormotion` 命令学习使用模式

**方法3**：使用 Database API
- 查询 `/api/resources?type=character` 获取所有动作资源

## 注意事项

1. **前置要求**：使用 `actormotion` 前必须先定义角色（`actorgroup`）并让角色出现（`actorlayoutgroup`）

2. **ID 匹配**：`id` 参数必须与 `actorgroup` 中定义的角色ID完全一致

3. **动作独立性**：身体动作（`actormotion`）和面部表情（`actorfacialmotion`）独立控制，可以同时播放不同的动作和表情

4. **过渡时间**：首次设置动作时通常使用 `transition=0`，后续切换时使用 `transition=0.7` 获得平滑过渡

5. **资源存在性**：确保 `motion` 参数指定的动作资源存在于游戏资源中，否则动作不会播放

6. **时间轴精确性**：`clip` 中的 `_startTime` 和 `_duration` 需要精确计算，确保动作与对话、音效等其他元素同步

## 相关命令

- [actorgroup](actorgroup) - 定义角色ID并加载模型（前置要求）
- [actorlayoutgroup](actorlayoutgroup) - 让角色出现并设置位置（前置要求）
- [actorfacialmotion](actorfacialmotion) - 控制角色面部表情（配合使用）
- [actorfacialoverridemotion](actorfacialoverridemotion) - 精细控制面部表情
- [actortween](actortween) - 角色补间动画（位置移动）
- [actoradditivemotion](actoradditivemotion) - 叠加动画效果

## 相关资源

- [Clip 时间轴格式](Clip时间轴格式) - 时间轴系统详解
- [Database API](Database-API) - 查询可用动作资源
- 查看 `gakumas-data/data/` 目录中的实际场景文件了解更多使用示例

---

**最后更新**：2026年1月13日
