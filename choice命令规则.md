# Choice命令规则

## 基本结构

Choice（选择分支）系统由三个核心命令组成：

```
[choicegroup] → 定义选项
[branchgroup] → 定义分支组
[branch]      → 定义单个分支
```

## 完整示例

```
[choicegroup choices=[choice text=A.去找麻央] choices=[choice text=B.去学校] choices=[choice text=C.去音乐会] clip={...}]
[branchgroup type=Choice groupLength=3]
[branch groupLength=2]
    [bgmplay bgm=sud_bgm_adv_amao-001 ...]
    [message text=... name=女子生徒 ...]
[branch groupLength=2]
    [bgmplay bgm=sud_bgm_adv_amao-001 ...]
    [message text=... name=女子生徒 ...]
[branch groupLength=3]
    [bgmplay bgm=sud_bgm_adv_amao-001 ...]
    [narration text=无法选择该选项 ...]
    [message text=... name=女子生徒 ...]
[transition ...]  ← 所有分支结束后的共同时间轴
```

## 关键规则

### 1. choicegroup - 选项定义

- **作用**：展示给玩家的选项列表
- **参数**：
  - `choices=[choice text=选项文本]`：可重复多次定义多个选项
  - `clip={...}`：时间轴参数（必需）

### 2. branchgroup - 分支组容器

- **作用**：标记分支结构的开始
- **参数**：
  - `type=Choice`：固定值，表示这是一个选择分支
  - `groupLength=N`：包含的branch数量，必须与实际branch数量一致

**重要**：`groupLength` 必须等于 choicegroup 中定义的选项数量

### 3. branch - 单个分支

- **作用**：定义单个选项对应的命令序列
- **参数**：
  - `groupLength=N`：该分支包含的后续命令数量

**计数规则**：
- 从当前 `[branch]` 后的第一个命令开始计数
- 计数到下一个 `[branch]` 之前（不包括下一个branch）
- 如果是最后一个branch，计数到 branchgroup 结束（到第一个不属于任何分支的命令）

### 4. 命令顺序规则（重要！）

⚠️ **关键约束**：`[branch]` 后**不能**直接跟对话类命令（message/narration）

**必须先有过渡命令**，例如：
- `bgmplay` - 播放BGM
- `fade` - 淡入淡出
- `camerasetting` - 摄像机设置
- `actormotion` - 角色动作
- `transition` - 场景转换

**正确示例**：
```
[branch groupLength=2]
[bgmplay bgm=sud_bgm_adv_amao-001 clip={...}]  ← 过渡命令
[message text=对话内容 ...]                      ← 对话命令
```

**错误示例**：
```
[branch groupLength=1]
[message text=对话内容 ...]  ← ❌ 直接跟对话命令会导致无法显示
```

**原因**：
1. 过渡命令初始化该分支的时间轴起点（_startTime）
2. 准备场景环境（音乐、视觉效果等）
3. Unity ADV引擎要求分支必须先有环境设置

## 时间轴管理

### 分支内的时间轴

每个 branch 内的命令有独立的时间轴：

```
[branch groupLength=2]
[bgmplay clip={"_startTime":6.0, ...}]       ← 分支起点：6.0秒
[message clip={"_startTime":7.1, ...}]       ← 相对起点：7.1秒
```

### 共同时间轴

所有分支结束后，脚本继续执行的命令属于共同时间轴，不属于任何分支：

```
[branch groupLength=2]
[bgmplay ...]
[message ...]
[transition ...]                  ← 这个命令在branchgroup之外
[backgroundlayoutgroup ...]       ← 共同时间轴
[message text=让您久等了...]      ← 所有分支都会执行到这里
```

## 编辑器实现注意事项

### 1. groupLength 自动计算

编辑器应该自动计算并维护 groupLength 值：
- branchgroup 的 groupLength = branch 数量
- 每个 branch 的 groupLength = 该分支内的命令数量

### 2. 命令插入验证

在 branch 后插入命令时，应该检查：
- 如果插入的是对话类命令，警告用户需要先插入过渡命令
- 自动建议插入 bgmplay 或其他过渡命令

### 3. 选项与分支同步

- choicegroup 中的选项数量必须与 branchgroup 的 groupLength 一致
- 添加/删除选项时，自动添加/删除对应的 branch
- 每个 branch 至少包含一个过渡命令

### 4. 可视化建议

- 清晰标记哪些命令属于哪个 branch
- 显示每个 branch 的 groupLength 计数
- 高亮显示共同时间轴的开始位置
- 对不可选选项使用特殊标记（如灰色或禁用图标）

## 常见错误

### ❌ 错误1：groupLength不匹配

```
[branchgroup type=Choice groupLength=3]
[branch groupLength=1]
...
[branch groupLength=1]
... 
// 缺少第三个branch！
```

### ❌ 错误2：branch后直接跟对话

```
[branch groupLength=1]
[message text=...]  // ❌ 缺少过渡命令
```

### ❌ 错误3：branch的groupLength计数错误

```
[branch groupLength=2]  // 声明包含2个命令
[bgmplay ...]
[message ...]
[narration ...]  // ❌ 实际有3个命令！
```

### ❌ 错误4：选项数量与branch数量不一致

```
[choicegroup choices=[choice text=A] choices=[choice text=B]]  // 2个选项
[branchgroup type=Choice groupLength=3]  // ❌ 声明3个分支
```

## 最佳实践

1. **保持简洁**：每个分支尽量只包含必要的命令
2. **统一过渡**：使用相同的过渡命令（如bgmplay）保持一致性
3. **明确计数**：仔细计算每个branch的groupLength
4. **测试分支**：确保每个选项都能正确执行
5. **合并共同逻辑**：将所有分支共同的命令放到branchgroup之外
