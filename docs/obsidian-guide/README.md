# Obsidian 完全指南 📚

欢迎来到 Obsidian 完全指南！这是一份全面的文档，帮助你从零开始掌握 Obsidian。

## 📋 目录结构

本指南包含以下文档：

1. **[01-Obsidian-CLI-Guide.md](./01-Obsidian-CLI-Guide.md)** - CLI 工具指南
   - 官方和社区 CLI 工具介绍
   - 安装和使用方法
   - 自动化场景示例

2. **[02-Obsidian-Plugins-Templates.md](./02-Obsidian-Plugins-Templates.md)** - 插件和模板
   - 2026 年最流行的插件
   - 5 个实用模板（日记、会议、读书、项目、周复盘）
   - 详细安装步骤

3. **[03-Obsidian-File-Management.md](./03-Obsidian-File-Management.md)** - 文件管理
   - 图片管理最佳实践
   - 视频处理方案
   - 大文件管理策略
   - 图床配置方法

4. **[04-Obsidian-Markdown-Guide.md](./04-Obsidian-Markdown-Guide.md)** - Markdown 操作指南
   - 基础和高级语法
   - Obsidian 特有功能
   - 快捷键速查
   - 最佳实践

## 🚀 快速开始

### 1. 下载和安装 Obsidian

访问官网下载：https://obsidian.md/download

支持平台：
- Windows
- macOS
- Linux
- iOS
- Android

### 2. 创建第一个仓库

1. 打开 Obsidian
2. 点击 "创建新仓库"
3. 选择存储位置
4. 命名你的仓库（如 "我的知识库"）
5. 点击创建

### 3. 推荐初始配置

#### 基础设置
```
设置 → 编辑器
✓ 拼写检查：关闭（中文用户）
✓ 智能缩进：开启
✓ 折叠标题：开启
✓ 显示行号：可选
```

#### 文件与链接
```
设置 → 文件与链接
✓ 新建笔记的存放位置：指定文件夹（如 "Inbox"）
✓ 附件默认存放路径：附件/图片
✓ 始终更新内部链接：开启
```

#### 外观
```
设置 → 外观
✓ 主题：选择喜欢的主题（推荐 "Default" 或 "Minimal"）
✓ 字体大小：根据喜好调整
```

### 4. 创建文件夹结构

在仓库根目录创建以下文件夹：

```
我的知识库/
├── 00-Inbox/          # 快速捕获，临时笔记
├── 01-项目/            # 项目相关笔记
├── 02-领域/            # 长期关注的领域
├── 03-资源/            # 参考资料、读书笔记
├── 04-归档/            # 已完成的项目
├── 05-模板/            # 模板文件
├── 日记/               # 每日笔记
├── 附件/               # 图片、文件等
└── MOC/                # 内容地图（Map of Content）
```

### 5. 安装必备插件

按照优先级安装：

**第一批（基础功能）:**
1. **Templater** - 模板引擎
2. **Calendar** - 日历视图
3. **Daily Notes** - 日记功能（内置）

**第二批（增强功能）:**
4. **Dataview** - 数据查询
5. **Tasks** - 任务管理
6. **QuickAdd** - 快速捕获

**第三批（高级功能）:**
7. **Obsidian Git** - 版本控制
8. **Excalidraw** - 手绘图表
9. **Graph Analysis** - 知识图谱分析

详细安装步骤见 [02-Obsidian-Plugins-Templates.md](./02-Obsidian-Plugins-Templates.md)

### 6. 配置模板

1. 将模板文件（见插件文档）保存到 `05-模板/` 文件夹
2. 配置 Templater 插件指向该文件夹
3. 设置快捷键快速调用模板

## 💡 使用技巧

### 笔记链接

Obsidian 的核心是双向链接：

```markdown
# 创建链接
[[其他笔记]]

# 带别名的链接
[[其他笔记|点击这里]]

# 链接到标题
[[笔记名#章节]]

# 嵌入内容
![[图片.png]]
![[其他笔记#摘要]]
```

### 快速捕获

使用 `Ctrl/Cmd + P` 打开命令面板，快速执行：
- 创建新笔记
- 插入模板
- 搜索内容
- 切换主题

### 标签系统

```markdown
#工作/项目A
#学习/前端
#状态/进行中

<!-- 查看所有标签 -->
在左侧边栏点击 "标签" 图标
```

### 每日笔记

- 使用快捷键 `Ctrl/Cmd + P` → 输入 "today"
- 或点击左侧日历图标
- 自动创建当天的日记文件

### 知识图谱

点击右上角的关系图谱图标，可视化查看：
- 笔记之间的连接
- 孤立笔记
- 知识网络结构

## 📚 学习路径

### 初学者（第 1-2 周）
1. ✅ 熟悉基础界面和操作
2. ✅ 掌握 Markdown 基础语法
3. ✅ 创建几个测试笔记
4. ✅ 尝试链接功能
5. ✅ 使用每日笔记

### 进阶用户（第 3-4 周）
1. ✅ 安装必备插件
2. ✅ 配置模板系统
3. ✅ 建立文件夹结构
4. ✅ 学习 Dataview 查询
5. ✅ 使用标签系统

### 高级用户（第 2 个月）
1. ✅ 配置 Git 同步
2. ✅ 自定义 CSS 样式
3. ✅ 创建自动化工作流
4. ✅ 使用 CLI 工具
5. ✅ 优化知识图谱

## 🔧 常见问题

### Q1: 如何同步到其他设备？

**方案 1: Obsidian Sync（官方）**
- 优点：简单、可靠、端到端加密
- 缺点：需要付费（$8/月）
- 适合：不想折腾的用户

**方案 2: Git + GitHub**
- 优点：免费、版本控制
- 缺点：需要学习 Git
- 适合：技术人员

**方案 3: 云盘同步**
- iCloud、OneDrive、Dropbox
- 优点：简单
- 缺点：可能有冲突问题
- 适合：轻量使用

### Q2: 如何备份笔记？

**推荐方案:**
1. 使用 **Obsidian Git** 插件自动备份到 GitHub
2. 定期导出 PDF/HTML
3. 使用云盘实时同步

### Q3: 仓库体积太大怎么办？

参考 [03-Obsidian-File-Management.md](./03-Obsidian-File-Management.md) 的文件管理策略：
- 使用图床管理图片
- 大视频放外部存储
- 配置 .gitignore
- 使用 Git LFS

### Q4: 如何导出笔记？

**方法 1: 导出为 PDF**
- `Ctrl/Cmd + P` → "导出为 PDF"

**方法 2: 批量导出**
- 使用 "Export to HTML/PDF" 插件

**方法 3: 使用 Pandoc**
```bash
pandoc input.md -o output.pdf
pandoc input.md -o output.html
```

### Q5: 移动端如何使用？

1. 下载 Obsidian 移动端 App
2. 配置同步方案（Obsidian Sync / Git / 云盘）
3. 推荐插件：
   - **Mobile** - 移动端优化
   - **Commander** - 快捷操作

## 🌟 最佳实践

### 1. 每日工作流

**早上（5 分钟）:**
1. 打开今日日记
2. 回顾昨天未完成的任务
3. 规划今日待办

**工作中:**
1. 随时记录灵感和想法到 Inbox
2. 会议使用会议模板
3. 遇到问题记录解决方案

**晚上（10 分钟）:**
1. 整理 Inbox，归档到相应文件夹
2. 更新项目进度
3. 建立笔记链接

### 2. 周复盘

每周日花 30 分钟：
1. 回顾本周笔记
2. 整理标签
3. 合并相似笔记
4. 更新 MOC（内容地图）
5. 规划下周重点

### 3. 月度维护

每月 1 号：
1. 归档已完成项目
2. 清理未使用的附件
3. 优化文件夹结构
4. 备份重要笔记

### 4. 知识网络构建

**核心原则:**
- 每个笔记至少有一个链接指向它
- 定期查看孤立笔记
- 创建 MOC 整合主题

**MOC 示例:**
```markdown
# JavaScript 学习 MOC

## 基础
- [[JavaScript 基础语法]]
- [[变量和数据类型]]
- [[函数和作用域]]

## 进阶
- [[异步编程]]
- [[Promise 详解]]
- [[模块化开发]]

## 实战
- [[项目实战- TodoApp]]
- [[性能优化技巧]]
```

## 📖 推荐资源

### 官方资源
- [Obsidian 官网](https://obsidian.md/)
- [官方文档](https://help.obsidian.md/)
- [官方论坛](https://forum.obsidian.md/)
- [Obsidian YouTube](https://www.youtube.com/c/ObsidianMd)

### 社区资源
- [Reddit r/ObsidianMD](https://www.reddit.com/r/ObsidianMD/)
- [Obsidian 插件市场](https://obsidian.md/plugins)
- [Awesome Obsidian](https://github.com/kmaasrud/awesome-obsidian)

### 博客和教程
- [Nick Milo - Linking Your Thinking](https://www.linkingyourthinking.com/)
- [Bryan Jenks - YouTube](https://www.youtube.com/c/BryanJenks)
- [Santi Younger - YouTube](https://www.youtube.com/c/SantiYounger)

### 书籍推荐
- 《How to Take Smart Notes》 - Sönke Ahrens
- 《Building a Second Brain》 - Tiago Forte

## 🤝 贡献指南

这是一个开放的知识库，欢迎贡献！

### 如何贡献
1. Fork 本仓库
2. 创建新分支 (`git checkout -b feature/improvement`)
3. 提交更改 (`git commit -m '添加新内容'`)
4. 推送到分支 (`git push origin feature/improvement`)
5. 创建 Pull Request

### 贡献类型
- 📝 修正错别字和语法错误
- 💡 添加新技巧和最佳实践
- 🌍 翻译成其他语言
- 🔗 分享有用资源

## 📄 许可证

本文档采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可证。

---

## 🎉 开始你的知识管理之旅！

Obsidian 是一个强大的工具，但更重要的是**持续使用**和**不断优化**你的工作流。

**记住:**
- 🌱 从简单开始，逐步进阶
- 🔄 定期复盘和调整
- 🔗 建立连接，形成网络
- 💪 坚持记录，积累知识

祝你使用愉快！如有问题，欢迎在 Issues 中提问。

**最后更新**: 2026-03-09
**版本**: 1.0
**作者**: Z Code AI Assistant
