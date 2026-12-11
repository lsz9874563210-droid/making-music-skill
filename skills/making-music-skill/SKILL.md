---
name: making-music-skill
description: >-
  Use this skill when the user names a song and wants a Douyin (9:16 vertical) music analysis video.
  It produces three style previews of the same song (A minimalist film-editorial, B hand-drawn animated
  narrative, C flowing-lyric player inspired by AMLL and Apple Music lyric videos), lets the user pick one,
  then handles audio (legal free sources, upload, or in-browser tab capture), chord/structure research,
  Chinese commentary on emotion, meaning and easter eggs, Douyin-compliant MP4 export to the Desktop,
  and short copywriting.
---

# Making Music Skill（抖音竖屏音乐解析视频 · 三版风格任选）

用户报出一首歌后，按下面的流程做出同一首歌的三版风格预览，等用户选定一版，再导出抖音可直接上传的 MP4 到桌面。

## 三版风格

| 代号 | 名称 | 适合 | 视觉要点 |
| :--- | :--- | :--- | :--- |
| A | 极简胶片杂志 | 偏乐理讲解 | 深炭黑底、象牙白字、一点暖米金；衬线和弦、黑白小琴键、单条旁白 |
| B | 手绘动画叙事 | 讲歌曲故事 | 笔记本纸张、铅笔线条每秒抖动 8 次；每段一幕小场景；楷体逐字写出歌词；小电车沿时间轴前进 |
| C | 流光歌词 | 氛围向、情绪向 | 灵感来自 GitHub 项目 amll-dev/applemusic-like-lyrics 与抖音 Apple Music 歌词视频：流动取色背景、逐词点亮的滚动歌词、毛玻璃批注卡 |

三版共用一个工坊文件，靠网址参数切换：`?style=film`、`?style=sketch`、`?style=lyric`；加上 `&preview=1&t=秒数` 进入只显示画布的预览模式。

## 工作流

### 第 1 步：确认歌曲与音频
1. 确认**歌名 + 歌手**，默认抖音 `9:16`、`1080×1920`。
2. 音频来源按 [free-audio-sources.md](./references/free-audio-sources.md) 处理：
   - 公有领域、CC 协议或作者开放下载的音频：直接联网找合法直链下载；
   - 商业版权歌曲：请用户上传本地 `.mp3` / `.wav` / `.m4a` / `.ogg` / `.webm`，或在工坊里点“内录音乐”录下正版播放页的标签页音频。不破解加密音频，不抓盗版站。
3. 没拿到音频也可以先做预览，三版都支持无声演示。

### 第 2 步：联网考据（不编造）
核实并整理：官方时长（秒）、调性、BPM、曲式分段、每段和弦循环（标出最有张力的转折和弦），以及每段三条中文批注：
- **情绪**：配器和和声怎样推动情绪；
- **深意**：歌词隐喻与创作背景（只引一句短歌词并配中文意译，不整段照搬歌词）；
- **致敬与彩蛋**：翻唱或采样来源、地域、文学、宗教典故。

另外为手绘版每段写一个 2 到 6 字的**幕名**（`act`），并选一个**场景**（`scene`）：
`window`（车窗内望出去）、`tram`（电车驶过路灯）、`city`（城市天际线）、`track`（铁轨伸向远方）、`dawn`（日出与教堂），可加后缀 `-glow`（路灯光晕）或 `-rain`（下雨）。场景要贴合这一段歌词的画面。

### 第 3 步：生成工坊与三版预览
1. 在工作区新建项目目录，复制两个模板并按歌名改名：
   - [douyin-studio-template.html](./resources/douyin-studio-template.html) → `<song>-douyin-studio.html`
   - [style-preview-template.html](./resources/style-preview-template.html) → `<song>-style-preview.html`
2. 在工坊文件里改写三处数据：
   - `SONG_META`：歌名、歌手、调性、BPM、时长（秒）、流光版取色 `palette`（4 个低饱和色，取自封面或歌曲意象）；
   - `CHORD_LIBRARY`：每个和弦的功能说明、琴键位置 `keys`（以 C 为 0 的半音数，范围 0 到 23）、是否为转折和弦 `accent`；
   - `FULL_SEGMENTS`：每段的起止秒数、和弦、英文短引、中文意译、三条批注、`act`、`scene`。
3. 在预览页里把三个 iframe 和三个按钮的文件名换成新的工坊文件名，`t=` 设为副歌开始的秒数，标题和描述里的歌名一并替换。
4. 遵守 [editorial-style-guide.md](./references/editorial-style-guide.md)：不出现“AI 音乐解析”一类标签，不用霓虹渐变和多卡堆字，每屏只出现一条批注，不出现直角引号和裸露的 Markdown 反引号。
5. 可选：本机有 Python 和 `CPJKU/allin1` 时，运行 [analyze_with_allin1.py](./scripts/analyze_with_allin1.py) 拿到更精确的分段与节拍时间。

### 第 4 步：截图核对，再给用户看预览
1. 用 Edge 或 Chrome 无头模式给三版各截一张图（预览模式，副歌位置），亲自看图检查：文字是否溢出或重叠、英文是否被拦腰断行、手绘场景是否穿帮、是否压到抖音安全区（顶部 140px、右侧 120px、底部 320px）。
   ```powershell
   & "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --disable-gpu --hide-scrollbars --window-size=540,960 --virtual-time-budget=4000 --screenshot="<输出.png>" "file:///<工坊路径>?style=sketch&preview=1&t=<秒数>"
   ```
2. 修好问题后，把预览页的 `file:///` 网址和三张截图一起交给用户，请用户选 A、B 或 C。

### 第 5 步：导出 MP4 到桌面
1. 用户在 Chrome / Edge 打开 `<song>-douyin-studio.html?style=<所选风格>`，载入或内录音频后点“录制导出视频”。新版浏览器会优先直接导出 `.mp4`。
2. 如果导出的是 `.webm`，或抖音提示无法上传，运行 [convert-to-douyin-mp4.ps1](./scripts/convert-to-douyin-mp4.ps1)：
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\convert-to-douyin-mp4.ps1 -InputFile "<webm路径>"
   ```
   脚本会找本机的 `ffmpeg.exe`，转成 `H.264 (yuv420p) + AAC 48kHz 192kbps + 30fps + faststart`，输出到桌面 `<文件名>_抖音版.mp4`。

### 第 6 步：文案与交付检查
1. 给 2 到 3 条 40 字以内（含标点）的发布文案和话题标签，写法见风格规范。
2. 交付前检查：HTML 里没有直角引号和裸露代码块；转码过的话确认桌面文件存在、大小正常、音视频流都在；把本地网址和桌面成品路径发给用户。
