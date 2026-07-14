# demo-mai · 五星卡视频互动页

一个纯前端（单文件 HTML）的竖屏互动小页面，胶片（REC）风格。从抽卡卡面进入，选择 Side，进入线性视频剧情，边看边通过对话框做「三选一」推进剧情。

## 在线体验 / 本地运行

本项目为纯静态页面，**无需构建、无依赖**。

**方式一：直接双击**
- `five-star-card.html` — 自包含可玩版（推荐直接打开体验）。
- `index.html` — 完整版（卡面 → Side 选择 → 胶片剧情页），Side A 剧情依赖 `assets/` 下的视频。

**方式二：本地起服务（推荐，避免浏览器对本地视频/自动播放的限制）**

```bash
# 在项目根目录执行
python3 -m http.server 8123
# 然后浏览器打开
# http://localhost:8123/index.html
```

## 目录结构

```
.
├── index.html          # 完整版：卡面页 → Side选择页 → 胶片剧情页
├── five-star-card.html # 自包含可玩版
├── 结构说明.md          # 视觉框架、交互逻辑、字幕与选项时间戳等详细设计文档
└── assets/             # 剧情视频（Git LFS 管理）
    ├── video1.mp4
    ├── video2.mp4
    ├── video3.mp4
    ├── video4.mp4
    └── video5.mp4
```

## 交互流程

```
卡面页 ──点右下"体验"──▶ Side选择页(A/B) ──点 Side A──▶ 胶片剧情页
                                                        │
        视频1 →(选项)→ 视频2 →(选项)→ 视频3 →(选项)→ 视频4 →(选项)→ 视频5(终·重播)
```

- **视频区**：进入自动播放（静音兜底以兼容浏览器策略），单视频不循环，播完停末帧。
- **对话流**：左侧米色气泡为角色字幕（按时间戳流式输出），右侧粉色气泡为用户所选选项。
- **对话框**：到达出选项时间戳时发光提示，点击弹出 3 个选项，三选一后推进到下一段视频。

更详细的区域组件、字幕文本与选项时间戳见 [`结构说明.md`](结构说明.md)。

## 关于视频（Git LFS 重要说明）

`assets/*.mp4` 共约 **278MB**，通过 **Git LFS** 存储（其中 `video2.mp4` 超过 GitHub 单文件 100MB 硬限制，必须用 LFS）。

克隆后若发现视频文件只是几十字节的文本指针，说明本机未启用 LFS。请按下述步骤拉取真实视频：

```bash
# 1. 安装 git-lfs（macOS: brew install git-lfs）
git lfs install

# 2. 克隆（或已克隆后补拉）
git clone https://github.com/Timer099/demo-mai.git
# 若已克隆：
git lfs pull
```

> 提示：未安装 LFS 直接 clone 时，Side A 视频将无法播放；`five-star-card.html` 为自包含版，不受影响。

## 技术要点

- 纯 `HTML + CSS + 原生 JS`，单文件、零依赖。
- 状态机驱动：核心状态 `videoIndex(1-5)` + `phase(PLAYING/CHOOSING/ENDED)`。
- 字幕与选项均由 `video` 的 `timeupdate` 事件按 `currentTime` 秒判定，可靠且可回放。
