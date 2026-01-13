# Wiki 文档更新说明 (2026-01-13)

## 📝 更新概述

本次更新新增了 6 个命令编辑器，引入了通用验证机制和实时标题更新功能，并大幅扩充了开发文档，将 Editor2 的功能完成度从 37% 提升到 56%。

## ✨ 新增功能（v2.1.0）

### 1. 新增命令编辑器
- ✅ **FadeEditor** - 淡入淡出效果编辑（模式一）
  - 编辑 from/to 参数
  - 简化的表单设计
  
- ✅ **ActorMotionEditor** - 角色动作编辑（重写）
  - 从 actorgroup 选择角色
  - 从 Database API 选择动作
  - 强制依赖验证
  
- ✅ **ActorFacialMotionEditor** - 角色表情编辑
  - 表情动作选择
  - transition 过渡时间参数
  - Database API 集成
  
- ✅ **BackgroundSettingEditor** - 2D背景设置
  - 位置、缩放、角度调整
  - 2D/3D 背景自动区分
  - 向量输入组件
  
- ✅ **TransitionEditor** - 场景过渡效果
  - 条件参数（event类型不需要角色）
  - 实时验证和标题更新
  - 参数动态添加/删除
  
- ✅ **BackgroundLayoutGroup 子项编辑器** - 3D背景布局编辑
  - 只读选择器（不支持添加）
  - 从 backgroundgroup 选择 3D 背景
  - 强制依赖验证

### 2. 核心改进

#### 通用验证机制
- EditDialog 支持 `canSave` 参数
- 编辑器通过 `onChange(card, isValid)` 回调传递验证状态
- 保存按钮禁用而非弹窗警告
- 更好的用户体验（disabled + tooltip）

#### 实时标题更新
- 编辑时卡片标题动态更新
- `handleEditorChange` 调用 `generateCardTitle`
- 参数变化立即反映在卡片上

#### 参数删除检测
- 保存时检查参数数量变化
- 自动触发完整命令重建
- 正确处理条件参数（如 transition 的 character）

#### 依赖验证机制
- 强制依赖检查（禁用而非降级）
- 清晰的警告提示（⚠️ 图标）
- 从全局 cards 提取依赖数据
- 通过 `window.__editorCards` 暴露数据

#### UI 优化
- 去除 form-section 的边框
- 更简洁的编辑器界面
- 条件渲染（隐藏不相关参数）
- 统一的表单样式

### 3. 渲染器改进

- **FadeRenderer** - 只显示核心参数（from/to）
- **ActorMotionRenderer** - 移除 transition 参数显示
- **ActorFacialMotionRenderer** - 条件渲染 transition 参数
- **TransitionRenderer** - 条件渲染 character 参数
- **BackgroundLayoutGroupRenderer** - 支持子项编辑，区分 2D/3D 背景

### 4. 卡片标题增强

在 `command-card.ts` 的 `generateCardTitle` 中新增：
- **fade**: `淡入淡出: 1 → 0`
- **actormotion**: `动作: actor01 - motion_name`
- **actorfacialmotion**: `表情: actor01 - facial_name`
- **backgroundsetting**: `2D背景: bg_id (x, y)`
- **transition**: `场景过渡: change_l (In) - actor01`

## 📚 文档更新

### 1. 命令编辑器实现模式文档.md（大幅扩充）

#### 新增章节
- **快速修改指南** - 完整的修改步骤清单
  - 确定命令类型和模式
  - 修改编辑器
  - 修改渲染器
  - 修改卡片标题
  - 测试清单
  - 常见修改场景速查
  - 文件位置速查表
  - 提交检查清单

- **通用验证机制** - 统一的验证模式
  - 验证接口规范
  - 编辑器实现
  - 父组件处理
  - EditDialog 实现
  - 样式支持
  - 验证模式对比
  - 关键要点
  - 常见错误

- **模式一扩充** - 5 个新编辑器实例
  - Fade 编辑器（简化示例）
  - ActorMotion 编辑器（带下拉选择）
  - ActorFacialMotion 编辑器（API 集成）
  - BackgroundSetting 编辑器（JSON 参数）
  - Transition 编辑器（条件参数与验证）

- **模式二扩充** - BackgroundLayoutGroup 特殊案例
  - 只读选择器设计原因
  - 实现特点
  - 子项编辑器实现
  - 渲染器实现
  - App.tsx 不提供添加回调
  - 解析器处理空 ID
  - 关键差异对比
  - 用户工作流程

#### 更新内容
- 代表命令列表扩充（模式一增加 5 个命令）
- 模式对比表格更新
- 数据流示例
- 暴露 cards 数据的方法
- 参数删除检测逻辑

#### 版本信息
- v1.4 (2026-01-13): 添加"通用验证机制"章节和"BackgroundLayoutGroup（只读选择器）"特殊案例说明
- v1.3 (2026-01-12): 添加 BackgroundSetting 实例
- v1.2 (2026-01-12): 添加 ActorMotion 实例，新增"快速修改指南"章节
- v1.1 (2026-01-12): 添加 Fade 实例
- v1.0 (2026-01-04): 初始版本

### 2. 未完成命令分析.md（新建）

#### 内容
- **命令类型清单** - 完整的命令统计
  - 已完成编辑器和渲染器（15种）
  - 缺少编辑器和渲染器（12种）
  - 只有渲染器，缺少专用编辑器（0种）
  
- **统计信息**
  - 独立命令类型: 27 种
  - 已完成编辑器: 15 种（56%）
  - 完全缺失: 12 种
  
- **优先级建议**
  - 第一优先级：choicegroup, voice, bgmplay, bgmstop, se
  - 第二优先级：actorfacialoverridemotion, actorlooktarget, shake
  - 第三优先级：低频效果命令
  
- **下一步行动**
  - 立即行动（高性价比）
  - 快速补充渲染器
  - 预计耗时估算

### 3. Editor2-README.md

**变更**:
- ✅ 第6节"编辑和删除"更名为"编辑命令"和"删除命令"
- ✅ 添加详细的编辑器功能列表：
  - 简单参数命令（5个）
  - 对话命令（3个）
  - 复杂参数命令（1个）
  - Group命令（4个）
- ✅ 添加依赖检查说明
- ✅ 新增"最新更新"章节
  - v2.1.0 详细更新日志（2026年1月12日）
  - v2.0.0 首次发布（2026年1月3日）

### 4. 其他文档

- `editor2/README.md` - 同步更新为 v2.1.0
- `editor2/命令编辑器实现模式文档.md` - 同步更新
- `editor2/未完成命令分析.md` - 新建

## 📊 完成度提升

| 项目 | 之前 | 现在 | 变化 |
|------|------|------|------|
| 已完成编辑器 | 10 种 | 15 种 | +5 种 |
| 完成度 | 37% | 56% | +19% |
| 文档页数 | ~150 行 | ~500 行 | +233% |

## 🎯 技术亮点

### 1. 架构优化
- **分离关注点**：验证逻辑从父组件移到各编辑器
- **统一接口**：所有编辑器使用相同的 `onChange(card, isValid)` 签名
- **条件参数**：根据参数值动态添加/删除其他参数
- **参数重建**：检测参数数量变化，触发完整命令重建

### 2. 用户体验
- **实时反馈**：编辑时立即更新卡片标题
- **明确提示**：禁用按钮而非弹窗，tooltip 说明原因
- **智能降级**：API 不可用时自动切换到文本输入
- **清晰警告**：使用 ⚠️ 图标提示缺少依赖

### 3. 代码质量
- **类型安全**：TypeScript 接口定义
- **可维护性**：文档齐全，代码注释完整
- **可扩展性**：清晰的模式分类，易于添加新命令
- **一致性**：统一的表单样式，统一的验证机制

## 🔍 变更文件清单

### 修改的文件（16个）
1. `editor2/README.md` - 版本更新为 v2.1.0
2. `editor2/src/components/App/App.tsx` - 验证机制、实时标题、参数删除检测
3. `editor2/src/components/App/renderers/ActorFacialMotionRenderer.tsx` - 条件渲染
4. `editor2/src/components/App/renderers/ActorMotionRenderer.tsx` - 移除无关参数
5. `editor2/src/components/App/renderers/BackgroundLayoutGroupRenderer.tsx` - 子项编辑支持
6. `editor2/src/components/App/renderers/FadeRenderer.tsx` - 简化显示
7. `editor2/src/components/App/renderers/TransitionRenderer.tsx` - 条件渲染
8. `editor2/src/components/App/renderers/parserHelpers.ts` - 空ID处理
9. `editor2/src/components/CommandEditors/ActorMotionEditor/ActorMotionEditor.tsx` - 完全重写
10. `editor2/src/components/CommandEditors/index.ts` - 注册新编辑器
11. `editor2/src/components/EditDialog.css` - 禁用按钮样式
12. `editor2/src/components/EditDialog.tsx` - canSave 参数
13. `editor2/src/components/FormEditor/FormEditor.css` - 去除边框，disabled 样式
14. `editor2/src/components/FormEditor/FormEditor.tsx` - disabled、hint 支持
15. `editor2/src/types/command-card.ts` - 标题生成逻辑、导出 generateCardTitle
16. `editor2/src/types/edit-form.ts` - disabled、hint 字段

### 新增的文件（6个）
1. `editor2/src/components/CommandEditors/ActorFacialMotionEditor/ActorFacialMotionEditor.tsx`
2. `editor2/src/components/CommandEditors/BackgroundSettingEditor/BackgroundSettingEditor.tsx`
3. `editor2/src/components/CommandEditors/FadeEditor/FadeEditor.tsx`
4. `editor2/src/components/CommandEditors/TransitionEditor/TransitionEditor.tsx`
5. `editor2/src/components/GroupEditors/BackgroundLayoutGroupItemEditor.tsx`
6. `editor2/未完成命令分析.md`

### Wiki 文档更新（2个）
1. `wiki-repo/Editor2-README.md` - 编辑功能说明、最新更新
2. `wiki-repo/CHANGELOG-20260113.md` - 本文档（新建）

**总计**: 23 个文件变更（16 修改 + 6 新增 + 1 Wiki 新建）

## 🎓 开发者指南

### 添加新命令编辑器的步骤

1. 确定命令模式（模式一/二/三）
2. 参考相应模式的实例代码
3. 创建编辑器文件
4. 创建或更新渲染器
5. 注册到 `CommandEditors/index.ts`
6. 更新 `command-card.ts` 的标题生成
7. 测试编辑、保存、显示功能
8. 更新文档

详细步骤见 [命令编辑器实现模式文档.md](命令编辑器实现模式文档.md) 的"快速修改指南"章节。

### 实现验证的步骤

1. 编辑器接收 `onChange: (card, isValid?) => void`
2. 在 `useEffect` 中验证必填字段
3. 调用 `onChange(card, isValid)`
4. 父组件接收 `isValid` 更新 `canSave` 状态
5. EditDialog 通过 `canSave` 控制保存按钮

详细说明见 [命令编辑器实现模式文档.md](命令编辑器实现模式文档.md) 的"通用验证机制"章节。

## 📅 时间线

- **2026-01-03**: Editor2 v2.0.0 发布
- **2026-01-04**: 命令编辑器实现模式文档 v1.0
- **2026-01-11**: Wiki 文档大规模重组
- **2026-01-12**: 
  - 新增 Fade、ActorMotion、BackgroundSetting、Transition 编辑器
  - 实现通用验证机制
  - 实现实时标题更新
  - 命令编辑器实现模式文档 v1.1-v1.3
- **2026-01-13**: 
  - 新增 ActorFacialMotion、BackgroundLayoutGroup 编辑器
  - 完成度分析文档
  - 命令编辑器实现模式文档 v1.4
  - Editor2 v2.1.0 发布

## 🚀 下一步计划

### 短期（1-2周）
1. 实现 voice、bgmplay、se 编辑器（高性价比）
2. 实现 choicegroup 编辑器（高优先级）
3. 补充 actorfacialoverridemotion、actorlooktarget 专用编辑器

### 中期（1个月）
4. 实现剩余的效果类命令编辑器（shake, dof, coloreffect）
5. 完善 Database API 集成（voices, bgm, se 资源）
6. 优化大文件性能（虚拟滚动）

### 长期
7. 导出功能完善
8. 撤销/重做机制
9. 命令复制/粘贴
10. 批量编辑功能

## 📧 维护者

**Editor2 开发团队**  
最后更新: 2026年1月13日

---

**完成度**: 56% (15/27 命令)  
**新增编辑器**: 6 个  
**文档更新**: 3 个  
**状态**: 🚀 持续开发中
