# Obsidian Markdown 操作指南

## 📖 目录

1. [基础语法](#基础语法)
2. [Obsidian 特有功能](#obsidian-特有功能)
3. [高级技巧](#高级技巧)
4. [快捷键](#快捷键)
5. [最佳实践](#最佳实践)

---

## 基础语法

### 标题

```markdown
# 一级标题
## 二级标题
### 三级标题
#### 四级标题
##### 五级标题
###### 六级标题
```

### 文本样式

```markdown
**粗体文本**
*斜体文本*
***粗斜体文本***
~~删除线~~
`行内代码`
==高亮文本==  <!-- Obsidian 特有 -->
```

**效果预览:**
- **粗体文本**
- *斜体文本*
- ***粗斜体文本***
- ~~删除线~~
- `行内代码`
- ==高亮文本==

### 列表

#### 无序列表
```markdown
- 项目 1
- 项目 2
  - 嵌套项目 2.1
  - 嵌套项目 2.2
- 项目 3

或者使用 *
* 项目 A
* 项目 B
```

#### 有序列表
```markdown
1. 第一项
2. 第二项
   1. 嵌套 2.1
   2. 嵌套 2.2
3. 第三项
```

#### 任务列表
```markdown
- [ ] 未完成任务
- [x] 已完成任务
- [ ] 另一个任务
```

### 链接和图片

#### 外部链接
```markdown
[链接文本](https://example.com)
[带标题的链接](https://example.com "鼠标悬停提示")
<https://example.com>  <!-- 自动链接 -->
```

#### 内部链接（Obsidian 特有）
```markdown
[[笔记名称]]  <!-- 链接到另一篇笔记 -->
[[笔记名称|显示文本]]  <!-- 自定义显示文本 -->
[[笔记名称#标题]]  <!-- 链接到特定标题 -->
[[笔记名称#标题|显示文本]]  <!-- 组合使用 -->
```

#### 图片
```markdown
![图片替代文本](图片路径.png)
![[image.png]]  <!-- Obsidian 风格 -->
![[image.png|300]]  <!-- 设置宽度为 300px -->
![[image.png|300x200]]  <!-- 设置宽度和高度 -->
```

### 引用

```markdown
> 这是一段引用
>
> > 嵌套引用
>
> 引用可以包含多个段落
```

**效果:**
> 这是一段引用
>
> > 嵌套引用

### 分割线

```markdown
---
***
___  <!-- 三个或更多连字符、星号、下划线 -->
```

---

## Obsidian 特有功能

### 1. 双向链接（内部链接）

```markdown
<!-- 基础链接 -->
[[我的笔记]]

<!-- 带别名的链接 -->
[[我的笔记|点击这里查看]]

<!-- 链接到标题 -->
[[我的笔记#重要章节]]

<!-- 链接到文本块 -->
[[我的笔记#^block-id]]
```

### 2. 嵌入内容

```markdown
<!-- 嵌入整个笔记 -->
![[其他笔记]]

<!-- 嵌入特定部分 -->
![[其他笔记#章节标题]]

<!-- 嵌入图片 -->
![[screenshot.png]]

<!-- 嵌入视频 -->
![[video.mp4]]

<!-- 嵌入 PDF -->
![[document.pdf]]

<!-- 嵌入音频 -->
![[audio.mp3]]
```

### 3. 标签（Tags）

```markdown
#标签名
#嵌套/标签
#项目/2026/三月

<!-- 示例 -->
今天的任务是 #工作/会议 #重要
```

### 4. 前置元数据（YAML Frontmatter）

```markdown
---
title: 笔记标题
date: 2026-03-09
tags: [标签1, 标签2]
author: 作者名
status: 进行中
---

# 正文开始
```

### 5. 脚注

```markdown
这是一段文本[^1]，需要添加脚注。

[^1]: 这是脚注的内容。
```

**效果:**
这是一段文本[^1]，需要添加脚注。

[^1]: 这是脚注的内容。

### 6. 数学公式

#### 行内公式
```markdown
这是行内公式 $E = mc^2$
```

**效果:** 这是行内公式 $E = mc^2$

#### 块级公式
```markdown
$$
\frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$
```

**效果:**
$$
\frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

### 7. 代码块

#### 基础代码块
```markdown
```
普通代码块
```
```

#### 带语法高亮
```markdown
​```python
def hello_world():
    print("Hello, World!")
​```
```

**效果:**
```python
def hello_world():
    print("Hello, World!")
```

#### 支持的语言
- `python` - Python
- `javascript` / `js` - JavaScript
- `typescript` / `ts` - TypeScript
- `java` - Java
- `cpp` / `c++` - C++
- `c` - C
- `csharp` / `cs` - C#
- `go` - Go
- `rust` - Rust
- `ruby` - Ruby
- `php` - PHP
- `swift` - Swift
- `kotlin` - Kotlin
- `sql` - SQL
- `html` - HTML
- `css` - CSS
- `json` - JSON
- `yaml` / `yml` - YAML
- `markdown` / `md` - Markdown
- `bash` / `shell` - Shell/Bash
- `powershell` - PowerShell
- `diff` - Diff
- 还有更多...

### 8. 表格

```markdown
| 列 1 | 列 2 | 列 3 |
|------|------|------|
| 数据1 | 数据2 | 数据3 |
| 数据4 | 数据5 | 数据6 |

<!-- 对齐方式 -->
| 左对齐 | 居中 | 右对齐 |
|:-------|:----:|-------:|
| 内容   | 内容 | 内容   |
```

**效果:**
| 列 1 | 列 2 | 列 3 |
|------|------|------|
| 数据1 | 数据2 | 数据3 |
| 数据4 | 数据5 | 数据6 |

### 9. Callout（标注框）

```markdown
> [!note] 笔记
> 这是一个笔记标注

> [!tip] 提示
> 这是一个提示

> [!warning] 警告
> 这是一个警告

> [!danger] 危险
> 这是一个危险提示

> [!info] 信息
> 这是一个信息框

> [!todo] 待办
> 这是一个待办事项

> [!success] 成功
> 这是一个成功提示

> [!failure] 失败
> 这是一个失败提示

> [!bug] Bug
> 这是一个 Bug 提示

> [!example] 示例
> 这是一个示例

> [!quote] 引用
> 这是一个引用
```

**效果:**
> [!note] 笔记
> 这是一个笔记标注

> [!tip] 提示
> 这是一个提示

> [!warning] 警告
> 这是一个警告

### 10. 图表（Mermaid）

```markdown
​```mermaid
graph TD
    A[开始] --> B{条件判断}
    B -->|是| C[执行操作1]
    B -->|否| D[执行操作2]
    C --> E[结束]
    D --> E
​```
```

**效果:**
```mermaid
graph TD
    A[开始] --> B{条件判断}
    B -->|是| C[执行操作1]
    B -->|否| D[执行操作2]
    C --> E[结束]
    D --> E
```

更多 Mermaid 图表类型：
- `graph` / `flowchart` - 流程图
- `sequenceDiagram` - 时序图
- `classDiagram` - 类图
- `stateDiagram` - 状态图
- `erDiagram` - ER图
- `gantt` - 甘特图
- `pie` - 饼图
- `mindmap` - 思维导图

---

## 高级技巧

### 1. 多媒体嵌入

#### 嵌入网页
```markdown
<iframe src="https://www.example.com" width="100%" height="400"></iframe>
```

#### 嵌入视频
```markdown
<video controls width="400">
  <source src="video.mp4" type="video/mp4">
</video>
```

#### 嵌入音频
```markdown
<audio controls>
  <source src="audio.mp3" type="audio/mpeg">
</audio>
```

### 2. HTML 标签

Obsidian 支持部分 HTML 标签：

```markdown
<!-- 更改文本颜色 -->
<span style="color: red;">红色文本</span>

<!-- 更改字体大小 -->
<span style="font-size: 20px;">大号文本</span>

<!-- 折叠内容 -->
<details>
<summary>点击展开</summary>

这里是隐藏的内容。

</details>
```

**效果:**
<details>
<summary>点击展开</summary>

这里是隐藏的内容。

</details>

### 3. 快捷文本片段

在 **设置 → 编辑器 → 快捷文本片段** 中配置：

```
# 示例配置
触发词: ;date
替换内容: {{date:YYYY-MM-DD}}

触发词: ;time
替换内容: {{time:HH:mm}}

触发词: ;sign
替换内容: Best regards,<br>Your Name
```

使用时输入 `;date` 然后按 `Tab` 自动展开。

### 4. 自定义 CSS

在仓库的 `.obsidian/snippets/` 文件夹创建 CSS 文件：

```css
/* 自定义样式示例 */
.custom-tag {
    background-color: #ffeb3b;
    padding: 2px 8px;
    border-radius: 4px;
}

/* 更改引用样式 */
blockquote {
    border-left: 4px solid #2196f3;
    background-color: #e3f2fd;
    padding: 10px;
}
```

然后在 **设置 → 外观 → CSS 代码片段** 中启用。

### 5. Dataview 查询

需要安装 **Dataview** 插件：

```markdown
<!-- 列表视图 -->
​```dataview
LIST
FROM "日记"
WHERE date(file.name) >= date(today) - dur(7 days)
​```

<!-- 表格视图 -->
​```dataview
TABLE file.ctime as 创建时间, tags as 标签
FROM "项目"
SORT file.ctime DESC
​```

<!-- 任务视图 -->
​```dataview
TASK
WHERE !completed
SORT due ASC
​```
```

---

## 快捷键

### 基础操作

| 操作 | Windows/Linux | macOS |
|------|---------------|-------|
| **新建笔记** | `Ctrl + N` | `Cmd + N` |
| **快速切换** | `Ctrl + O` | `Cmd + O` |
| **搜索** | `Ctrl + Shift + F` | `Cmd + Shift + F` |
| **命令面板** | `Ctrl + P` | `Cmd + P` |
| **切换编辑/预览** | `Ctrl + E` | `Cmd + E` |
| **保存** | `Ctrl + S` | `Cmd + S` |

### 编辑操作

| 操作 | Windows/Linux | macOS |
|------|---------------|-------|
| **加粗** | `Ctrl + B` | `Cmd + B` |
| **斜体** | `Ctrl + I` | `Cmd + I` |
| **插入链接** | `Ctrl + K` | `Cmd + K` |
| **撤销** | `Ctrl + Z` | `Cmd + Z` |
| **重做** | `Ctrl + Shift + Z` | `Cmd + Shift + Z` |
| **复制** | `Ctrl + C` | `Cmd + C` |
| **粘贴** | `Ctrl + V` | `Cmd + V` |
| **全选** | `Ctrl + A` | `Cmd + A` |

### 导航操作

| 操作 | Windows/Linux | macOS |
|------|---------------|-------|
| **后退** | `Ctrl + Alt + ←` | `Cmd + Opt + ←` |
| **前进** | `Ctrl + Alt + →` | `Cmd + Opt + →` |
| **关闭当前标签** | `Ctrl + W` | `Cmd + W` |
| **切换标签** | `Ctrl + Tab` | `Cmd + Tab` |
| **分屏** | 无默认快捷键 | 无默认快捷键 |

### 自定义快捷键

1. 打开 **设置 → 快捷键**
2. 搜索想要配置的命令
3. 点击右侧的 `x` 清除或输入新的快捷键
4. 按下想要设置的组合键

---

## 最佳实践

### 1. 文件命名规范

✅ **推荐:**
```
2026-03-09-项目会议记录.md
2026-03-09-读书笔记-原子习惯.md
MOC-知识管理系统.md  <!-- MOC = Map of Content -->
```

❌ **不推荐:**
```
新建笔记1.md
无标题.md
20260309.md  <!-- 日期格式不清晰 -->
```

### 2. 文件夹结构

```
仓库根目录/
├── 00-Inbox/          # 快速捕获
├── 01-项目/            # 项目笔记
├── 02-领域/            # 长期领域
├── 03-资源/            # 参考资料
├── 04-归档/            # 已完成项目
├── 05-模板/            # 模板文件
├── 日记/               # 每日笔记
├── 附件/               # 图片和文件
└── MOC/                # 内容地图
```

### 3. 标签使用

```markdown
# 项目/进行中
# 阅读/技术/前端
# 状态/待办
# 优先级/高
```

**建议:**
- ✅ 使用层级标签（如 `项目/进行中`）
- ✅ 保持标签一致性
- ✅ 不要过度使用标签
- ❌ 避免使用过长标签

### 4. 链接策略

```markdown
<!-- 使用双向链接建立知识网络 -->
根据 [[2026-03-08-需求分析]] 文档，我们需要...

<!-- 相关笔记 -->
相关: [[项目A]], [[项目B]]

<!-- 参考 -->
参考: [[2025-最佳实践]], [[技术文档/API设计]]
```

### 5. 元数据管理

```markdown
---
title: 深入理解 JavaScript 异步编程
date: 2026-03-09
tags: [技术, JavaScript, 异步]
status: 完成
type: 技术笔记
author: 你的名字
related: [[JavaScript基础]], [[Promise详解]]
---

# 深入理解 JavaScript 异步编程

## 概述
...
```

### 6. 定期维护

- **每周**: 检查未完成的任务，清理 Inbox
- **每月**: 整理标签，合并相似笔记
- **每季度**: 归档已完成项目，优化文件夹结构

---

## 附录：常用 Markdown 符号速查表

| 符号 | 用途 | 示例 |
|------|------|------|
| `#` | 标题 | `# 一级标题` |
| `**` | 粗体 | `**粗体**` |
| `*` | 斜体 | `*斜体*` |
| `~~` | 删除线 | `~~删除~~` |
| `==` | 高亮 | `==高亮==` |
| `[]` | 链接 | `[文本](url)` |
| `[[]]` | 内部链接 | `[[笔记]]` |
| `![]` | 图片 | `![alt](图片路径)` |
| `![[ ]]` | 嵌入 | `![[笔记]]` |
| `#` | 标签 | `#标签` |
| `-` | 列表 | `- 项目` |
| `1.` | 有序列表 | `1. 项目` |
| `- [ ]` | 任务 | `- [ ] 任务` |
| `>` | 引用 | `> 引用内容` |
| ``` | 代码块 | ``` 代码 ``` |
| `|` | 表格 | `| 列 |` |
| `---` | 分割线 | `---` |
| `$` | 公式 | `$E=mc^2$` |
| `^` | 脚注 | `[^1]` |

---

## 🔗 参考资源

- [Obsidian 官方文档](https://help.obsidian.md/)
- [Markdown 基础语法](https://www.markdownguide.org/)
- [Mermaid 图表文档](https://mermaid.js.org/)
- [Dataview 插件文档](https://blacksmithgu.github.io/obsidian-dataview/)

---

**最后更新**: 2026-03-09
**版本**: 1.0
