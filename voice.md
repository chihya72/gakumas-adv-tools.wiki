# voice - 语音播放命令

`voice` 命令用于在 ADV 脚本中播放角色语音，通常与对话文本和角色表情同步使用。

## 语法结构

```
[voice voice=音频文件名 actorId=角色ID channel=声道编号 clip=\{时间轴配置\}]
```

## 参数详解

### voice - 音频文件名

指定要播放的语音音频文件名称。

**命名规则**：
- 格式：`sud_vo_adv_{剧情ID}_{角色缩写}-{编号}`
- 示例：`sud_vo_adv_cidol-amao-3-000_01_amao-001`
  - `sud_vo_adv_` - 固定前缀
  - `cidol-amao-3-000_01` - 剧情场景标识
  - `amao-001` - 角色麻央的第1句语音

**注意**：音频文件需要提前在游戏资源中准备好，文件名必须完全匹配。

### actorId - 角色标识符

指定播放语音的角色。该 ID 必须是通过 `actorgroup` 命令已经定义的角色。

**工作流程**：
1. 使用 `[actorgroup]` 命令定义角色 ID 并加载 3D 模型
2. 使用 `[actorlayoutgroup]` 命令让角色出现在场景中
3. 在 `message` 命令中指定对话文本
4. 使用 `voice` 命令播放该角色的语音

**常见角色 ID**：
- `amao` - 有村麻央
- `fktn` - 藤田琴音
- `hmsz` - 秦谷美铃
- `hrnm` - 姬崎莉波
- 等等...（具体 ID 在 `actorgroup` 中定义）

### channel - 声道编号

指定语音播放的声道，用于控制多个角色同时说话时的音频混合。

**取值**：
- `1` - 默认声道，最常用
- `2+` - 其他声道（用于多角色对话场景）

**注意**：大多数情况下使用 `channel=1` 即可。

### clip - 时间轴配置

控制语音播放的时间和同步。**所有带时间轴的命令都使用统一的 Clip 格式。**

> 📖 **详细文档**：[Clip 时间轴格式](Clip时间轴格式) - 包含完整的属性说明、使用模式和实现示例

**关键参数**：
- `_startTime` - 语音开始播放的时间点（秒）
- `_duration` - 语音持续时间（秒）
- `_timeScale` - 播放速度（1.0 = 正常速度）

## 💡 使用示例

### 示例 1: 基本语音播放

```
[actorgroup actors=[actor id=amao character=cidol-amao model=3d-model-cidol-amao-3-000]]
[actorlayoutgroup actors=[actorlayout id=amao ...]]
[message text=你好，我是有村麻央。 actorId=amao]
[voice voice=sud_vo_adv_cidol-amao-3-000_01_amao-001 actorId=amao channel=1 clip=\{"_startTime":5.0,"_duration":3.5,...\}]
```

**效果**：在第 5 秒开始播放麻央的语音，持续 3.5 秒，与对话文本同步显示。

### 示例 2: 连续对话

```
[message text=大家好！ actorId=amao]
[voice voice=sud_vo_adv_cidol-amao-3-000_01_amao-001 actorId=amao channel=1 clip=\{"_startTime":0.0,"_duration":2.0,...\}]

[message text=你好呀~ actorId=fktn]
[voice voice=sud_vo_adv_cidol-fktn-3-000_01_fktn-001 actorId=fktn channel=1 clip=\{"_startTime":2.5,"_duration":1.5,...\}]
```

**效果**：两个角色依次说话，语音和文本分别同步。

### 示例 3: 完整的语音+表情+动作组合

```
[actormotion id=amao motion=Talk clip=\{...\}]
[actorfacialmotion id=amao facial=Smile clip=\{...\}]
[message text=今天天气真好！ actorId=amao]
[voice voice=sud_vo_adv_cidol-amao-3-000_01_amao-005 actorId=amao channel=1 clip=\{"_startTime":10.0,"_duration":3.0,...\}]
```

**效果**：角色在说话的同时做出说话动作和微笑表情，语音、文本、动作、表情完美同步。

## 实战技巧

### 1. 语音与文本同步

确保 `voice` 命令的 `_startTime` 与 `message` 命令的显示时间一致：

```
[message text=... actorId=amao]
[voice voice=... actorId=amao channel=1 clip=\{"_startTime":5.0,...\}]
```

### 2. 计算持续时间

`_duration` 应该等于音频文件的实际长度，可以通过以下方式获取：
- 使用音频编辑软件查看文件时长
- 在游戏中实际测试并调整
- 参考 Database API 返回的音频信息（如果可用）

### 3. 避免语音重叠

当多个角色对话时，确保每个语音的时间区间不重叠：

```
[voice voice=amao-001 actorId=amao channel=1 clip=\{"_startTime":0.0,"_duration":3.0,...\}]
[voice voice=fktn-001 actorId=fktn channel=1 clip=\{"_startTime":3.5,"_duration":2.0,...\}]
```

留出 0.5 秒的间隔，让对话更自然。

### 4. 使用 Editor2 编辑

在 Editor2 命令编辑器中：
1. 选择 `voice` 命令卡片
2. 从角色 ID 下拉列表中选择角色
3. 从语音列表中选择对应的音频文件（支持 Database API 自动加载）
4. 设置声道（通常为 1）
5. 单独编辑 clip 时间轴参数

## 注意事项

1. **角色必须存在**：在使用 `voice` 命令之前，必须先通过 `actorgroup` 定义角色
2. **音频文件命名**：文件名必须与游戏资源中的音频文件完全匹配，包括大小写
3. **时间同步**：语音的 `_startTime` 应与 `message`、`actormotion` 等命令协调
4. **声道管理**：通常使用 `channel=1`，特殊场景（如多人同时说话）才使用其他声道
5. **Duration 准确性**：`_duration` 应该等于实际音频文件的长度，否则可能导致对话文本提前或延迟消失
6. **Database API**：使用 Editor2 时，可以通过 Database API 自动加载可用的语音文件列表
7. **actorId 参数**：注意是 `actorId` 不是 `id`，这与某些其他命令（如 `actormotion`）使用 `id` 参数不同

## 相关命令

- [actorgroup](actorgroup) - 定义角色 ID 并加载模型（必须在使用语音命令之前）
- [actorlayoutgroup](actorlayoutgroup) - 让角色出现在场景中
- [message](message) - 显示对话文本（通常与语音配合）
- [actormotion](actormotion) - 角色动作控制（说话动作）
- [actorfacialmotion](actorfacialmotion) - 面部表情动画（配合语音的表情）
- [actorfacialoverridemotion](actorfacialoverridemotion) - 面部表情覆盖（精确控制表情）

## 相关资源

- [Database API](Database-API) - 音频资源 API 接口说明
- [Clip 时间轴格式](Clip时间轴格式) - 时间轴参数详解
- [Editor2 README](Editor2-README) - 命令编辑器使用指南
