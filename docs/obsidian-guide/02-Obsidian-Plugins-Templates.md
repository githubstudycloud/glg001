# Obsidian 流行插件和模板指南

## 🔥 2026 年最流行的插件

### 📊 必备插件 Top 10

#### 1. **Templater** - 模板引擎之王
- **功能**: 强大的模板引擎，支持动态模板
- **用途**: 自动化创建笔记，插入日期、时间等
- **安装**: 设置 → 第三方插件 → 浏览 → 搜索 "Templater"
- **GitHub**: 官方插件市场

#### 2. **Dataview** - 数据查询神器
- **功能**: 类似 SQL 的笔记查询语言
- **用途**: 查询、过滤、展示笔记数据
- **示例**:
  ```dataview
  TABLE file.ctime as 创建时间, tags
  FROM "日记"
  WHERE date(file.name) >= date(today) - dur(7 days)
  ```

#### 3. **Tasks** - 任务管理专家
- **功能**: 强大的任务管理和查询
- **用途**: 跟踪待办事项，支持截止日期、优先级
- **语法**:
  ```markdown
  - [ ] 完成报告 📅 2026-03-15 ⏫
  - [x] 买牛奶 ✅ 2026-03-09
  ```

#### 4. **QuickAdd** - 快速创建笔记
- **功能**: 快速捕获想法和信息
- **用途**: 一键创建笔记，支持模板和宏
- **特点**: 可自定义快捷键和工作流

#### 5. **Auto Note Mover** - 自动归档
- **功能**: 根据规则自动移动笔记到指定文件夹
- **用途**: 保持仓库整洁有序
- **配置**: 设置标签、属性等规则

#### 6. **Calendar** - 日历视图
- **功能**: 显示日历界面，创建日记
- **用途**: 可视化时间管理，快速导航到特定日期

#### 7. **Graph Analysis** - 知识图谱分析
- **功能**: 分析笔记之间的关联
- **用途**: 发现隐藏的知识连接

#### 8. **Excalidraw** - 手绘图表
- **功能**: 嵌入式手绘风格绘图工具
- **用途**: 快速绘制流程图、思维导图
- **特点**: 支持手写和矢量图形

#### 9. **Local Images Plus** - 图片管理
- **功能**: 自动下载网页图片到本地
- **用途**: 保存剪藏文章时保留图片
- **特点**: 避免图片链接失效

#### 10. **Obsidian Git** - 版本控制
- **功能**: 自动备份到 Git 仓库
- **用途**: 版本控制，跨设备同步
- **配置**: 设置自动提交间隔

## 📝 热门模板库

### 1. **每日笔记模板** (Daily Note Template)

```markdown
---
date: {{date}}
tags: [日记]
mood: 😊
---

# {{date:YYYY-MM-DD}} 日记

## 📋 今日待办
- [ ]

## 📝 笔记与想法


## 📊 回顾
### 完成的事
-

### 明日计划
-

## 💭 感悟

```

### 2. **会议记录模板** (Meeting Note Template)

```markdown
---
date: {{date}}
time: {{time}}
attendees: []
tags: [会议]
---

# 会议记录 - {{title}}

📅 **日期**: {{date:YYYY年MM月DD日}}
👥 **参会人员**:
📍 **地点**:

## 📌 会议议程
1.
2.
3.

## 💬 讨论内容

### 议题 1:
-

### 议题 2:
-

## ✅ 行动项 (Action Items)
- [ ] {{action}} - @责任人 📅 {{due_date}}
- [ ]

## 📎 相关资料
-

## 📝 备注

```

### 3. **读书笔记模板** (Book Note Template)

```markdown
---
title:
author:
status: 阅读中
start_date: {{date}}
tags: [读书]
rating:
---

# {{title}}

📖 **作者**:
📅 **开始阅读**: {{date:YYYY-MM-DD}}
⭐ **评分**: /5

## 📋 基本信息
- **类型**:
- **页数**:
- **出版年份**:

## 📝 章节笔记

### 第X章: 章节名

#### 关键观点
-

#### 精彩摘录
>

#### 个人思考
-

## 💡 核心思想

## 🔗 相关书籍
-

## ⭐ 书评与总结

```

### 4. **项目模板** (Project Template)

```markdown
---
project_name:
start_date: {{date}}
status: 进行中
priority: 高
tags: [项目]
---

# {{project_name}}

## 📋 项目概述
**目标**:
**截止日期**:
**负责人**:

## 🎯 项目目标
1.
2.
3.

## 📅 里程碑
- [ ] 里程碑 1: {{date}} - 描述
- [ ] 里程碑 2: {{date}} - 描述
- [ ] 里程碑 3: {{date}} - 描述

## 📝 任务清单
### 第一阶段
- [ ] 任务 1
- [ ] 任务 2

### 第二阶段
- [ ] 任务 3
- [ ] 任务 4

## 📊 进度追踪
- **完成度**: 0%
- **预计完成**: {{date}}
- **实际完成**:

## 🔗 相关资源
- [[相关笔记]]
- [外部链接]()

## 💭 遇到的问题与解决方案

## 📝 项目复盘

```

### 5. **周复盘模板** (Weekly Review Template)

```markdown
---
week: {{date:gggg-[W]ww}}
year: {{date:YYYY}}
tags: [复盘, 周报]
---

# 第 {{date:ww}} 周复盘 ({{date:gggg}})

## 📊 本周概览
**日期范围**: {{date:gggg-MM-DD}} - {{date:gggg-MM-DD}}
**本周关键词**:

## ✅ 完成事项
- [x]
- [x]
- [x]

## 📈 进展与成果
### 工作方面
-

### 个人成长
-

### 其他
-

## 😓 未完成事项
- [ ] 原因:
- [ ] 原因:

## 💡 本周感悟与学到的东西

## 🎯 下周计划
### 优先事项
1.
2.
3.

### 待办清单
- [ ]
- [ ]

## 🔗 相关链接
-

```

## 🔧 插件安装步骤

### 方法一：通过 Obsidian 内置市场安装

1. 打开 Obsidian
2. 进入 **设置** (Settings) → **第三方插件** (Third-party plugins)
3. 如果是首次使用，点击 **关闭安全模式** (Turn off safe mode)
4. 点击 **浏览** (Browse) 按钮
5. 在搜索框输入插件名称
6. 找到插件后点击 **安装** (Install)
7. 安装完成后点击 **启用** (Enable)

### 方法二：手动安装（从 GitHub）

1. 访问插件的 GitHub 仓库
2. 下载最新版本的 `main.js`, `manifest.json`, `styles.css`（如果有）
3. 打开 Obsidian 仓库文件夹
4. 进入 `.obsidian/plugins/` 目录
5. 创建以插件名命名的新文件夹
6. 将下载的文件粘贴到该文件夹
7. 重启 Obsidian
8. 在设置中启用插件

### 方法三：使用 BRAT 插件（测试版插件）

1. 安装 **BRAT** 插件
2. 在 BRAT 设置中添加 GitHub 仓库 URL
3. 点击安装 Beta 版本

## 📚 模板使用方法

### 配置 Templater 插件

1. 安装并启用 Templater 插件
2. 进入 **设置** → **Templater**
3. 设置 **模板文件夹位置** (Template folder location)
4. 将上述模板保存为 `.md` 文件到该文件夹
5. 创建快捷键快速插入模板

### 使用模板创建笔记

#### 方法 1：快捷键
- 设置快捷键（如 `Ctrl/Cmd + N`）
- 按下快捷键自动应用模板

#### 方法 2：命令面板
- 按 `Ctrl/Cmd + P` 打开命令面板
- 输入 "Templater: Create new note from template"
- 选择模板

#### 方法 3：右键菜单
- 在文件浏览器右键
- 选择 "Create new note from template"

## 🌟 插件组合推荐

### 组合 1：知识管理系统
- **Dataview** + **Templater** + **Graph Analysis**
- 适合：研究者、学生、知识工作者

### 组合 2：项目管理
- **Tasks** + **Kanban** + **QuickAdd** + **Calendar**
- 适合：项目经理、团队协作

### 组合 3：内容创作者
- **Templater** + **Daily Notes** + **Publish** + **SEO**
- 适合：博主、作家、内容创作者

### 组合 4：学术研究
- **Zotero Integration** + **Citations** + **Dataview**
- 适合：学术写作、文献管理

## 🔗 参考资源

- [The Must-Have Obsidian Plugins for 2026 - Reddit](https://www.reddit.com/r/ObsidianMD/comments/1r3rhwt/the_musthave_obsidian_plugins_for_2026/)
- [The Best Obsidian Plugins for 2026 - Sébastien Dubois](https://www.dsebastien.net/the-must-have-obsidian-plugins-for-2026/)
- [14 Best Obsidian Plugins in 2026 - Desktop Commander](https://desktopcommander.app/blog/best-obsidian-plugins/)
- [Obsidian Plugin Stats](https://www.obsidianstats.com/)
