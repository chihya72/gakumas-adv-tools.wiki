# actorfacialmotion - 角色表情动画命令

`actorfacialmotion` 是 ADV 脚本中的**面部表情控制命令**，用于**播放角色的面部表情动画**（如微笑、生气、困扰等）。该命令控制角色的面部表情，与身体动作系统独立运作。

## 语法结构

```
[actorfacialmotion id=角色ID motion=表情名称 transition=过渡时间 clip=\{时间轴配置\}]
```

## 核心概念

### 表情系统职责

ADV 中的角色动画系统分为两个独立部分：

- **actormotion**：控制**身体动作**（肢体、姿势、动作序列）
- **actorfacialmotion**：控制**面部表情动画**（眼睛、嘴巴、眉毛等整体表情）
- **actorfacialoverridemotion**：控制**精细表情覆盖**（单独控制特定部位，如腮红、特殊表情细节）

三者可以**独立控制**，互不影响：
```
[actormotion id=fktn motion=mot_all_chr_cmmn_talk-015_pose]                 ← 身体做说话动作
[actorfacialmotion id=fktn motion=mot_all_chr_cmmn_facial-all-egao1_in]    ← 脸部微笑表情
[actorfacialoverridemotion id=fktn setting=\{...\}]                         ← 添加腮红等细节
```

### 表情与动作的关系

**actorfacialmotion vs actorfacialoverridemotion**：

- **actorfacialmotion**：播放**预设的完整表情动画**（如笑容、生气、害羞等）
- **actorfacialoverridemotion**：**精细调整或覆盖**表情的某些部分（如只改变眼睛、添加腮红、汗滴等）

**推荐使用模式**：
1. 使用 `actorfacialmotion` 设置基础表情
2. 使用 `actorfacialoverridemotion` 添加特殊细节（可选）

### 表情资源命名规则

面部表情资源存储在 Unity Asset 中，命名格式：

```
mot_all_chr_{角色ID或cmmn}_facial-all-{表情类型}_in
```

**通用表情（cmmn）**：
- `mot_all_chr_cmmn_facial-all-{表情}_in` - 所有角色可用的通用表情

**角色专属表情**：
- `mot_all_chr_{角色ID}_facial-all-default_in` - 角色的默认表情

**常见表情类型**：
- `default` - 默认表情
- `egao1` / `egao2` - 微笑1 / 微笑2
- `ikari1` / `ikari2` - 生气1 / 生气2
- `yowaki1` - 软弱/困扰
- `komari1` - 困扰1
- `normal1` - 普通表情1
- `kyoto1` - 惊讶1
- `tere` - 害羞
- `jiai1` - 慈爱1

**组合表情**：
- `yowaki1-egao1` - 软弱+微笑
- `ikari1-egao1` - 生气+微笑
- `tere-yowaki1-egao1` - 害羞+软弱+微笑
- `jiai1-egao2` - 慈爱+微笑2
- `kyoto1-ikari1` - 惊讶+生气

## 参数详解

### id - 角色标识符

**作用**：指定要控制表情的角色ID

**要求**：
- 必须是已通过 `actorgroup` 定义的角色ID
- 必须已通过 `actorlayoutgroup` 让角色出现在场景中

**常见角色ID**：`amao`、`fktn`、`hmsz`、`hrnm`、`ttmr`、`jsna`、`hume`、`hski`、`atbm`、`kcna`、`shro` 等

### motion - 表情名称

**作用**：指定要播放的表情动画资源名称

**格式**：Unity 表情资源路径，格式为 `mot_all_chr_{角色ID或cmmn}_facial-all-{表情类型}_in`

**常用表情**：

#### 通用表情（所有角色）
- `mot_all_chr_cmmn_facial-all-egao1_in` - 标准微笑
- `mot_all_chr_cmmn_facial-all-ikari1-egao1_in` - 生气+微笑（嗔怒）
- `mot_all_chr_cmmn_facial-all-yowaki1-egao1_in` - 困扰+微笑（苦笑）
- `mot_all_chr_cmmn_facial-all-normal1-egao1_in` - 普通+微笑
- `mot_all_chr_cmmn_facial-all-ikari1-ikari2_in` - 生气强化
- `mot_all_chr_cmmn_facial-all-kyoto1-ikari1_in` - 惊讶+生气
- `mot_all_chr_cmmn_facial-all-komari1-ikari1_in` - 困扰+生气
- `mot_all_chr_cmmn_facial-all-tere-yowaki1-egao1_in` - 害羞+困扰+微笑
- `mot_all_chr_cmmn_facial-all-jiai1-egao2_in` - 慈爱+微笑2

#### 角色专属默认表情
- `mot_all_chr_amao_facial-all-default_in` - 有村麻央默认表情
- `mot_all_chr_fktn_facial-all-default_in` - 藤田琴音默认表情
- `mot_all_chr_shro_facial-all-default_in` - 筱泽广默认表情

> 💡 **提示**：可以通过编辑器的下拉选择器浏览所有可用表情，或查看[表情 Index 参考表](表情-Index-参考表)了解更多表情索引。

### transition - 过渡时间（可选）

**作用**：控制从当前表情过渡到新表情的时间

**单位**：秒（s）

**常用值**：
- `0` 或省略 - 瞬间切换表情，无过渡
- `0.22` - 快速过渡（适合快速反应）
- `0.25` - 标准快速过渡
- `0.7` - 较慢的平滑过渡

**效果对比**：
- 无过渡（`transition=0`）：表情立即切换，适合惊讶、突然情绪
- 有过渡（`transition=0.22`）：表情平滑变化，更自然流畅

**使用建议**：
- **场景初始化**：`transition=0`（瞬间设置表情）
- **情绪快速变化**：`transition=0.22`（惊讶、生气、害羞）
- **情绪缓慢变化**：省略参数或使用默认值

### clip - 时间轴配置

控制表情播放的时间和时长。**所有带时间轴的命令都使用统一的 Clip 格式。**

> 📖 **详细文档**：[Clip 时间轴格式](Clip时间轴格式) - 包含完整的属性说明、使用模式和实现示例

**关键参数**：
- `_startTime` - 表情开始播放的时间点（秒）
- `_duration` - 表情持续时间（秒，通常为 `0.0333333351` 表示瞬间切换）
- `_timeScale` - 播放速度（通常为 `1.0`）

**典型 clip 结构**：
```json
{
  "_startTime": 0.0,
  "_duration": 0.0333333351,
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

### 示例 1: 基础微笑表情

```
[actorfacialmotion id=amao motion=mot_all_chr_amao_facial-all-default_in transition=0 clip=\{"_startTime":0.0,"_duration":0.0333333351,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixOutEaseType":1,"_timeScale":1.0\}]
```

**效果**：有村麻央瞬间切换到默认表情

**用途**：场景初始化，设置角色初始表情

### 示例 2: 快速切换到生气表情

```
[actorfacialmotion id=amao motion=mot_all_chr_cmmn_facial-all-kyoto1-ikari1_in transition=0 clip=\{"_startTime":51.6071565782,"_duration":0.0333333351,"_clipIn":0.0,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixInCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_mixOutEaseType":1,"_mixOutCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_timeScale":1.0\}]
```

**效果**：有村麻央在51.60秒时瞬间切换到"惊讶+生气"表情

**用途**：表现角色突然的情绪变化

### 示例 3: 平滑过渡到害羞微笑

```
[actorfacialmotion id=shro motion=mot_all_chr_cmmn_facial-all-yowaki1-egao1_in transition=0.22 clip=\{"_startTime":48.5659956503,"_duration":0.0333333351,"_clipIn":0.0,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixInCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_mixOutEaseType":1,"_mixOutCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_timeScale":1.0\}]
```

**效果**：筱泽广在48.57秒时以0.22秒的过渡时间切换到"困扰+微笑"（苦笑）表情

**用途**：表现角色渐进的情绪变化，更自然流畅

### 示例 4: 表情与动作组合

```
[actormotion id=fktn motion=mot_all_chr_cmmn_talk-005_in transition=0.7 clip=\{"_startTime":73.6869289846,"_duration":1.4666666985,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixOutEaseType":1,"_timeScale":1.0\}]
[actorfacialmotion id=fktn motion=mot_all_chr_cmmn_facial-all-jiai1-egao2_in clip=\{"_startTime":73.6869289846,"_duration":0.0333333351,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixOutEaseType":1,"_timeScale":1.0\}]
```

**效果**：藤田琴音同时播放说话动作和"慈爱+微笑"表情

**用途**：展示表情系统和动作系统的独立性和组合使用

### 示例 5: 表情序列变化

```
[actorfacialmotion id=amao motion=mot_all_chr_cmmn_facial-all-komari1-ikari1_in transition=0.25 clip=\{"_startTime":168.6724126214,"_duration":0.3333333333,"_clipIn":0.0,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixInCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_mixOutEaseType":1,"_mixOutCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_timeScale":1.0\}]
[actorfacialmotion id=amao motion=mot_all_chr_cmmn_facial-all-kyoto1-ikari1_in clip=\{"_startTime":178.573838737,"_duration":0.0333333351,"_clipIn":0.0,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixInCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_mixOutEaseType":1,"_mixOutCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_timeScale":1.0\}]
```

**效果**：有村麻央的表情从"困扰+生气"过渡到"惊讶+生气"

**用途**：表现角色复杂的情绪变化过程

## 实战技巧

### 1. 选择合适的表情类型

根据对话内容和情绪选择表情：

**积极情绪**：
- 开心对话：`egao1`、`egao2`
- 温柔慈爱：`jiai1-egao2`
- 兴奋激动：`ikari1-egao1`（带有活力的笑容）

**消极情绪**：
- 困扰苦恼：`yowaki1`、`komari1`
- 生气不满：`ikari1`、`ikari1-ikari2`
- 苦笑无奈：`yowaki1-egao1`

**特殊情绪**：
- 惊讶意外：`kyoto1`、`kyoto1-ikari1`
- 害羞脸红：`tere-yowaki1-egao1`

### 2. 过渡时间的选择

根据情绪变化的性质选择 `transition` 值：

```txt
瞬间情绪（惊讶、震惊）:
transition=0

快速情绪变化:
transition=0.22

自然情绪变化:
transition=0.25

缓慢情绪变化:
省略参数（使用默认）
```

### 3. 表情与对话的同步

让表情变化与对话内容匹配：

```
[actorfacialmotion id=fktn motion=mot_all_chr_cmmn_facial-all-egao1_in ...]
[message text=真的太好了！ name=琴音 ...]

[actorfacialmotion id=fktn motion=mot_all_chr_cmmn_facial-all-yowaki1_in ...]
[message text=这个...有点困难... name=琴音 ...]
```

**技巧**：在关键对话前切换表情，增强情感表达。

### 4. 与精细表情覆盖组合

结合 `actorfacialoverridemotion` 添加额外细节：

```
[actorfacialmotion id=fktn motion=mot_all_chr_cmmn_facial-all-tere-yowaki1-egao1_in ...]
[actorfacialoverridemotion id=fktn setting=\{"decals":[...腮红设置...]\} ...]
```

**效果**：基础害羞表情 + 腮红细节 = 更强烈的害羞效果

### 5. 探索更多表情

**方法1**：使用编辑器的下拉选择器
- 编辑器会自动加载所有可用表情资源
- 可按类型筛选和预览

**方法2**：查看表情参考表
- [表情 Index 参考表](表情-Index-参考表)提供完整的表情索引列表

**方法3**：参考实际场景文件
- 查看 `gakumas-data/data/` 目录下的场景文件
- 搜索 `actorfacialmotion` 命令学习使用模式

**方法4**：使用 Database API
- 查询 `/api/resources?type=facial` 获取所有表情资源

## 注意事项

1. **前置要求**：使用 `actorfacialmotion` 前必须先定义角色（`actorgroup`）并让角色出现（`actorlayoutgroup`）

2. **ID 匹配**：`id` 参数必须与 `actorgroup` 中定义的角色ID完全一致

3. **表情独立性**：面部表情（`actorfacialmotion`）和身体动作（`actormotion`）独立控制，可以自由组合

4. **表情持续性**：表情切换后会持续保持，直到下一个 `actorfacialmotion` 命令改变它

5. **资源兼容性**：
   - 通用表情（`cmmn`）适用于所有角色
   - 角色专属表情（如 `amao_facial`）仅适用于特定角色

6. **过渡自然性**：首次设置表情时通常使用 `transition=0`，后续情绪变化时使用 `transition=0.22` 获得自然过渡

7. **duration 特性**：`clip._duration` 通常为 `0.0333333351`（约1帧），表情切换后会持续保持，不需要设置长时间

## 相关命令

- [actorgroup](actorgroup) - 定义角色ID并加载模型（前置要求）
- [actorlayoutgroup](actorlayoutgroup) - 让角色出现并设置位置（前置要求）
- [actormotion](actormotion) - 控制角色身体动作（配合使用）
- [actorfacialoverridemotion](actorfacialoverridemotion) - 精细控制面部表情细节（高级功能）
- [actoreyeblink](actoreyeblink) - 控制眨眼动画

## 相关资源

- [表情 Index 参考表](表情-Index-参考表) - 完整的表情索引列表
- [Clip 时间轴格式](Clip时间轴格式) - 时间轴系统详解
- [Database API](Database-API) - 查询可用表情资源
- 查看 `gakumas-data/data/` 目录中的实际场景文件了解更多使用示例

---

**最后更新**：2026年1月13日
