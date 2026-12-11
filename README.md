# making-music-skill

一个用于制作 **抖音 9:16 竖屏音乐深度解析视频** 的 Agent Skill（兼容 Antigravity 与标准 `SKILL.md` 生态）。报出一首歌，先给你三版风格预览，选定一版再导出。

## 三版风格
- **A · 极简胶片杂志**：深炭黑、象牙白、一点暖米金；衬线和弦、黑白小琴键，偏乐理讲解。
- **B · 手绘动画叙事**：笔记本纸张、铅笔线条逐帧抖动，每段一幕小场景，歌词楷体逐字写出，偏讲故事。
- **C · 流光歌词**：灵感来自 GitHub 开源项目 [amll-dev/applemusic-like-lyrics](https://github.com/amll-dev/applemusic-like-lyrics) 和抖音上流行的 Apple Music 歌词视频；流动取色背景、逐词点亮的滚动歌词、毛玻璃批注卡。

三版共用一个离线工坊文件，网址加 `?style=film`、`?style=sketch`、`?style=lyric` 切换；预览页把三版并排同时播放。

## 核心能力
- **音频获取**：优先检索合法免费/公有领域音源；商业歌曲支持用户上传常见音频（MP3/WAV/M4A）或使用工坊内置 **“一键内录音乐”** 无损捕获浏览器播放原声。
- **乐理与人文考据**：自动联网核实歌曲调性、BPM、曲式分段、核心和弦走向（高亮灵魂转折和弦），并整理三维度中文批注：**情绪 / 深意 / 致敬与彩蛋**。
- **极简胶片杂志风渲染**：`1080×1920` 竖屏画布，三版风格都避开抖音 UI 安全区，每屏只出现一条批注。
- **抖音标准 MP4 一键交付至桌面**：优先由新版 Chrome/Edge 直接导出 `.mp4`，并内置 Windows PowerShell 自动转码脚本（`H.264 + AAC + 30fps + faststart`）直接输出到桌面。
- **40 字内去 AI 味抖音文案**：同步生成精炼克制的发布文案与话题标签。

## 目录结构
```text
making-music-skill/
├── README.md
├── LICENSE
└── skills/
    └── making-music-skill/
        ├── SKILL.md
        ├── resources/
        │   ├── douyin-studio-template.html
        │   └── style-preview-template.html
        ├── scripts/
        │   ├── convert-to-douyin-mp4.ps1
        │   └── analyze_with_allin1.py
        └── references/
            ├── editorial-style-guide.md
            └── free-audio-sources.md
```

## 快速安装到 Antigravity
将 `skills/making-music-skill` 目录复制到本机全局技能目录即可生效：
- Windows：`%USERPROFILE%\.gemini\config\skills\making-music-skill`
- macOS / Linux：`~/.gemini/config/skills/making-music-skill`

## 开源致谢
- 曲式与节拍解析思路参考 [CPJKU/allin1](https://github.com/CPJKU/allin1)（MIT）
- 和弦卡片与钢琴键盘视图参考 [ptnghia-j/ChordMiniApp](https://github.com/ptnghia-j/ChordMiniApp)（MIT）
