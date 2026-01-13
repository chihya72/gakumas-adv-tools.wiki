# 学园偶像大师 ADV 脚本编辑工具 Wiki

欢迎来到 **gakumas-adv-tools** 的文档中心！本工具集提供了完整的学园偶像大师（学マス）ADV 脚本解析、编辑和数据管理功能。

## 快速导航

### 入门指南
- [快速开始](快速开始) - 5分钟上手指南
- [编辑器对比指南](编辑器对比指南) - 了解如何选择合适的编辑器
- [Editor2 使用指南](Editor2-README) - 主要编辑器完整文档（推荐）
- [命令编辑器开发规范](命令编辑器开发规范) - 开发者文档

### 命令参考
- [actorgroup](actorgroup) - 角色定义与模型加载
- [actorlayoutgroup](actorlayoutgroup) - 角色布局与定位
- [actormotion](actormotion) - 角色动作控制
- [actorfacialmotion](actorfacialmotion) - 角色表情动画
- [actorfacialoverridemotion](actorfacialoverridemotion) - 面部表情覆盖
- [backgroundgroup](backgroundgroup) - 背景场景组
- [camerasetting](camerasetting) - 镜头设置命令
- [fade](fade) - 淡入淡出控制
- [choice命令规则](choice命令规则) - 选择命令规则

### 数据参考
- [表情 Index 参考表](表情-Index-参考表) - 完整的面部表情索引列表（已验证7个）
- [Clip 时间轴格式](Clip时间轴格式) - 时间轴数据结构说明

## 工具功能

### Parser（解析器）
- 解析 Unity ADV 原始脚本（.txt）
- 导出为结构化 JSON 格式
- 支持批量处理 2962+ 个脚本文件

### Editor2（主要编辑器）推荐
- **卡片流式布局**，直观浏览所有命令
- **强大的过滤和排序**功能
- **可视化编辑**15+种命令类型
- 支持 Group 类命令的添加/编辑/删除
- **通用验证机制**，实时反馈
- **实时标题更新**，编辑即时可见
- **Database API 集成**，智能选择资源
- 详细的时间轴信息展示
- 模块化架构，易于扩展

**最新更新 (v2.1.0 - 2026-01-13)**:
- ✅ 新增 6 个命令编辑器（fade, actormotion, actorfacialmotion, backgroundsetting, transition, backgroundlayoutgroup）
- ✅ 通用验证机制和实时标题更新
- ✅ 完成度提升至 56% (15/27)

### Editor（时间轴编辑器）
- 基于时间轴的可视化编辑
- 适合精确的时序调整
- 拖拽式时间轴编辑
- 作为 Editor2 的补充工具

### Database（资源数据库）
- 角色模型、动作、场景资源管理
- RESTful API 服务
- 前端组件集成

### Analyzer（分析工具）
- 面部表情 Index 使用频率统计
- 组合表情模式分析
- 实验指南生成

## 数据源

本项目使用 Git Submodule 链接到 [Gakumas-Auto-Translate](https://github.com/chihya72/Gakumas-Auto-Translate) 项目的数据，包含 **2962 个 ADV 脚本文件**。

## 相关链接

- [GitHub 仓库](https://github.com/chihya72/gakumas-adv-tools)
- [问题反馈](https://github.com/chihya72/gakumas-adv-tools/issues)
- [数据源项目](https://github.com/chihya72/Gakumas-Auto-Translate)

## 贡献指南

欢迎贡献！如果你发现了新的表情 Index 含义或其他有价值的信息，请通过以下方式贡献：
1. Fork 本项目
2. 创建功能分支
3. 提交 Pull Request

或者直接编辑 Wiki 页面（需要仓库权限）。

---

**版本**: v2.1  
**最后更新**: 2026年1月13日  
**Editor2 完成度**: 56% (15/27 命令)  
**更新日志**: [CHANGELOG-20260113](CHANGELOG-20260113)
