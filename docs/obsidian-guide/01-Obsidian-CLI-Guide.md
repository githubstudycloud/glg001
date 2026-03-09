# Obsidian CLI 完全指南

## 📍 官方和社区 CLI 工具

### 1. 官方 Obsidian CLI
- **Git 地址**: [obsidian.md/cli](https://obsidian.md/cli)
- **说明**: Obsidian 官方命令行工具，可以编程方式操作 Obsidian
- **特点**: 命令行中可以完成 Obsidian 内的所有操作

### 2. 社区 CLI 工具

#### Yakitrak/notesmd-cli (推荐)
- **Git 地址**: https://github.com/Yakitrak/notesmd-cli
- **语言**: Go
- **功能**:
  - 打开笔记
  - 搜索笔记
  - 列出笔记
  - 移动笔记
  - 创建笔记
  - 更新笔记

#### Bip901/obsidian-cli
- **Git 地址**: https://github.com/Bip901/obsidian-cli
- **功能**:
  - 列出 Obsidian 仓库
  - 从命令行打开文件夹作为仓库
  - 常用命令: `obsidian ls -l`

#### obsidian-cli-inspector
- **Git 地址**: https://aur.archlinux.org/packages/obsidian-cli-inspector-git
- **特点**: 本地优先的 CLI/TUI 工具
- **功能**: 索引和查询 Obsidian 仓库

## 📦 安装方法

### 官方 CLI 安装

```bash
# 访问官方页面获取最新安装命令
# https://obsidian.md/cli

# 使用 npm 安装（如果支持）
npm install -g @obsidian/cli

# 或使用其他包管理器
```

### notesmd-cli 安装（社区推荐）

```bash
# 方法 1: 使用 Go 安装
go install github.com/Yakitrak/notesmd-cli@latest

# 方法 2: 从 GitHub 下载二进制文件
# 访问 https://github.com/Yakitrak/notesmd-cli/releases
# 下载对应平台的版本

# 方法 3: 克隆源码编译
git clone https://github.com/Yakitrak/notesmd-cli.git
cd notesmd-cli
go build
```

### Bip901/obsidian-cli 安装

```bash
# 克隆仓库
git clone https://github.com/Bip901/obsidian-cli.git

# 按照仓库内的 README 安装
```

## 🚀 使用指南

### notesmd-cli 基本命令

```bash
# 打开笔记
notesmd open "笔记名称"

# 搜索笔记
notesmd search "关键词"

# 列出所有笔记
notesmd list

# 创建新笔记
notesmd create "新笔记名称"

# 移动笔记
notesmd move "旧路径" "新路径"

# 更新笔记
notesmd update "笔记名称" --content "新内容"
```

### Bip901/obsidian-cli 基本命令

```bash
# 列出所有仓库
obsidian ls -l

# 打开仓库
obsidian open /path/to/vault

# 创建新笔记
obsidian new "笔记标题"
```

## 💡 使用场景

1. **自动化脚本**: 结合 shell 脚本批量处理笔记
2. **快速操作**: 不打开 Obsidian 界面快速查找信息
3. **CI/CD 集成**: 自动化发布笔记到博客或其他平台
4. **备份管理**: 定期备份和同步笔记
5. **批量重命名**: 批量修改笔记名称或移动位置

## 🔗 参考资源

- [Obsidian 官方 CLI](https://obsidian.md/cli)
- [Yakitrak/notesmd-cli GitHub](https://github.com/Yakitrak/notesmd-cli)
- [Bip901/obsidian-cli GitHub](https://github.com/Bip901/obsidian-cli)
- [Reddit: Must-Have Obsidian Plugins 2026](https://www.reddit.com/r/ObsidianMD/comments/1r3rhwt/the_musthave_obsidian_plugins_for_2026/)
