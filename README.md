<div align="center">

<!-- Matrix Rain Banner -->
<img src="./assets/matrix-rain.svg" width="100%" alt="Matrix Rain" />

<br/>

<!-- EN/ZH Philosophy Header -->
<img src="./assets/header-text.svg" width="100%" alt="EN/ZH Header" />

<br/>

<!-- JARVIS HUD -->
<img src="./assets/jarvis.svg" width="100%" alt="JARVIS HUD" />

<br/>

<!-- Quant Terminal -->
<img src="./assets/terminal.svg" width="100%" alt="DM Quant Terminal" />

<br/><br/>

[![Interactive MT5 Profile](https://img.shields.io/badge/Interactive_Profile_个人交互主页-26A69A?style=for-the-badge&logo=chartdotjs&logoColor=white)](https://septoff21.github.io/)
&nbsp;
[![AI Guardrails](https://img.shields.io/badge/AI_Engineering_Doctrine-F59E0B?style=for-the-badge&logo=shield&logoColor=080B10)](https://github.com/Septoff21/ai-engineering-doctrine)
&nbsp;
[![Quant Null Bench](https://img.shields.io/badge/Quant_Null_Bench-38BDF8?style=for-the-badge&logo=python&logoColor=080B10)](https://github.com/Septoff21/quant-null-bench)

</div>

<br/>

---

## 📌 公开开源代表仓 · Featured Public Repositories

<div align="center">

[![ai-engineering-doctrine](https://github-readme-stats.vercel.app/api/pin/?username=Septoff21&repo=ai-engineering-doctrine&theme=tokyonight&hide_border=true&bg_color=080B10&title_color=26A69A&icon_color=F59E0B&text_color=E2E8F0)](https://github.com/Septoff21/ai-engineering-doctrine)&nbsp;&nbsp;[![quant-null-bench](https://github-readme-stats.vercel.app/api/pin/?username=Septoff21&repo=quant-null-bench&theme=tokyonight&hide_border=true&bg_color=080B10&title_color=26A69A&icon_color=F59E0B&text_color=E2E8F0)](https://github.com/Septoff21/quant-null-bench)

[![Septoff21.github.io](https://github-readme-stats.vercel.app/api/pin/?username=Septoff21&repo=Septoff21.github.io&theme=tokyonight&hide_border=true&bg_color=080B10&title_color=26A69A&icon_color=F59E0B&text_color=E2E8F0)](https://septoff21.github.io/)

</div>

---

## ⚡ 关于我 · About DM (Septoff21)

> *「如果宇宙是一场实验，AI 是用来维持实验精准度的设备（减熵），而抽象的人类才是那个不断往试管里加未知试剂、试图炸掉实验室的疯狂科学家（增熵）。」*

**中文：** 我不是传统手写码农，而是专门**深度研究怎么用 AI 造复杂系统、同时防止 AI 糊弄人**的独立建造者。平时主要在搭 **MT5 量化策略工厂（33 个外汇/黄金/股指品种）**、**Tick 级回测引擎**，以及一整套让 AI 自己查错、不能自己批作业的自动化工作台。

**English:** I am **DM (Septoff21)** — not a traditional hand-coder, but an **AI-native systems builder** who goes deep on how AI builds, verifies, and fails. I independently build 24/7 MT5 strategy factories, tick-level backtesters, and multi-agent workflows governed by **separation of duties** and **random-entry null controls**.

- **AI 用法核心**：写代码的 AI 绝不自己打分；提交前用脚本硬拦截密钥和未测试代码（*Optimized ≠ Validated*）。
- **量化核心铁律**：不跑 AI 乱写的裸代码、按真实五档成本算账、样本外数据锁死只看一次、每批策略必须跟随机瞎蒙下单对比。

---

## 🏗️ 个人量化研发流水线（通用架构，不含私有策略）

```mermaid
flowchart LR
    M1[("MT5 M1 行情 + 真实点差")] --> F["特征 + 配方组合"]
    F --> L{"24/7 研究循环"}
    L --> J["按笔按 R 判定 · 5 档成本 · 13 道闸门"]
    J --> N["随机瞎蒙对照组 + 样本外锁死"]
    N --> LED[("只增哈希账本")]
    LED --> FWD["MT5 模拟户前向实单 + 每周复盘"]
```

| 系统 | 领域 | 我用它做什么 |
|---|---|---|
| **`DM-MT`** *(Private)* | 量化工厂 | 33 个外汇/黄金/股指品种自动做策略、严格过闸门、模拟前向实单与复盘 |
| **`DM-AlgoLab`** *(Private)* | Tick 引擎 | 自研 1.147 亿条真实 XAUUSD Tick 回测引擎，盈亏自检 0 误差 |
| **`EA-LAB`** *(Private)* | MQL5 审计 | 278 个 MQL5 EA 档案库 + 16 条严格风控审计规则 |
| **`DmClaudePA` & `System-AI`** *(Private)* | AI 中枢 | 个人知识图谱、日报与备份自动化 + 本地 Gemma/Ollama 透明桌面 HUD |
| **[`ai-engineering-doctrine`](https://github.com/Septoff21/ai-engineering-doctrine)** *(Public)* | 开源规范 | “写代码的绝不自己批作业”清单 + 零依赖 Git 提交安检脚本 |
| **[`quant-null-bench`](https://github.com/Septoff21/quant-null-bench)** *(Public)* | 开源工具 | 随机进场对照、未来数据防偷看金丝雀检验、样本外单次锁演示 |

> *注：所有公开仓库与主页仅展示通用工程方法与检验工具，不公开任何具体交易规则与策略秘方。*

---

## 🔧 技术栈 · Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,ts,js,vue,react,fastapi,mysql,sqlite,docker,git,linux&theme=dark" alt="Tech Stack" />

</div>

---

## 📊 Node Telemetry &amp; Entropy Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Septoff21&theme=tokyonight&hide_border=true&bg_color=080B10&title_color=26A69A&icon_color=F59E0B&text_color=E2E8F0&show_icons=true&include_all_commits=true&rank_icon=github" height="170" alt="GitHub Stats" />
&nbsp;
<img src="https://streak-stats.demolab.com/?user=Septoff21&theme=tokyonight&hide_border=true&background=080B10&ring=26A69A&fire=F59E0B&currStreakLabel=E2E8F0&sideLabels=94A3B8&dates=94A3B8" height="170" alt="Streak Stats" />

</div>

<div align="center">

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Septoff21&theme=tokyonight&hide_border=true&layout=compact&bg_color=080B10&title_color=26A69A&text_color=E2E8F0&langs_count=8" alt="Top Languages" />

</div>

---

## 🐍 贡献轨迹 · Contribution Trace

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Septoff21/Septoff21/output/github-contribution-grid-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Septoff21/Septoff21/output/github-contribution-grid-snake.svg"/>
  <img alt="Contribution Snake" src="https://raw.githubusercontent.com/Septoff21/Septoff21/output/github-contribution-grid-snake.svg"/>
</picture>

</div>

---

<details>
<summary>🎵 写代码时宇宙在播放的音乐 · Observer Soundtrack</summary>

<br/>

| `#` | Track | Artist | Vibe |
|:---:|------|--------|------|
| `01` | Time | Hans Zimmer | `#cinematic` `#inception` |
| `02` | First Step | Hans Zimmer | `#interstellar` `#exploration` |
| `03` | Open Eye Signal | Jon Hopkins | `#electronic` `#flow` |
| `04` | Giorgio by Moroder | Daft Punk | `#tech` `#synth` |
| `05` | Dayvan Cowboy | Boards of Canada | `#ambient` `#drift` |
| `06` | Tears in Rain | Vangelis | `#bladerunner` `#existential` |
| `07` | Archangel | Burial | `#dark-electronic` `#night` |
| `08` | An Ending (Ascent) | Brian Eno | `#ambient` `#cosmos` |
| `09` | Awake | Tycho | `#chill` `#deep-focus` |
| `10` | Abiogenesis | Carbon Based Lifeforms | `#scifi` `#origins` |
| `11` | Teardrop | Massive Attack | `#iconic` `#classic` |
| `12` | Ára bátur | Sigur Rós | `#transcendent` |

</details>

<br/>

<div align="center">

<img src="https://komarev.com/ghpvc/?username=Septoff21&style=flat-square&color=26A69A&label=OBSERVER+VIEWS" alt="Profile Views"/>

<br/><br/>

```text
> 宇宙不会停止实验，意识不会停止增熵，AI 不会停止减熵
> NODE SEPTOFF21 · QUANT & AI TERMINAL · OPTIMIZED != VALIDATED
```

</div>
