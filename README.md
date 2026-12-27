<div align="center">

# ⚡ Systematic Price Action Playbook

### A Zero-Fluff, Al Brooks–Style Price Action Operating System for Humans & SLMs

<p>
  <img src="https://img.shields.io/badge/Methodology-Al_Brooks_Price_Action-10B981?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Al Brooks Price Action" />
  <img src="https://img.shields.io/badge/Modules-5_Playbooks-00D4AA?style=for-the-badge&logo=bookstack&logoColor=white" alt="Modules" />
  <img src="https://img.shields.io/badge/Built_For-Traders_%26_SLMs-6366F1?style=for-the-badge&logo=openai&logoColor=white" alt="Built For" />
  <img src="https://img.shields.io/badge/Scope-Multi--Asset_%26_Multi--TF-F59E0B?style=for-the-badge&logo=tradingview&logoColor=white" alt="Scope" />
  <img src="https://img.shields.io/badge/License-MIT-3B82F6?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="MIT License" />
</p>

<p>
  <a href="#-playbook-architecture">Architecture</a> •
  <a href="#-live-decision-engine">Decision Engine</a> •
  <a href="#-dual-mode-usage">Human & SLM Usage</a> •
  <a href="#-core-operating-principles">Core Principles</a> •
  <a href="#-attribution--disclaimer">Attribution</a>
</p>

</div>

---

> [!IMPORTANT]
> **Rooted in the institutional price action philosophy pioneered by Al Brooks:** Markets exist in only two states—**Trending** or **Ranging**—and every bar, breakout, pullback, and reversal is governed by inertia, probability, and institutional order flow. This repository translates that methodology into structured, executable rules stripped of narrative fluff, ready for live chart execution or Small Language Model (SLM) reasoning.

---

## 🧭 Playbook Architecture

The rulebook is organized into **5 sequential modules**. Each file contains operational rules, pre-trade checklists, probability frameworks, and decision trees.

| # | Playbook Module | Core Focus | Key Concepts Covered |
| :-: | :--- | :--- | :--- |
| **01** | [**Trend Mechanics & Patterns**](./01-trend-mechanics-and-patterns.md) | Market Structure & Trend Days | Market duality, bar anatomy, climaxes, vacuum effect, trend lines, channels, swing magnets, and daily trend archetypes. |
| **02** | [**Breakout Dynamics**](./02-breakout-dynamics.md) | Range-to-Trend Transitions | Breakout strength grading, institutional urgency, micro/measuring gaps, failed breakouts, and trap avoidance. |
| **03** | [**Pullbacks, Magnets & Ranges**](./03-pullbacks-magnets-and-ranges.md) | Continuations & Consolidation | 5-stage pullback sequence, double top/bottom flags, MA gap bars, measured moves, stacked magnets, tight ranges, and triangles. |
| **04** | [**Execution, Sizing & Expectancy**](./04-execution-sizing-and-expectancy.md) | Math, Orders & Psychology | Scalp vs. swing mechanics, trader's equation, order types, position sizing, trailing stops, scaling, and discipline. |
| **05** | [**Reversal Structures & Session Rules**](./05-reversal-structures-and-session-playbook.md) | Turning Points & Intraday Timing | Climactic reversals, 3-push wedges, final flags, session-by-session playbooks (open, midday, close), and always-in bias. |

---

## 🧠 Live Decision Engine

GitHub renders the workflow below natively—use it as a high-level mental map before drilling into individual modules:

```mermaid
flowchart TD
    A[📊 Assess Market State] --> B{Trending or Ranging?}

    B -->|Trending| C[Identify Always-In Direction & Channel]
    C --> D{Pullback to Support/Resistance?}
    D -->|Yes| E[Grade Signal Bar + Entry Bar Close]
    D -->|No| F[Wait — Do Not Chase Exhaustion]

    B -->|Trading Range| G{Breakout Attempt Forming?}
    G -->|Strong Follow-Through| H[Enter Breakout or Wait for Pullback Test]
    G -->|Weak / Failing| I[Fade Range Extremes with Reversal Bar]

    E --> J{Positive Trader's Equation & Risk <= 2%?}
    H --> J
    I --> J

    J -->|Yes| K[✅ Execute with Hard Stop & Measured Move Target]
    J -->|No| L[🛑 Pass — Capital Preservation First]
```

---

## ⚙️ Dual-Mode Usage

This repository is engineered to work both as a **desk reference for discretionary price action traders** and as a **structured knowledge base for AI/SLM chart evaluation**.

### 👤 For Discretionary Traders
1. **Pre-Market:** Review [`05-reversal-structures-and-session-playbook.md`](./05-reversal-structures-and-session-playbook.md) to frame session timing, gap context, and always-in direction.
2. **In-Session:** Match the live chart to a regime using [`01-trend-mechanics-and-patterns.md`](./01-trend-mechanics-and-patterns.md) and [`03-pullbacks-magnets-and-ranges.md`](./03-pullbacks-magnets-and-ranges.md).
3. **Pre-Entry Gate:** Run the pre-trade checklists and risk math in [`04-execution-sizing-and-expectancy.md`](./04-execution-sizing-and-expectancy.md) before clicking buy or sell.

### 🤖 For SLMs, LLMs & Trading Agents

<details>
<summary><b>Click to expand: Drop-in System Prompt for SLM / AI Evaluation</b></summary>

```text
You are a disciplined, rule-based price action analyst operating on Al Brooks–style institutional price action principles. Evaluate every chart scenario strictly using the attached playbook files (01 through 05).

For any market scenario provided, output:
1. Market Regime: Trending (Bull/Bear) or Trading Range
2. Always-In Bias & Active Structure: Breakout, Pullback, Channel, Triangle, or Reversal
3. Signal & Entry Bar Validation: Confirm close strength, tails, and follow-through
4. Trade Verdict: LONG, SHORT, or PASS
5. Risk Parameters: Invalidation (Stop), Measured Move Target, and Expectancy Check

Never guess. If context is choppy, two-sided, or lacks confirmation, output PASS.
```

</details>

> [!TIP]
> **Context Window Tip for Small Language Models:** Instead of loading all 5 files into a single prompt, route by regime—load `01` + `02` for breakout scenarios, `03` for pullbacks/ranges, `05` for reversals, and always keep `04` loaded as your risk-management guardrail.

---

## 🎯 Core Operating Principles

* **Inertia Rules:** Trending markets resist reversals; trading ranges resist breakouts. Bet with inertia until proven otherwise.
* **The Close Is Truth:** Mid-bar patterns lie. A signal bar is not valid until it closes, and it is not confirmed until the entry bar follows through.
* **Context Beats Pattern:** The exact same candlestick pattern can be a high-probability entry in a trend and a trap in the middle of a tight range.
* **Trader's Equation Over Win Rate:** Profitability is governed strictly by math:
  $$\text{Expectancy} = (\text{Win \%} \times \text{Avg Win}) - (\text{Loss \%} \times \text{Avg Loss})$$
* **Passing Is a Position:** Avoiding low-probability, two-sided chop protects more capital than hunting marginal setups.

---

## 📌 Attribution & Disclaimer

> [!NOTE]
> **Methodology Lineage:** The price action concepts, bar-by-bar framework, and structural terminology in this repository are inspired by the institutional price action methodology developed and popularized by **Al Brooks**. This is an independent, community-built operational rulebook and is not affiliated with, endorsed by, or officially connected to Al Brooks.

> [!WARNING]
> **Educational Use Only:** Nothing in this repository constitutes financial, investment, or trading advice. Trading futures, equities, options, and derivatives involves substantial risk of loss. Always test rules in a simulated environment and calibrate stop distances to current market volatility.

Released under the **MIT License** — free to fork, adapt, and integrate into your personal trading workflow or AI tooling.

<div align="center">
  <br />
  <sub>Built for disciplined execution • Trade what the chart shows, not what you hope</sub>
</div>
