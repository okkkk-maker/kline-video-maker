# K-Line Video Maker (V2.0)

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-Open%20Standard-blue.svg)](https://agentskills.io/)
[![Version](https://img.shields.io/badge/Version-2.0.0-brightgreen.svg)](#)
[![Output](https://img.shields.io/badge/Output-HTML5%20%7C%20Remotion%20%2B%20Three.js-orange.svg)](#双轨交付模式)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **万物皆可 K 线** —— 专为 AI Coding Agent / 对话助手打造的 **3D/2.5D 电影级动态 K 线数据叙事短视频制作工坊（Agent Skill）**。  
> Turn financial charts, crypto crashes, market histories, business rises/falls, or biographies into **130 BPM, frame-deterministic 3D vertical data-storytelling videos** via a single self-contained HTML5 studio or a Remotion/Three.js headless pipeline.

---

## 效果预览（Demo Showcase）

> 提示：上传仓库后，可将本 Skill 导出的第 0 帧高清封面与 5–10 秒成片动图放入 `assets/` 目录，取消下方注释即可在 GitHub 主页直接展示效果。

<!--
<p align="center">
  <img src="assets/demo-cover.png" width="260" alt="第 0 帧电影级封面" />
  <img src="assets/demo-preview.gif" width="260" alt="3D K线高燃片段预览" />
</p>
-->

---

## 核心亮点

- **电影级片头与七段式情绪弧线**：第 0 帧即成品封面（支持一键导出 PNG），接 3–8 秒休克倒叙钩子、沉没成本铺垫、狂热造梦、希区柯克式护盾悬疑窒息、阶梯雪崩、冷雨金句升华，以及片尾蒙特卡洛概率云留白。
- **四层物理安全区 UI（1080×1920）**：精准避让抖音 / B站竖屏 / Shorts / Reels 的顶部状态栏与底部互动区；内置 `tabular-nums` 防抖与 Odometer 机械滚轮数字模糊。
- **7 层确定性混合渲染栈 + 时间显微镜**：严格 `t = frameIndex / 30` 帧确定性纯函数（Seeded PRNG），支持 `周K / 日K ↔ 1小时K` 多周期缩放与三档电影运镜（中景巡航 → 贴脸特写 → 宏观环绕）。
- **12 类程序化 VFX（严守“去仙女棒”铁律）**：分形闪电、Voronoi 玻璃碎裂+RGB色散、六边形能量护盾地板、彩虹薄膜泡沫气泡、2.5D/3D 跌幅热力矩阵穿刺墙、冰霜飘雪/斜向冷雨气候层、全屏折射冲击波、蒙特卡洛随机游走扇形等，按标的波动率自适应离散触发。
- **130 BPM 音画协同与“抽真空—核爆”声学反差**：支持拖入本地 BGM 解码同步，无 BGM 时内置 Web Audio 130 BPM 节拍合成器与离散物理音效。
- **“万物皆可 K 线”视角锁死**：不仅支持加密货币、美股/A股、黄金、游戏饰品，也支持人物命运轨迹与商业兴衰，内置非证券题材标尺锁死规则，避免人物传记跑偏成股价走势。

---

## 双轨交付模式

| 交付轨道 | 适用场景 | 交付产物 |
| :--- | :--- | :--- |
| **轨道 A（默认）** | 快速出片、对话内即时预览、调参与导出 | **零依赖单文件 HTML5 3D 制作台**（支持时间轴拖拽、镜头/震动/透视滑块、拖入 BGM、一键导出 MP4/WebM 与第 0 帧高清 PNG） |
| **轨道 B（按需）** | 批量生产、真 WebGL 着色器、离线无损压制 | **Remotion / Three.js + Playwright / FFmpeg 无头渲染工程**（含 TypeScript Schema、12 类 VFX 库与 `crf 18` 导出命令） |

---

## 快速安装与使用

本仓库遵循开放的 **Agent Skills** 目录规范（`SKILL.md` + `references/`），兼容主流 AI 编程工具与智能体平台。

### 方式一：使用 Agent Skills CLI 一键安装（推荐）

运行以下命令即可直接安装：

```bash
npx skills add okkkk-maker/kline-video-maker
```

### 方式二：Claude Code / Cursor / Codex / OpenCode 手动安装

克隆或下载本仓库，将整个 `kline-video-maker` 文件夹放入对应工具的 Skills 目录：

- **Claude Code（全局）**：`~/.claude/skills/kline-video-maker/`
- **Claude Code（项目级）**：`<your-project>/.claude/skills/kline-video-maker/`
- **Cursor / Codex / 其他支持 SKILL.md 的客户端**：放入对应 `.agents/skills/` 或工作区技能目录。

### 方式三：网页端大模型 / 通用 Agent 使用

直接将 `SKILL.md` 导入你的自定义 Skill / System Prompt；当需要搭建 Remotion/Three.js 工程或精确复现 12 类 VFX 与 Schema 时，一并附上 `references/data_viz_video_master_spec_v2.md`。

### 本地运行导出 HTML5 的注意事项

当 AI 为你生成单文件 HTML5 制作台后，如需**拖入本地 BGM 音频或一键离线录制导出视频**，请勿直接 `file://` 双击打开，建议在文件所在目录启动轻量本地服务后用 Chrome / Edge 访问：

```bash
python -m http.server 8737
# 随后浏览器访问 http://localhost:8737/你的文件名.html
```

---

## 示例提示词

安装完成后，直接发送类似需求即可触发（更多模板见 [`examples/sample-prompts.md`](examples/sample-prompts.md)）：

- `帮我用 kline-video-maker 做一个《比特币 2021–2025 周期沉浮》90秒竖屏 3D K线视频制作台，重点突出 519、FTX 暴雷和突破十万美元。`
- `万物皆可K线：帮我做一条《黄仁勋 60 年人生轨迹 K 线》短视频，严格按个人命运指数而不是英伟达股价来画。`
- `请按轨道 B，基于 Remotion + Three.js 搭建一套《纳斯达克 100 历史大崩盘》无头批量渲染脚手架。`

---

## 仓库目录结构

```text
kline-video-maker/
├── SKILL.md                                     # 核心 Skill 定义与 V2.0 导演/渲染 SOP
├── references/
│   └── data_viz_video_master_spec_v2.md         # 完整技术规格书（TS Schema、12 类 VFX、声学量化指标、FFmpeg 导出命令）
├── examples/
│   └── sample-prompts.md                        # 5 大高频题材开箱即用提示词模板
├── assets/                                      # （预留）存放你的成片封面 PNG 与预览 GIF
├── README.md                                    # 项目主页说明
├── LICENSE                                      # MIT 开源协议
└── .gitignore
```

---

## 免责声明

本 Skill 生成的所有 K 线可视化动画、历史事件标注与蒙特卡洛概率模拟**仅用于数据可视化展示、创意叙事与技术研究**，不构成任何证券、加密货币或其他金融产品的投资建议。

## License

本项目基于 [MIT License](LICENSE) 开源，欢迎 Fork、魔改、提交 PR 与分享你的成品案例。
