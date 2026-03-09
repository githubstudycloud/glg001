# Obsidian 图片、视频和大文件管理指南

## 📸 图片管理最佳实践

### 方案一：本地存储（推荐给小规模使用）

#### 1.1 文件夹结构
```
你的仓库/
├── 笔记/
│   ├── 工作笔记/
│   └── 个人笔记/
└── 附件/
    ├── 图片/
    │   ├── 2026-03/
    │   └── 2026-04/
    ├── 截图/
    └── 其他/
```

#### 1.2 配置方法
1. 打开 **设置** → **文件与链接**
2. 设置 **附件默认存放路径**: `附件/图片`
3. 选择 **子文件夹格式**: 例如 `YYYY-MM`
4. 设置 **粘贴图片时自动重命名**

#### 1.3 插入图片方式

**方法 1：复制粘贴截图**
```
直接 Ctrl+V 粘贴
自动保存到指定文件夹
```

**方法 2：拖拽图片**
```
从文件管理器拖入
自动复制到附件文件夹
```

**方法 3：Markdown 语法**
```markdown
![图片描述](附件/图片/image.png)
```

**方法 4：内部链接**
```markdown
![[image.png]]
```

#### 1.4 推荐插件
- **Local Images Plus**: 自动下载网页图片到本地
- **Image Toolkit**: 图片查看和编辑增强
- **Paste image rename**: 自动重命名粘贴的图片

---

### 方案二：外部存储（推荐给大量图片）

#### 2.1 使用图床服务
- **GitHub**: 免费稳定，适合公开项目
- **阿里云 OSS**: 速度快，适合国内
- **腾讯云 COS**: 类似 OSS
- **七牛云**: 免费额度较大
- **Imgur**: 免费图床，国外服务

#### 2.2 配置 PicGo + 自定义上传

1. **安装 PicGo**
   ```bash
   # Windows/Mac 下载安装包
   https://github.com/Molunerfinn/PicGo/releases

   # 或使用 npm
   npm install picgo -g
   ```

2. **配置图床**
   - 打开 PicGo
   - 选择图床类型（GitHub/阿里云等）
   - 配置访问密钥和仓库信息

3. **安装 Obsidian 插件**
   - **Image auto upload Plugin**
   - 配置 PicGo 服务器地址（默认 http://127.0.0.1:36677）

4. **使用方法**
   - 截图后直接粘贴
   - 自动上传到图床
   - 自动插入 Markdown 链接

#### 2.3 优缺点对比

| 方案 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| 本地存储 | 完全控制、离线可用 | 占用本地空间、同步慢 | 小规模使用 |
| GitHub | 免费、版本控制 | 国内速度慢 | 开源项目 |
| 云存储 | 速度快、空间大 | 需要付费 | 大量图片 |

---

## 🎥 视频管理方案

### ⚠️ 重要建议：**大视频文件不要存放在仓库内！**

### 方案一：外部链接（推荐）

#### 1.1 视频平台嵌入
```markdown
<!-- YouTube -->
<iframe width="560" height="315" src="https://www.youtube.com/embed/VIDEO_ID"></iframe>

<!-- Bilibili -->
<iframe src="//player.bilibili.com/player.html?bvid=BV_ID" width="560" height="315"></iframe>

<!-- 直接链接 -->
[观看视频](https://www.youtube.com/watch?v=VIDEO_ID)
```

#### 1.2 Obsidian 内嵌视频
```markdown
<!-- 本地视频（小文件） -->
<video controls width="400">
  <source src="附件/视频/video.mp4" type="video/mp4">
</video>

<!-- 外部链接 -->
![](https://example.com/video.mp4)
```

### 方案二：外部存储 + 链接

#### 2.1 网络存储（NAS）
```markdown
[视频文件](file:///NAS/Videos/project-demo.mp4)
```

#### 2.2 云盘存储
- 将视频上传到百度网盘、阿里云盘等
- 在笔记中保存分享链接
- 可配合密码管理

#### 2.3 本地外部文件夹
```
你的仓库/
├── 笔记/
└── 附件 -> 外部链接到 /外部存储/视频/

实际视频位置：
D:\外部存储\视频\
  ├── 教程/
  └── 项目演示/
```

### 方案三：视频笔记插件

#### 推荐插件
1. **Media Extended**
   - 支持在 Obsidian 内播放视频
   - 可以添加时间戳笔记
   - 示例：
     ```markdown
     ![](video.mp4)
     - 00:00 开头
     - 01:23 关键点
     - 05:45 总结
     ```

2. **Video Timestamps**
   - 自动生成视频时间戳
   - 点击跳转到对应时间

3. **Hover YouTube Link**
   - 鼠标悬停预览 YouTube 视频

---

## 🗂️ 大文件管理策略

### 问题：大文件会导致
- ✗ 仓库体积膨胀
- ✗ 同步速度慢
- ✗ Git 操作变慢
- ✗ 占用云同步空间

### 解决方案

#### 方案一：外部文件夹 + 符号链接（Windows/Mac/Linux）

**Windows 示例：**
```powershell
# 创建符号链接
mklink /D "D:\Obsidian\仓库\附件\大文件" "D:\外部存储\大文件"
```

**Mac/Linux 示例：**
```bash
# 创建符号链接
ln -s /外部存储/大文件 /Obsidian/仓库/附件/大文件
```

**优点：**
- 仓库体积小
- 访问速度快
- 可以在 Obsidian 中直接使用

**缺点：**
- 需要手动配置
- 跨平台同步需要重新配置

---

#### 方案二：使用 .gitignore 排除大文件

1. 在仓库根目录创建 `.gitignore`
2. 添加排除规则：

```gitignore
# 排除所有视频
*.mp4
*.avi
*.mov
*.mkv

# 排除特定文件夹
附件/视频/
附件/大型文件/

# 排除大于 50MB 的文件
*.zip
*.rar
*.7z

# 保留图片
!*.png
!*.jpg
!*.jpeg
!*.gif
```

3. **配合 Git LFS（大文件存储）**
   ```bash
   # 安装 Git LFS
   git lfs install

   # 跟踪大文件类型
   git lfs track "*.mp4"
   git lfs track "*.zip"

   # 提交 .gitattributes
   git add .gitattributes
   git commit -m "Configure Git LFS"
   ```

---

#### 方案三：云存储 + 智能链接

| 文件类型 | 推荐存储 | 链接方式 |
|---------|---------|---------|
| 小图片（<1MB） | 本地仓库 | `![[image.png]]` |
| 大图片（>1MB） | 图床 | `![](https://...)` |
| 小视频（<50MB） | 本地 + Git LFS | `<video src="...">` |
| 大视频（>50MB） | 外部/云盘 | `[视频](file:///...)` |
| 压缩包 | 外部/网盘 | `[下载](file:///...)` |
| 文档（PDF等） | 本地仓库 | `[[document.pdf]]` |

---

## 📋 文件大小建议

| 文件类型 | 建议大小 | 存储方式 |
|---------|---------|---------|
| 截图、图标 | < 500KB | ✅ 本地仓库 |
| 照片、插图 | 500KB - 5MB | ✅ 本地仓库或图床 |
| 高清图片 | > 5MB | ⚠️ 图床或外部 |
| 短视频 | < 50MB | ⚠️ 本地 + Git LFS |
| 长视频/教程 | > 50MB | ❌ 外部存储 |
| 压缩包 | 任意 | ❌ 外部存储 |

---

## 🔧 推荐插件清单

### 图片相关
1. **Local Images Plus** - 自动下载网页图片
2. **Image Toolkit** - 图片查看增强
3. **Paste image rename** - 自动重命名
4. **Image auto upload Plugin** - 配合 PicGo 上传

### 视频相关
1. **Media Extended** - 视频播放和笔记
2. **Video Timestamps** - 时间戳管理
3. **Hover YouTube Link** - YouTube 预览

### 文件管理
1. **Obsidian Git** - 版本控制（配合 .gitignore）
2. **Attachment Management** - 附件管理
3. **File Cleaner** - 清理未使用的附件

---

## 💡 最佳实践总结

### ✅ DO（推荐做法）
- ✅ 图片按月份分类存储
- ✅ 使用有意义的文件名（如 `2026-03-09-项目架构图.png`）
- ✅ 定期清理未使用的附件
- ✅ 大文件使用外部存储
- ✅ 使用 Git LFS 管理中等大小文件
- ✅ 为重要视频创建时间戳笔记

### ❌ DON'T（避免做法）
- ❌ 将所有文件堆在一个文件夹
- ❌ 仓库内存储大于 100MB 的视频
- ❌ 不清理无用的附件
- ❌ 使用无意义的文件名（如 `image001.png`）
- ❌ 忽略 .gitignore 配置

---

## 🔗 参考资源

- [Reddit: Best practice for organizing attachments](https://www.reddit.com/r/ObsidianMD/comments/1r2nvy3/best_practice_for_organizing_and_storing/)
- [Obsidian Forum: Image file best practice](https://forum.obsidian.md/t/image-file-best-practice-for-long-term/80112)
- [YouTube: How to Add Images and Media in Obsidian](https://www.youtube.com/watch?v=oy0x7KWXl7Q)
- [HoverNotes: Video Notes Setup Guide](https://hovernotes.io/en/blog/video-notes-obsidian)
- [PicGo GitHub](https://github.com/Molunerfinn/PicGo)
