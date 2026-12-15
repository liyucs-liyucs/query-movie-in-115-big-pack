# 115 电影大包查询 — GitHub Pages 版部署说明

> **已部署上线（2026-12-14）**
> 仓库：https://github.com/liyucs-liyucs/query-movie-in-115-big-pack
> 访问地址：**https://liyucs-liyucs.github.io/query-movie-in-115-big-pack/**
> 数据版本 v20261211-173112，国内可直连（无需梯子），状态 built。
> **2026-12-15 已开启 jsDelivr CDN 加速**：数据拆成 55 个 <8MB 分片，前端优先从
> `cdn.jsdelivr.net` 并行下载（单分片约 2-7 秒，比 github.io 直连的 60 秒快 10 倍以上），
> CDN 失败自动回退 github.io 同源分片。缓存机制不变（同版本零下载）。

## 这是什么

把查询站搬到 GitHub Pages 静态托管的完整文件包。GitHub Pages 是真正的静态托管，站点只要仓库在就一直在，不存在"应用发布态被平台清除"导致链接失效的问题。

数据版本：v20261211-173112（108 个大包 / 52,132 个作品目录 / 1,741,137 个文件）

## 特点

- **jsDelivr CDN 加速**：241MB 索引拆成 55 个 <8MB 分片，前端优先从 `cdn.jsdelivr.net` 并行下载（并发 3 片），单分片 2-7 秒，远快于 github.io 直连（60 秒/片）；CDN 不可用自动回退 github.io 同源分片
- **规避单文件限制**：分片 <8MB，同时满足 GitHub 100MiB 与 jsDelivr 20MB 双重上限
- **本地缓存**：首次打开下载一次，之后同版本零下载、直接读浏览器缓存
- **版本更新**：分片文件名带版本号（URL 即缓存键），数据版本变化后自动删除旧缓存、下载新版本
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
把本文件夹里的**所有文件**（index.html、manifest.json、parts.txt、meta-*.json、chunk-*.json、
install.html、115_open_and_find.user.js、tampermonkey_stable.crx、qq_avatar.jpg、使用说明.txt）
一次性拖进去，点 "Commit changes"。

> 注意：`chunk-*.json` 共 55 个分片（每个 <8MB），文件较多，网页上传请耐心等全部传完再提交。
> 推荐用 git 命令行推送（见下方更新方法），比网页上传更稳。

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

1. 用 `D:\115ED\tools\build_ghpages.py` 重新生成本包（会生成带新版本号的 `chunk-*.json` 分片）
2. 清空 GitHub 仓库里旧的 `chunk-*.json` / `data-*.json` 分片，再传新分片
3. 上传新的 manifest.json、parts.txt、index.html
4. 提交后等 1-2 分钟 Pages 重建；jsDelivr 首次回源约几十秒，之后走 CDN 缓存
5. 新分片用全新文件名（版本号+chunk 前缀），不会继承旧的 CDN 403/缓存

因为分片文件名带版本号，用户浏览器会识别为新版本，自动删除旧缓存、下载新数据。

> **代理提醒**：若本机 Clash 开着，git/gh 需走 `http://127.0.0.1:7897`；直连时先
> `git config --global --unset http.proxy`（https 同理），否则 push 会卡住。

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
