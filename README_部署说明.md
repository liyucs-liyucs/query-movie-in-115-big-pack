# 115 电影大包查询 — GitHub Pages 版部署说明

> **已部署上线（2026-12-14）**
> 仓库：https://github.com/liyucs-liyucs/query-movie-in-115-big-pack
> 访问地址：**https://liyucs-liyucs.github.io/query-movie-in-115-big-pack/**
> 数据版本 v20261211-173112，国内可直连（无需梯子），状态 built。

## 这是什么

把查询站搬到 GitHub Pages 静态托管的完整文件包。GitHub Pages 是真正的静态托管，站点只要仓库在就一直在，不存在"应用发布态被平台清除"导致链接失效的问题。

数据版本：v20261211-173112（108 个大包 / 52,132 个作品目录 / 1,741,137 个文件）

## 特点

- **数据分片**：241MB 的索引拆成 4 个分片（69/70/70/33 MB），规避 GitHub Pages 单文件 100MiB 上限
- **本地缓存**：首次打开下载一次，之后同版本零下载、直接读浏览器缓存
- **版本更新**：数据版本变化后自动删除旧缓存、下载新版本
- **功能完整**：与线上版一致——多关键词搜索、目录展开、115 打开、转存、油猴安装助手

## 部署步骤

### 1. 注册 GitHub 账号（如还没有）

访问 github.com 注册，免费。

### 2. 新建仓库

- 点右上角 "+" → "New repository"
- Repository name：填一个英文名，例如 `movie-index-115`
- 选 **Public**（公开，GitHub Pages 免费版要求）
- **不要**勾选 "Initialize this repository with a README"（保持空仓库）
- 点 "Create repository"

### 3. 上传本文件夹里的所有文件

在仓库页面点 "uploading an existing file"（或 "Add file" → "Upload files"），
把本文件夹里的**所有文件**（index.html、manifest.json、meta-*.json、data-*.json、
install.html、115_open_and_find.user.js、tampermonkey_stable.crx、qq_avatar.jpg、使用说明.txt）
一次性拖进去，点 "Commit changes"。

> 注意：`data-*.json` 分片较大（约 70MB 一个），网页上传较慢，请耐心等全部传完再提交。
> 如果网页上传失败，可改用 GitHub Desktop 或 git 命令行推送。

### 4. 开启 GitHub Pages

- 仓库页面点上方 "Settings" 标签
- 左侧栏点 "Pages"
- "Build and deployment" → Source 选 "Deploy from a branch"
- Branch 选 `main`，文件夹选 `/(root)`
- 点 Save

等 1-2 分钟，页面会显示访问地址，形如：
`https://你的用户名.github.io/仓库名/`

把这个链接分享给别人即可。

## 更新数据的方法

以后索引数据更新时：

1. 用 `D:\115ED\tools\build_ghpages.py` 重新生成本包（会生成带新版本号的分片文件）
2. 在 GitHub 仓库里删除旧的 `meta-*.json` 和 `data-*.json` 文件
3. 上传新的分片文件和 manifest.json、index.html
4. 提交后等 1-2 分钟自动生效

因为分片文件名带版本号，用户浏览器会识别为新版本，自动删除旧缓存、下载新数据。

## 关于流量

- 首次访问：下载约 47MB（gzip 压缩后）
- 之后同版本访问：0 下载（读浏览器本地缓存）
- 数据更新后：重新下载一次新版本

GitHub Pages 免费版有 100GB/月的带宽软限制，按 47MB/次计算，可供约 2000 次首次访问，个人或小圈子使用完全够。

## 关于国内访问

- `xxx.github.io` 静态站域名在国内大多可直连访问，一般不需要梯子
- 上传文件到 github.com 仓库时可能较慢，但这是一次性操作
- 如果发现访问不稳，可考虑后续迁移到国内静态托管（需备案/实名）

## 常见问题

**Q：为什么打开后一直在加载？**
A：首次要下载约 47MB 数据，请等进度条走完。之后就快了。

**Q：缓存会不会占很多空间？**
A：浏览器缓存约 241MB（解压后的数据）。清理浏览器数据会清掉缓存，下次需重新下载。

**Q：转存功能为什么要点"在115中打开"没反应？**
A：需要先装好油猴脚本，并在 115 网页版登录账号。点页面底部"首次使用？安装油猴脚本"按引导操作。

---

by: 网上小虫  邮箱 1085638@qq.com
