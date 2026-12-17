# DM (`Septoff21`)

**Quantitative Systems Architect · Systematic Research & AI Engineering Infrastructure**  
**量化系统架构师 · 系统化策略研究与 AI 工程基础设施**

[![Profile & Resume](https://img.shields.io/badge/Profile_%26_Tear--Sheet-septoff21.github.io-2962FF?style=flat-square)](https://septoff21.github.io/)
[![quant-null-bench](https://img.shields.io/badge/Open_Source-quant--null--bench-089981?style=flat-square)](https://github.com/Septoff21/quant-null-bench)
[![ai-engineering-doctrine](https://img.shields.io/badge/Open_Source-ai--engineering--doctrine-1E222D?style=flat-square)](https://github.com/Septoff21/ai-engineering-doctrine)

<br/><br/>

<div align="center">
  <img src="./assets/quant-equity-banner.svg" width="100%" alt="DM Quant Execution & Equity Telemetry" />
</div>

---

### Overview · 简介

Independent quantitative systems builder focused on **FX, precious metals, and US equities** research and execution infrastructure.
My work emphasizes **zero look-ahead leakage**, **conservative broker-measured transaction costs**, **single-use out-of-sample verification**, and **AI-assisted engineering governed by independent audit gates**.

独立量化系统建造者，专注 **外汇、贵金属与美股** 的系统化研究与执行基础设施。核心工程原则：**严格零前视泄漏**、**实测成本压力测试**、**样本外单次验证**，以及 **受独立审查门禁约束的 AI 工程流水线**。

---

### Core Architecture & Systems · 核心系统

| System | Visibility | Scope | Stack |
|---|---|---|---|
| **`DM-MT`** | Private | 33-market FX/Metals/Index strategy factory, 13-gate per-trade judge, 4 MT5 demo forward lines & weekly trade attribution | `Python` `FastAPI` `Vue` `MT5` `SQLite` |
| **`DM-AlgoLab`** | Private | Custom tick-level backtest engine (`114.7M` XAUUSD ticks, `0.00` P&L drift), ablation attribution & strategy registry | `Python` `NumPy` `Parquet` |
| **`EA-LAB` & `Playbook`** | Private | Unified registry of `278` MQL5 Expert Advisors enforced by 16 validation rules and a 65-item development audit standard | `MQL5` `C++ DLL` `Python` |
| **`Trading-System`** | Private | US equities momentum pipeline with dynamic screening, regime filtering, centralized MySQL storage & paper execution | `Python` `moomoo OpenD` `MySQL` |
| **[`quant-null-bench`](https://github.com/Septoff21/quant-null-bench)** | **Public** | Statistical validation toolkit: random-entry null benchmarks, shifted-bar look-ahead canary checks & SHA-256 holdout lock | `Python` `Pytest` |
| **[`ai-engineering-doctrine`](https://github.com/Septoff21/ai-engineering-doctrine)** | **Public** | Separation-of-duties AI engineering playbook & zero-dependency pre-commit guardrail (secret scan, tests & diff audit) | `Python` `Git Hooks` |

> *Proprietary trading rules, factor formulas, and live portfolio configurations remain private.*

---

### Research Closed-Loop Architecture · 研究闭环架构

<div align="center">
  <img src="./assets/research-loop.svg" width="100%" alt="Closed-Loop Quantitative Research Architecture" />
</div>

---

### Public Repositories · 公开仓库

<div align="center">

[![quant-null-bench](https://github-readme-stats.vercel.app/api/pin/?username=Septoff21&repo=quant-null-bench&theme=dark&bg_color=131722&border_color=2A2E39&title_color=2962FF&icon_color=089981&text_color=D1D4DC)](https://github.com/Septoff21/quant-null-bench)&nbsp;&nbsp;[![ai-engineering-doctrine](https://github-readme-stats.vercel.app/api/pin/?username=Septoff21&repo=ai-engineering-doctrine&theme=dark&bg_color=131722&border_color=2A2E39&title_color=2962FF&icon_color=089981&text_color=D1D4DC)](https://github.com/Septoff21/ai-engineering-doctrine)

</div>

---

### Stack & Telemetry · 技术栈与统计

<div align="center">

<img src="https://skillicons.dev/icons?i=python,ts,js,vue,react,fastapi,mysql,sqlite,docker,git,linux&theme=dark" alt="Tech Stack" />

<br/><br/>

<img src="https://github-readme-stats.vercel.app/api?username=Septoff21&theme=dark&bg_color=131722&border_color=2A2E39&title_color=2962FF&icon_color=089981&text_color=D1D4DC&show_icons=true&include_all_commits=true" height="165" alt="GitHub Stats" />
&nbsp;
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Septoff21&theme=dark&bg_color=131722&border_color=2A2E39&title_color=2962FF&text_color=D1D4DC&langs_count=8" height="165" alt="Top Languages" />

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Septoff21/Septoff21/output/github-contribution-grid-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Septoff21/Septoff21/output/github-contribution-grid-snake.svg"/>
  <img alt="Contribution Graph" src="https://raw.githubusercontent.com/Septoff21/Septoff21/output/github-contribution-grid-snake.svg"/>
</picture>

</div>
