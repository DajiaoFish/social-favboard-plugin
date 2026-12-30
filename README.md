<h1 align="center">Social-favboard</h1>

<p align="center">
  <a href="https://github.com/DajiaoFish/social-favboard-plugin/releases/latest"><img src="https://img.shields.io/github/v/release/DajiaoFish/social-favboard-plugin?label=release&color=e05d44" alt="release"></a>
  <img src="https://img.shields.io/badge/Obsidian-1.4.0%2B-8A2BE2?logo=obsidian&logoColor=white" alt="Obsidian plugin">
  <img src="https://img.shields.io/github/stars/DajiaoFish/social-favboard-plugin?label=stars&color=fe7d37" alt="stars">
  <img src="https://img.shields.io/github/license/DajiaoFish/social-favboard-plugin?label=license&color=lightgrey" alt="license">
</p>

English | [简体中文](#中文说明)

**No more copying links one at a time.** The videos and posts you've liked or saved on YouTube, TikTok, X, Douyin, Bilibili and Xiaohongshu are written straight onto an Obsidian Canvas board: content from different platforms shares one 2D plane, where you can place it, connect it, sort it into categories, link it and group it however you like. The whole list arrives as cover cards — then drag them around, connect them up, and build your own inspiration library, a wall of raw material, or a mind map. Tap a card and it opens the original video — or the original post — and you're watching it.

(It works together with the browser extension: install **Social-favboard** from the Microsoft Edge Add-ons store, or load the same package manually in Chrome, Brave, Vivaldi and other Chromium browsers — steps are on the [extension page](https://github.com/DajiaoFish/Social-favboard).)

Stay in control of the videos you have saved: they sit on a 2D plane where you can drag them anywhere, sort them into categories and group them however you like — as freely as moving photos around on your desktop — until the collection becomes a video mind map that is entirely your own. Import the videos and posts you've liked or saved on YouTube, TikTok, X, Douyin, Bilibili and Xiaohongshu in bulk as cover cards onto an Obsidian Canvas board. Arrange cards in a non-overlapping grid with covers and metadata, apply keyword auto-grouping and deduplication, and receive favorites via the companion browser extension.

> **This plugin is only half of the tool — it receives, it never fetches.**
> It needs the **Social-favboard browser extension**, which reads your favorites page while you scroll normally.
> Without the extension, the plugin stays empty and no card ever appears.
> Get the extension: [DajiaoFish/Social-favboard](https://github.com/DajiaoFish/Social-favboard)

![How the two halves fit together](docs/architecture.svg)

## What it does

- Listens on `127.0.0.1` (ports 27123–27128) for the browser extension
- Downloads each cover and writes a card: cover, title, author, duration, date saved, original link
- Lays cards out on a Canvas board in a grid with no overlaps
- Optionally sorts them: keyword rules drop cards into named group frames
- Skips items you already collected (dedupe)
- Follows your Obsidian language — English or 简体中文

It does not transcribe videos, does not upload anything, and never touches your login state.

**Keyword auto-grouping** — cards land straight into their group frames, and the frames grow taller when they need to:

![Keyword grouping on the board](docs/preview.png)

**The volume** — hundreds of cards filling the board with zero overlaps:

![Hundreds of cards filling the board](docs/preview-2.jpg)

**Manual mode stays tidy too** — loose cards connected around a topic; dragging and linking are all yours:

![Loose cards connected around a topic](docs/preview-3.png)

**The same board doubles as a moodboard** — screenshots, articles and app references mixed together:

![Screenshots, articles and app references on one board](docs/preview-4.png)

## Requirements

| | |
| --- | --- |
| Obsidian | **desktop** 1.4.0+ — the plugin doesn't run on mobile, but the board still opens there (see below) |
| Browser | Chromium 111+ (Edge / Chrome / Brave / Vivaldi) |
| Extension | **mandatory** → [Social-favboard](https://github.com/DajiaoFish/Social-favboard) |

Desktop only for *collecting*: the plugin opens a local port through Node's `http` module, which mobile Obsidian doesn't provide.

## On mobile

The plugin doesn't run on mobile, and it isn't going to — collecting needs both a desktop Chromium browser and a local port.

**Viewing and rearranging are fine, though.** Cards go into an ordinary `.canvas` file and the covers sit in your vault as plain images, so once the vault syncs (Obsidian Sync, iCloud, Syncthing, whatever you use) the same board opens on your phone: pan, zoom, drag cards, and tap a card's link — it opens the original video in your browser, the same as on desktop. Nothing extra is needed, because a card is just text with a link in it.

What you can't do on mobile is collect. New cards only ever come from your computer.

## Install

**After the community review:** Settings → Community plugins → Browse → search "Social-favboard".

**Manual:**

1. Create `<your vault>/.obsidian/plugins/social-favboard/`
2. Put `main.js`, `manifest.json`, `styles.css` inside — flat, no extra folder level
3. Restart Obsidian → Settings → Community plugins → turn off Restricted mode
4. Enable **Social-favboard**; a film icon appears in the left ribbon

Then install the browser extension — the two halves only work as a pair.

## First run

1. Settings → Social-favboard → **Default board**: a vault-relative path such as `Cards/favorites.canvas`. The board must already exist; the plugin never creates it.
2. Open your favorites page in the browser and scroll. Cards appear as you go.

## Settings worth knowing

| Setting | What it does |
| --- | --- |
| Connection | Whether the extension has paired; restart the receiving port here |
| Collected / Unwritten board queue | Each tab shows the latest 3 items; Refresh resyncs the list from the extension, Write now writes up to 50 per click, Clear queue resets the run, or auto-write new items as they arrive |
| Default board | Target `.canvas`, vault-relative path |
| Cover folder | Where covers go, default `video-covers` |
| Items per sync | Default 30; the rest waits in the queue |
| Card width / per row / gaps | The layout grid |
| Duplicate records | Skip already-collected items; rebuild or clear the record |
| Classification types | Your own topics, each with a name and a colour |

## Optional: the Librarian skill

The plugin's built-in sorting is keyword matching. If you want cards grouped by meaning rather than by words, there's a companion skill, `social-favboard-Librarian`, in the [main repository](https://github.com/DajiaoFish/Social-favboard/tree/main/social-favboard-Librarian) — hand it to an agent that supports skills, and it reads the board, works out the hierarchy, and writes a re-arranged `.canvas` back.

Bring that file in through **Skill output file** in settings. Keyword rules and the skill are both optional; dragging cards yourself works fine too.

## Privacy

Both halves run on your machine. Data travels from your browser to Obsidian over a loopback port (`127.0.0.1`); the extension only reads responses the page already loaded and sends no requests of its own. Nothing goes to a server, and the plugin holds no account or login state for any platform.

## License

MIT © 2026 DajiaoFish

---

## 中文说明

**无需手动逐条粘贴链接。** 油管、TikTok、X、抖音、B站、小红书这些平台上你点过赞、收藏过的作品，跨平台写进 Obsidian 白板，不同平台的不同内容可以在同一个二维平面上摆放、连接、分类、连线、分组。整批导进 Obsidian 白板，变成一张张封面卡片——然后随便拖、随便连，搭成自己的灵感库、一面素材墙，或者一张思维导图。点一下卡片就跳到原视频／原帖，点开直接看。

（搭配浏览器扩展使用：Edge 在加载项商店搜 **Social-favboard** 直接安装；Chrome、Brave、Vivaldi 等其他 Chromium 浏览器用同一份扩展包，手动加载解压后的文件夹即可，步骤见[扩展主页](https://github.com/DajiaoFish/Social-favboard)。）

在二维平面上控制你的收藏视频像拖动桌面上的照片那样随意移动、分类、分组，搭出你自己的视频思维导图。收藏夹画板：把油管、TikTok、X、抖音、B站、小红书这些平台上你点过赞、收藏过的作品，整批整理成白板卡片。浏览器旁路记录视频封面文本信息。

> **这个插件只是一半——它只负责接收，不负责抓取。**
> 必须配合 **Social-favboard 浏览器扩展**使用，扩展负责在你正常往下滑的时候读收藏页。
> 只装插件、不装扩展，白板上永远不会出现任何卡片。
> 扩展地址：[DajiaoFish/Social-favboard](https://github.com/DajiaoFish/Social-favboard)

### 它做什么

- 在 `127.0.0.1` 的 27123–27128 端口等浏览器扩展连进来
- 下载封面，写出一张卡片：封面、标题、作者、时长、收录日期、原帖链接
- 把卡片铺在白板上，网格排布、互不重叠
- 想省事的话可以按关键词规则，让卡片自动落进对应分组框
- 收过的内容自动跳过（去重）
- 界面跟随 Obsidian 语言，中英文自动切换

不做视频转文字，不上传任何内容，不碰你的平台登录态。

**按关键词自动分类**——卡片直接落进对应分组框，框不够高会自己变高：

![按关键词自动分组](docs/preview.png)

**刷出来的量**——几百张卡片铺满白板，互相之间零重叠：

![几百张卡片铺满白板](docs/preview-2.jpg)

**手动模式也不乱**——散卡围绕主题连线，拖动、连接全凭你：

![散卡围绕主题连线](docs/preview-3.png)

**同一块板还能当灵感 moodboard 用**——截图、文章、App 参考混排：

![截图、文章、App 参考混排](docs/preview-4.png)

### 前置要求

| | |
| --- | --- |
| Obsidian | **桌面版** 1.4.0+（插件在手机上跑不起来，但白板照样能打开看，见下文） |
| 浏览器 | Chromium 111+（Edge / Chrome / Brave / Vivaldi） |
| 扩展 | **必须安装** → [Social-favboard](https://github.com/DajiaoFish/Social-favboard) |

只支持桌面版说的是**抓取**：插件要用 Node 的 `http` 模块起本地端口，移动端 Obsidian 没有这个能力。

### 手机端：不能抓取，但能看

插件在手机上不运行，抓取这件事只能在电脑上做——扩展要桌面版 Chromium 浏览器，插件要本地端口，两个条件手机都满足不了。

**但看板和整理是没问题的。** 卡片写进的是普通的 `.canvas` 文件，封面是 vault 里的普通图片；vault 同步过去之后（Obsidian Sync、iCloud、Syncthing，用哪个都行），同一个白板在手机上能打开：缩放、拖动、挪位置都行，点卡片上那句「▶ 打开原视频」，会用手机浏览器打开原视频，和电脑上一样。不需要任何额外插件，因为一张卡片本质就是一段带链接的文字。

手机上做不到的只有一件事：采集。新卡片只会从你的电脑上来。

### 安装

**社区插件审核通过后：** 设置 → 第三方插件 → 浏览 → 搜索 "Social-favboard"。

**手动安装：**

1. 建好 `<你的 vault>/.obsidian/plugins/social-favboard/`
2. 把 `main.js`、`manifest.json`、`styles.css` 放进去，**不要多套一层文件夹**
3. 重开 Obsidian → 设置 → 第三方插件 → 关闭「安全模式」
4. 打开 **Social-favboard** 开关，左侧栏出现胶片图标

然后按主仓库的教程装浏览器扩展——两边必须配套。

### 第一次用

1. 设置 → Social-favboard → **默认写入白板**：填相对 vault 的路径，比如 `卡片/我的收藏.canvas`。这个白板文件必须**已经存在**，插件不会帮你创建。
2. 浏览器打开收藏页，正常往下滑，卡片会陆续出现。

### 主要设置项

| 设置项 | 说明 |
| --- | --- |
| 连接状态 | 扩展是否已配对，可以在这里重启接收端口 |
| 已采集 / 未写入白板队列 | 两个页签各显示最新 3 条；刷新可重新同步扩展的采集清单，立即写入每批最多 50 条，清空队列重置本次采集，或让新采集的内容自动写入 |
| 默认写入白板 | 目标 `.canvas`，填相对 vault 的路径 |
| 封面目录 | 封面存哪，默认 `video-covers` |
| 单次同步上限 | 默认 30，超出的留在队列下次继续 |
| 卡片宽度 / 每行数 / 间距 | 控制网格排布 |
| 去重记录 | 跳过收过的内容，可从白板重建或清空记录 |
| 分类类型 | 自建主题，每个主题一个名字一种颜色 |

### 可选：配合 Librarian Skill

插件自带的分类是关键词匹配。想让卡片按语义而不是按字面归类，主仓库里有一份 `social-favboard-Librarian` Skill（[目录在这里](https://github.com/DajiaoFish/Social-favboard/tree/main/social-favboard-Librarian)）。交给支持 Skill 的 Agent 后，它会读白板、算出层级，再写一份重排好的 `.canvas`。

回到插件设置里，通过 **Skill 输出文件**把那份文件导进来就行。关键词规则和 Skill 都是可选的，全部自己拖也完全能正常用。

### 隐私

两个部件都在你自己电脑上跑。数据从浏览器走回环端口（`127.0.0.1`）到你本机的 Obsidian；扩展只读取页面自己已经加载出来的响应，不额外发请求。没有任何服务器参与，插件也不保存任何平台的账号或登录态。

### 许可

MIT © 2026 DajiaoFish
