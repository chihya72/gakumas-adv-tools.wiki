# Wiki 文档结构说明

本目录包含 gakumas-adv-tools 项目的完整 Wiki 文档。

## 📁 文档组织

### 核心入门文档
- **[Home.md](Home.md)** - Wiki 首页，提供全局导航
- **[快速开始.md](快速开始.md)** - 5分钟快速上手指南
- **[_Sidebar.md](_Sidebar.md)** - Wiki 侧边栏导航

### 编辑器文档
- **[Editor2-README.md](Editor2-README.md)** ⭐ - Editor2 完整使用指南（主要编辑器）
- **[编辑器对比指南.md](编辑器对比指南.md)** 🎯 - 两个编辑器的对比和选择建议
- **[命令编辑器实现模式文档.md](命令编辑器实现模式文档.md)** - 三种编辑器实现模式详解
- **[如何为其他命令添加Group支持.md](如何为其他命令添加Group支持.md)** - Group 功能扩展指南
- **[Editor开发者文档.md](Editor开发者文档.md)** - 旧版时间轴编辑器 API 文档

### 工具文档
- **[Parser使用指南.md](Parser使用指南.md)** - 脚本解析器使用方法
- **[Database-API.md](Database-API.md)** - 资源数据库 API 文档

### 数据参考
- **[Clip时间轴格式.md](Clip时间轴格式.md)** - 时间轴数据结构说明
- **[表情-Index-参考表.md](表情-Index-参考表.md)** - 面部表情索引参考

### 命令参考
- **[actorfacialoverridemotion.md](actorfacialoverridemotion.md)** - 面部表情覆盖命令
- **[actorgroup.md](actorgroup.md)** - 角色组命令
- **[actorlayoutgroup.md](actorlayoutgroup.md)** - 角色布局组命令
- **[backgroundgroup.md](backgroundgroup.md)** - 背景组命令
- **[camerasetting.md](camerasetting.md)** - 相机设置命令
- **[choice命令规则.md](choice命令规则.md)** - 选择命令规则

## 🎯 推荐阅读顺序

### 新手入门
1. [Home.md](Home.md) - 了解项目全貌
2. [快速开始.md](快速开始.md) - 安装和运行
3. [编辑器对比指南.md](编辑器对比指南.md) - 选择合适的编辑器
4. [Editor2-README.md](Editor2-README.md) - 学习主编辑器使用

### 进阶使用
1. [命令编辑器实现模式文档.md](命令编辑器实现模式文档.md) - 深入理解编辑机制
2. [Clip时间轴格式.md](Clip时间轴格式.md) - 理解时间轴系统
3. [Parser使用指南.md](Parser使用指南.md) - 脚本解析原理
4. 各种命令参考文档

### 开发者进阶
1. [命令编辑器实现模式文档.md](命令编辑器实现模式文档.md) - 编辑器架构
2. [如何为其他命令添加Group支持.md](如何为其他命令添加Group支持.md) - 扩展功能
3. [Editor开发者文档.md](Editor开发者文档.md) - API 参考
4. [Database-API.md](Database-API.md) - 数据库集成

## 🔄 文档更新历史

### 2026-01-11
- ✅ 添加 Editor2 完整文档
- ✅ 添加命令编辑器实现模式文档
- ✅ 添加 Group 支持扩展指南
- ✅ 添加编辑器对比指南
- ✅ 更新首页和侧边栏，突出 Editor2 作为主要工具
- ✅ 更新快速开始文档

### 2026-01-02 及之前
- ✅ 初始 Wiki 结构
- ✅ 基础命令参考文档
- ✅ Parser 和 Database 文档

## 📝 文档维护规范

### 文件命名
- 使用中文文件名（与 GitHub Wiki 一致）
- 使用 kebab-case 连字符（英文部分）
- 示例：`Editor2-README.md`、`快速开始.md`

### 文档结构
- 每个文档开头说明用途
- 使用清晰的标题层级
- 包含相关文档链接
- 末尾注明更新日期

### 链接规范
- 使用相对链接（不带 .md 后缀）
- 示例：`[Editor2](Editor2-README)` 而非 `[Editor2](Editor2-README.md)`
- 这样在 GitHub Wiki 中可以正确跳转

## 🤝 贡献指南

如需修改或添加文档：

1. 在本地编辑 markdown 文件
2. 确保链接格式正确
3. 更新 `_Sidebar.md` 添加新文档入口
4. 在相关文档中添加交叉引用
5. 提交 Pull Request

## 🔗 相关资源

- [GitHub 仓库](https://github.com/chihya72/gakumas-adv-tools)
- [GitHub Wiki](https://github.com/chihya72/gakumas-adv-tools/wiki)
- [问题反馈](https://github.com/chihya72/gakumas-adv-tools/issues)

---

**维护者**: gakumas-adv-tools 团队  
**最后更新**: 2026年1月11日
