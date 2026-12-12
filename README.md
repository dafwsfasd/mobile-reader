# Pocket Reader

**Live:** https://dafwsfasd.github.io/mobile-reader/

Pocket Reader is a browser-based reader for PDF, Markdown, HTML and plain text on phones and iPads. It highlights one line at a time, reads text aloud, and remembers where you stopped. The interface follows your browser language on first open, and you can switch between English and Chinese at any time.

Files stay in your browser and are never uploaded. To translate or ask AI about a passage, use your own DeepSeek API key; it is stored only in your browser.

# 随身阅读

在手机和 iPad 的浏览器里阅读本地文件的单页网页。

- 打开设备上的 PDF、Markdown、HTML、TXT 文件；文件只在浏览器里读取，不上传。
- 逐行高亮、朗读（浏览器自带语音）、调节语速。
- 选中文字翻译 / 提问，使用你自己的 DeepSeek API key：key 只保存在你这台设备的浏览器本地存储里，不在本仓库中。

## 字体与授权

- 内置 **iA Writer Quattro S**（Regular、Bold）：Copyright 2017 IBM Corp. and iA Inc.，采用 SIL Open Font License 1.1 授权，以原样嵌入网页，未作修改。
- 其他字体（例如方正屏显雅宋）**不随网页分发**。需要时由使用者在自己的设备上「导入字体文件」，字体只保存在该设备的浏览器本地存储里，不会上传。

## 网页文章

在首页或 ⋯ 菜单选择「打开网址」，粘贴网址或分享文字。网址经过作者自建的 Cloudflare 中转服务抓取，中转不记录网址。需要登录的网站不支持。提取后的文章会缓存在本机，可在「最近打开」离线继续阅读。

## iOS 快捷指令「用随身阅读打开」

1. 新建快捷指令，在详细信息里开启「在共享表单中显示」，接收类型选择「URL」和「文本」。
2. 添加「URL 编码」动作，编码快捷指令的输入。
3. 添加「打开 URL」动作，地址填写 `https://dafwsfasd.github.io/mobile-reader/#url=`，后面接编码结果。

## Web articles

Choose Open URL on the home page or in the ⋯ menu and paste a URL or shared text. The URL passes through the author's self-hosted Cloudflare proxy to fetch the page. The proxy does not log URLs. Sites requiring login are unsupported. Extracted articles are cached locally for offline reading from Recently opened.

## iOS shortcut “Open in Pocket Reader”

1. Create a shortcut, enable Show in Share Sheet in its details, and accept URLs and Text.
2. Add URL Encode and encode the shortcut input.
3. Add Open URLs with `https://dafwsfasd.github.io/mobile-reader/#url=` followed by the encoded result.

## 云端收藏夹

在设置的「云端收藏」里输入同步密钥，再从首页打开「收藏夹」，或在阅读网页时点 ☆ 收藏。可以新建文件夹、重命名、移动和删除收藏，阅读位置也会同步。收藏正文和文件夹存于作者自己的 Cloudflare D1，通过同步密钥访问。每台设备输入一次密钥，密钥只保存在当前设备的浏览器和 Cloudflare 配置里。本机看过的收藏可离线阅读，修改收藏需要联网。

## Cloud library

Enter your sync key under Cloud library in settings, then open Library from the home page or tap ☆ while reading a web article. Create folders, rename, move or remove saved articles, and sync reading positions across devices. Article content and folders are stored in the author's own Cloudflare D1 database and accessed with a sync key. Enter the key once per device. It stays in that browser and in Cloudflare configuration. Articles previously read on a device remain available offline. Library changes require an internet connection.

## 存进 Obsidian 与导出备份

阅读网页时，在 ⋯ 菜单选择「存进 Obsidian」可预览 Markdown，再复制并打开 Obsidian，或下载单篇 .md。收藏夹文章的 ⋯ 菜单也提供此入口。设置里可指定 vault 和存放文件夹，默认路径为 `resource/collection/clippings`。已设置 DeepSeek key 时，可手动生成并编辑摘要。设置 → 云端收藏 →「导出全部为 Markdown」会将全部收藏按文件夹打包为 ZIP，包含正文和 Clippings frontmatter。导出可取消，失败文章会列出标题。

## Save to Obsidian and export backups

Choose Save to Obsidian from a web article's ⋯ menu or a saved article's menu to preview Markdown, copy it and open Obsidian, or download a single .md file. Configure the vault and destination folder in settings. The default folder is `resource/collection/clippings`. With a DeepSeek key configured, you can manually generate and edit a summary. Under Cloud library in settings, Export all as Markdown downloads a ZIP organized by folder with article content and Clippings frontmatter. Export can be cancelled, and failed articles are listed by title.
