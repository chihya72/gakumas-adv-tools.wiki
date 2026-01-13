# bgmplay / bgmstop - BGM 音乐控制命令

`bgmplay` 和 `bgmstop` 命令用于在 ADV 脚本中控制背景音乐的播放和停止，是游戏氛围营造的重要组成部分。

## 语法结构

### bgmplay - 播放 BGM

```
[bgmplay bgm=音乐文件名 volume=音量 clip=\{时间轴配置\}]
```

### bgmstop - 停止 BGM

```
[bgmstop fadeTime=淡出时间 clip=\{时间轴配置\}]
```

---

## bgmplay 参数详解

### bgm - 音乐文件名（必填）

指定要播放的背景音乐文件名称。

**命名规则**：
- 格式：`sud_bgm_adv_{曲目名称}`
- 示例：`sud_bgm_adv_outside-001`
  - `sud_bgm_adv_` - 固定前缀
  - `outside-001` - 室外场景音乐01

**常见 BGM 类型**：
- `sud_bgm_adv_daily-001` / `sud_bgm_adv_daily-002` - 日常轻快音乐
- `sud_bgm_adv_outside-001` - 室外场景音乐
- `sud_bgm_adv_evening-001` - 傍晚/黄昏音乐
- `sud_bgm_adv_pretty-001` - 温馨/可爱氛围音乐
- `sud_bgm_adv_happy-001` - 欢快氛围音乐
- `sud_bgm_adv_panic-001` - 紧张/慌乱氛围音乐
- `sud_bgm_adv_{角色名}-001` - 角色专属主题曲（如 `sud_bgm_adv_shro-001`）

**注意**：BGM 文件需要提前在游戏资源中准备好，文件名必须完全匹配。

### volume - 音量（可选）

控制 BGM 播放的音量大小。

**取值范围**：`0.0` - `1.0`

**常用值**：
- `1.0` - 标准音量（默认值）
- `0.8` - 较低音量（对话场景中常用）
- `0.5` - 半音量
- `0.0` - 静音（但不停止）

**使用场景**：
- 正常场景使用默认值 `1.0`
- 重要对话时降低音量以突出语音
- 通过音量变化营造气氛转变

**省略时的行为**：如果不指定 `volume` 参数，默认为 `1.0`（标准音量）。

### clip - 时间轴配置

控制 BGM 开始播放的时间点。**所有带时间轴的命令都使用统一的 Clip 格式。**

> 📖 **详细文档**：[Clip 时间轴格式](Clip时间轴格式) - 包含完整的属性说明、使用模式和实现示例

**关键参数**：
- `_startTime` - BGM 开始播放的时间点（秒）
- `_duration` - 通常为 `0.0`（立即开始，持续播放）
- `_clipIn` - 音乐从哪个时间点开始播放（默认 `0.0` 从头开始）

**典型 clip 结构**：
```json
{
  "_startTime": 0.0,
  "_duration": 0.0,
  "_clipIn": 0.0,
  "_easeInDuration": 0.0,
  "_easeOutDuration": 0.0,
  "_blendInDuration": -1.0,
  "_blendOutDuration": -1.0,
  "_mixInEaseType": 1,
  "_mixInCurve": {...},
  "_mixOutEaseType": 1,
  "_mixOutCurve": {...},
  "_timeScale": 1.0
}
```

---

## bgmstop 参数详解

### fadeTime - 淡出时间（可选）

指定 BGM 停止时的淡出时间（秒）。

**取值范围**：`0.0` 及以上（通常 `0.0` - `3.0`）

**常用值**：
- `1.0` - 1秒淡出（**默认值**，最常用）
- `0.0` - 立即停止（无淡出）
- `2.0` - 2秒淡出（较缓慢）
- `3.0` - 3秒淡出（非常缓慢）

**使用场景**：
- 场景转换时使用 `1.0` 秒淡出实现平滑过渡
- 突发事件时使用 `0.0` 立即停止
- 情绪渐变时使用更长的淡出时间

**省略时的行为**：如果不指定 `fadeTime` 参数，默认为 `1.0` 秒淡出。

### clip - 时间轴配置

控制 BGM 停止的时间点和淡出效果。

> 📖 **详细文档**：[Clip 时间轴格式](Clip时间轴格式) - 包含完整的属性说明、使用模式和实现示例

**关键参数**：
- `_startTime` - BGM 开始停止的时间点（秒）
- `_duration` - 淡出持续时间（秒），**通常与 fadeTime 一致为 `1.0`**
- `_easeOutDuration` - 淡出缓动时间（秒），**通常也为 `1.0`**

**典型 clip 结构（淡出停止）**：
```json
{
  "_startTime": 187.5473347359,
  "_duration": 1.0,
  "_clipIn": 0.0,
  "_easeInDuration": 0.0,
  "_easeOutDuration": 1.0,
  "_blendInDuration": -1.0,
  "_blendOutDuration": -1.0,
  "_mixInEaseType": 1,
  "_mixInCurve": {...},
  "_mixOutEaseType": 1,
  "_mixOutCurve": {...},
  "_timeScale": 1.0
}
```

**重要提示**：在 `bgmstop` 中，clip 的以下参数通常需要保持一致：
- `fadeTime` 参数值
- `_duration` 值
- `_easeOutDuration` 值

这三个值通常都设置为 `1.0`，确保淡出效果的时间同步。

---

## 💡 使用示例

### 示例 1: 场景开始播放 BGM

```
[backgroundgroup backgrounds=[background id=outschool-mall-passage-00-noon src=env_2d_adv_outschool-mall-passage-00-noon]]
[actorgroup actors=[actor id=amao body=mdl_chr_amao-casl-0000_body face=mdl_chr_amao-base-0000_face hair=mdl_chr_amao-base-0000_hair]]
[bgmplay bgm=sud_bgm_adv_outside-001 clip=\{"_startTime":0.0,"_duration":0.0,"_clipIn":0.0,"_easeInDuration":0.0,"_easeOutDuration":0.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixInCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_mixOutEaseType":1,"_mixOutCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_timeScale":1.0\}]
[fade from=1 to=0 clip=\{"_startTime":0.0,"_duration":0.8,...\}]
```

**效果**：场景开始时立即播放室外场景的背景音乐，配合淡入效果让画面和音乐同时出现。

### 示例 2: 切换 BGM（停止旧的，播放新的）

```
[bgmstop fadeTime=1 clip=\{"_startTime":16.1940001907,"_duration":1.0,"_clipIn":0.0,"_easeInDuration":0.0,"_easeOutDuration":1.0,...\}]
[bgmplay bgm=sud_bgm_adv_evening-001 clip=\{"_startTime":16.1940001907,"_duration":0.0,"_easeInDuration":0.0,"_easeOutDuration":0.0,...\}]
```

**效果**：在同一时间点，旧 BGM 开始1秒淡出，新 BGM 立即开始播放，实现平滑的音乐过渡。

### 示例 3: 指定音量播放

```
[bgmplay bgm=sud_bgm_adv_daily-001 volume=1 clip=\{"_startTime":0.0,"_duration":0.0,...\}]
```

**效果**：以标准音量（1.0）播放日常场景音乐。

### 示例 4: 完全停止 BGM（配合淡出效果）

```
[bgmstop fadeTime=1 clip=\{"_startTime":335.123281965,"_duration":1.0,"_clipIn":0.0,"_easeInDuration":0.0,"_easeOutDuration":1.0,"_blendInDuration":-1.0,"_blendOutDuration":-1.0,"_mixInEaseType":1,"_mixInCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_mixOutEaseType":1,"_mixOutCurve":\{"serializedVersion":"2","m_Curve":[],"m_PreInfinity":2,"m_PostInfinity":2,"m_RotationOrder":4\},"_timeScale":1.0\}]
```

**效果**：BGM 在指定时间点开始1秒淡出，然后完全停止。注意 `fadeTime`、`_duration` 和 `_easeOutDuration` 都设置为 `1.0`。

### 示例 5: 立即停止 BGM（无淡出）

```
[bgmstop fadeTime=0 clip=\{"_startTime":50.0,"_duration":0.0,"_clipIn":0.0,"_easeInDuration":0.0,"_easeOutDuration":0.0,...\}]
```

**效果**：BGM 立即停止，无淡出效果。适用于突发事件或需要立即静音的场景。

### 示例 6: 从音乐中段开始播放

```
[bgmplay bgm=sud_bgm_adv_panic-001 volume=1 clip=\{"_startTime":61.685643633,"_duration":0.0,"_clipIn":0.0,...\}]
```

**效果**：从 61.685 秒时间点开始播放紧张氛围的 BGM，音乐从头开始（`_clipIn=0.0`）。

---

## 实战技巧

### 1. BGM 与场景氛围的匹配

**日常场景**：
```
[bgmplay bgm=sud_bgm_adv_daily-001 clip=\{...\}]
```

**紧张/冲突场景**：
```
[bgmplay bgm=sud_bgm_adv_panic-001 clip=\{...\}]
```

**温馨/感动场景**：
```
[bgmplay bgm=sud_bgm_adv_pretty-001 clip=\{...\}]
```

**角色专属场景**：
```
[bgmplay bgm=sud_bgm_adv_shro-001 clip=\{...\}]
```

### 2. 平滑的音乐过渡

要实现自然的音乐切换，应该让旧音乐淡出和新音乐开始在同一时间点：

```
[bgmstop fadeTime=1 clip=\{"_startTime":T,"_duration":1.0,"_easeOutDuration":1.0,...\}]
[bgmplay bgm=新BGM clip=\{"_startTime":T,"_duration":0.0,...\}]
```

其中 `T` 是同一个时间点。

### 3. 音量控制的艺术

在重要对话或特殊场景中，可以通过音量变化营造氛围：

**降低音量突出对话**：
```
[bgmplay bgm=sud_bgm_adv_daily-002 volume=0.6 clip=\{...\}]
[message text=重要的对白... actorId=...]
```

**恢复正常音量**：
```
[bgmplay bgm=sud_bgm_adv_daily-002 volume=1.0 clip=\{...\}]
```

### 4. 淡出时间的选择

**标准场景转换**（最常用）：
```
[bgmstop fadeTime=1 clip=\{"_duration":1.0,"_easeOutDuration":1.0,...\}]
```

**快速转换**（紧张场景）：
```
[bgmstop fadeTime=0.5 clip=\{"_duration":0.5,"_easeOutDuration":0.5,...\}]
```

**缓慢转换**（情感渐变）：
```
[bgmstop fadeTime=2.0 clip=\{"_duration":2.0,"_easeOutDuration":2.0,...\}]
```

**突发停止**（紧急事件）：
```
[bgmstop fadeTime=0 clip=\{"_duration":0.0,"_easeOutDuration":0.0,...\}]
```

---

## 常见问题

### Q1: bgmplay 和 bgmstop 可以同时执行吗？

**A**：可以。通常在切换 BGM 时，在同一时间点执行 `bgmstop`（停止旧 BGM）和 `bgmplay`（播放新 BGM），实现平滑过渡。

### Q2: fadeTime 参数的默认值是多少？

**A**：`fadeTime` 的默认值为 `1.0` 秒。这是最常用的淡出时间，既不会太突兀也不会太拖沓。

### Q3: bgmstop 的 clip 中哪些参数需要特别注意？

**A**：在 `bgmstop` 命令中，以下三个参数通常需要保持一致（通常都设为 `1.0`）：
- `fadeTime` 参数
- clip 中的 `_duration`
- clip 中的 `_easeOutDuration`

这样才能确保淡出效果的时间完全同步。

### Q4: 如何实现 BGM 循环播放？

**A**：`bgmplay` 命令播放的 BGM 会自动循环播放，直到执行 `bgmstop` 或播放新的 BGM。不需要额外的循环控制参数。

### Q5: volume 参数什么时候可以省略？

**A**：当你希望使用标准音量（1.0）时，可以省略 `volume` 参数。但为了代码清晰，建议明确写出 `volume=1`。

---

## 相关命令

- **[fade](fade)** - 屏幕淡入淡出控制
- **[voice](voice)** - 角色语音播放
- **[Clip时间轴格式](Clip时间轴格式)** - 时间轴参数详解

---

## 总结

- `bgmplay` 用于播放背景音乐，`bgmstop` 用于停止背景音乐
- `bgmplay` 的 `bgm` 参数必填，`volume` 参数可选（默认 1.0）
- `bgmstop` 的 `fadeTime` 参数可选（默认 1.0 秒）
- 切换 BGM 时在同一时间点执行 stop 和 play，实现平滑过渡
- **重要**：`bgmstop` 的 `fadeTime`、`_duration` 和 `_easeOutDuration` 通常都为 `1.0` 秒
- 通过音量控制和淡出时间选择可以营造不同的氛围效果
