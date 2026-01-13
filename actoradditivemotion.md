# actoradditivemotion - 角色附加动作命令

`actoradditivemotion` 是 ADV 脚本中的**角色附加动作命令**，用于在角色当前动作的基础上**叠加播放附加动画**（如点头yes、摇头no等细微动作）。该命令实现动作的叠加效果，不会替换角色的主要动作。

## 语法结构

```
[actoradditivemotion id=角色ID motion=附加动作名称]
```

## 核心概念

### 附加动作系统

`actoradditivemotion` 与 `actormotion` 的关键区别：

- **actormotion**：**替换**角色当前的身体动作（完全切换到新动作）
- **actoradditivemotion**：**叠加**在当前动作上（保留原动作，添加新动作）

**应用场景**：
- 在角色说话的同时点头表示肯定
- 在角色站立的同时摇头表示否定
- 在保持姿势的同时添加细微的反应动作

**典型用法**：
```
[actormotion id=fktn motion=mot_all_chr_cmmn_talk-015_pose]       ← 基础说话动作
[actoradditivemotion id=fktn motion=mot_all_chr_cmmn_yes-001]    ← 在说话的同时点头
```

### 附加动作特点

1. **非侵入性**：不会中断或替换当前的主动作
2. **轻量级**：通常是短小的动作片段（点头、摇头等）
3. **可组合**：可以在任何主动作上叠加使用

## 参数详解

### id - 角色标识符

**作用**：指定要添加附加动作的角色ID

**要求**：
- 必须是已通过 `actorgroup` 定义的角色ID
- 必须已通过 `actorlayoutgroup` 让角色出现在场景中
- 角色必须已有活跃的主动作（通过 `actormotion` 设置）

**常见角色ID**：`amao`、`fktn`、`hmsz`、`hrnm`、`ttmr`、`jsna`、`hume`、`hski`、`atbm`、`kcna` 等

### motion - 附加动作名称

**作用**：指定要叠加播放的附加动作资源名称

**格式**：附加动作资源以 `-add_` 为标识，格式为 `mot_all_chr_cmmn_{动作类型}-{编号}-add_{状态}`

**可用的附加动作**：

目前游戏数据中存在以下三种附加动作：

1. **yes-001-add_in** - 点头动作（入）
   ```
   [actoradditivemotion id=fktn motion=mot_all_chr_cmmn_yes-001-add_in]
   ```
   - 用途：表示同意、肯定、理解
   - 特点：轻微的点头动作

2. **yes-002-add_in** - 点头动作2（入）
   ```
   [actoradditivemotion id=hmsz motion=mot_all_chr_cmmn_yes-002-add_in]
   ```
   - 用途：另一种点头变体
   - 特点：可能幅度或节奏不同

3. **no-001-add_in** - 摇头动作（入）
   ```
   [actoradditivemotion id=amao motion=mot_all_chr_cmmn_no-001-add_in]
   ```
   - 用途：表示否定、不同意、拒绝
   - 特点：左右摇头动作

> 💡 **提示**：编辑器会自动筛选出所有包含 `-add_` 标识的动作供选择。

---

## 使用示例

### 示例 1：对话中点头确认

```
[dialogue name=福智綴 cv=fktn]
明白了！我会努力的！
[actoradditivemotion id=fktn motion=mot_all_chr_cmmn_yes-001-add_in]
```

**效果**：角色在说话的同时点头，表现出积极肯定的态度。

### 示例 2：摇头表示否定

```
[dialogue name=天花寺翔 cv=hmsz]
这个可不行哦……
[actoradditivemotion id=hmsz motion=mot_all_chr_cmmn_no-001-add_in]
```

**效果**：角色说话时轻轻摇头，增强否定的语气。

### 示例 3：完整的动作组合

```
[actorgroup actors=[actor id=fktn chara_id=fktn]]
[actorlayoutgroup items=[actorlayout id=fktn position={x:0,y:0,z:0}]]
[actormotion id=fktn motion=mot_all_chr_cmmn_talk-015_pose transition=0.7]
[actorfacialmotion id=fktn motion=mot_all_chr_cmmn_facial-all-egao1]

[dialogue name=福智綴 cv=fktn]
好的，交给我吧！
[actoradditivemotion id=fktn motion=mot_all_chr_cmmn_yes-001-add_in]
```

**效果说明**：
1. 角色摆出说话姿势（talk-015）
2. 面部显示笑容表情（egao1）
3. 说话的同时点头（yes-001-add_in）
4. 三种动作层叠播放，形成生动的演出效果

---

## 编辑器支持

### 在 Editor2 中使用

`actoradditivemotion` 命令有专用的编辑器，提供以下功能：

1. **角色选择下拉框**：
   - 自动列出当前场景中所有可用的角色ID
   - 来源于 `actorgroup` 定义的角色

2. **附加动作选择下拉框**：
   - 自动筛选包含 `-add_` 标识的动作
   - 显示动作的中文标签便于理解
   - 当前包含：yes-001、yes-002、no-001 三种动作

3. **实时预览**：
   - 在命令卡片中显示为：`角色附加动作: {动作名称}`
   - 方便快速识别命令内容

### 编辑器界面

```
┌─────────────────────────────────────┐
│ 角色附加动作编辑器                      │
├─────────────────────────────────────┤
│ 角色ID: [fktn ▼]                     │
│ 附加动作: [yes-001-add_in ▼]         │
│   ├─ yes-001-add_in (点头1)          │
│   ├─ yes-002-add_in (点头2)          │
│   └─ no-001-add_in (摇头)            │
└─────────────────────────────────────┘
```

---

## 技术说明

### 动作叠加机制

附加动作通过 Unity 的 Animation Layer 机制实现：
- 主动作在 Base Layer 播放
- 附加动作在独立的 Additive Layer 播放
- 两个动画层的骨骼变换叠加计算，形成最终效果

### 资源命名规范

附加动作资源的识别标准：
- 必须包含 `-add_` 子字符串
- 完整格式：`mot_all_chr_cmmn_{类型}-{编号}-add_{状态}`
- 状态通常为 `in`（进入动作）

### 与其他命令的关系

```
actorgroup          ← 定义角色
    ↓
actorlayoutgroup    ← 角色出现在场景
    ↓
actormotion         ← 设置主动作（基础）
    ↓
actoradditivemotion ← 叠加附加动作（可选）
```

---

## 注意事项

### ⚠️ 使用前提

1. **必须先设置主动作**：
   - 附加动作需要叠加在某个基础动作上
   - 如果角色没有主动作，附加动作可能无法正常显示

2. **角色必须已出现**：
   - 角色必须通过 `actorgroup` 定义
   - 角色必须通过 `actorlayoutgroup` 出现在场景中

### 💡 最佳实践

1. **动作搭配**：
   - 在 `talk-` 系列动作上叠加效果最佳
   - 避免在动态动作（如鞠躬）上叠加，可能产生不自然的效果

2. **时机选择**：
   - 通常在对话的关键语句处使用
   - 不要过度使用，保持动作的特殊性

3. **角色个性**：
   - yes-001/002 适合积极、肯定的角色
   - no-001 适合否定、拒绝的场景
   - 根据角色性格选择合适的附加动作

### ❌ 常见错误

1. **角色ID不存在**：
   ```
   [actoradditivemotion id=unknown_id motion=mot_all_chr_cmmn_yes-001-add_in]
   ```
   - 错误：角色 `unknown_id` 未在 `actorgroup` 中定义
   - 解决：先使用 `actorgroup` 定义角色

2. **使用非附加动作**：
   ```
   [actoradditivemotion id=fktn motion=mot_all_chr_cmmn_talk-015_pose]
   ```
   - 错误：`talk-015_pose` 是主动作，不是附加动作
   - 解决：使用包含 `-add_` 的动作名称

---

## 参数限制

根据实际游戏数据分析，`actoradditivemotion` 命令仅包含以下参数：

- ✅ **id** - 角色ID（必填）
- ✅ **motion** - 附加动作名称（必填）
- ❌ ~~**weight**~~ - 早期文档提到的权重参数**实际不存在**
- ❌ ~~**transition**~~ - 无过渡时间参数
- ❌ ~~**clip**~~ - 无时间轴参数

> 📝 **注意**：某些早期文档可能提到 `weight` 参数，但经过对游戏数据的完整扫描，该参数在实际游戏中并未使用。

---

## 相关命令

- [`actormotion`](actormotion.md) - 角色主动作控制（完整替换）
- [`actorfacialmotion`](actorfacialmotion.md) - 角色表情控制
- [`actorgroup`](actorgroup.md) - 角色定义
- [`actorlayoutgroup`](actorlayoutgroup.md) - 角色布局

---

## 更新日志

- **2026-01-14**：初始文档创建
  - 基于实际游戏数据分析完成
  - 确认仅包含 id 和 motion 两个参数
  - 列出所有可用的附加动作（3种）
  - 完成 Editor2 编辑器集成

---

📝 **文档版本**: v1.0  
📅 **最后更新**: 2026-01-14  
👤 **维护者**: Editor2 开发团队
