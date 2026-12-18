# Year in Review — AI System Design (5M Runners)

## Problem Statement
Design a **Year in Review** feature for a running app with **5 million users** across all global time zones. On **December 31 at local midnight**, every runner opens the app and sees:
1. **Year in Numbers** (total distance, number of runs, personal bests)
2. **A Personalized Story** written by an LLM
3. **A Shareable Social Media Card**

![Year In Review](year-in-review.png)

## 1. Frame
* **Users & Scale:** 5M registered runners (a mix of active runners and dormant/churned accounts) distributed across 24+ time zones.
* **Core Requirements:**
  * Accurate, deterministic stats and share cards.
  * Engaging, factually grounded LLM narratives with **zero hallucinated numbers**.
  * Simultaneous availability at **local midnight** on December 31—never exposed early.
* **Success Metrics:**
  * **0% numerical hallucination rate** in published stories.
  * **Low read latency** at midnight (served from cache/CDN).
  * **Controlled token spend** (avoiding wasted inference on dormant users).
  * **High availability** even during a third-party LLM provider outage.
* **Back-of-the-Envelope Token Estimate:**
  * \~500 input tokens (system prompt + style examples + user stats) and \~200 output tokens per story.
  * Worst-case full generation (all 5M users): **2.5B input tokens** + **1.0B output tokens**.

## 2. Decide

| Component | Needs AI? | Execution Strategy & Timing |
| :--- | :--- | :--- |
| **Year in Numbers** (distance, runs, best times) | **No (Deterministic)** | Continuous incremental aggregation (stream/SQL) throughout the year, finalized at cutoff before Dec 31. |
| **Share Card** (social image) | **No (Deterministic)** | Rendered from static templates populated with finalized stats, pre-generated and pushed to a CDN. |
| **Personalized Story** (narrative text) | **Yes (LLM)** | **Hybrid:** **Batch API** precomputation for active runners; **On-Demand + Exact Cache** for inactive/dormant runners. |

## 3. Design

### Data Flow & Architecture
1. **Offline / Batch Path (Pre-Midnight):**
   * **Stats Pipeline:** `Run Events` → `Stream/Batch Aggregator` → `Stats DB`.
   * **Share Cards:** `Stats DB` → `Card Generator` → `CDN`.
   * **Batch Story Generation:** `Stats DB` → `Time Zone Wave Scheduler` → `Batch LLM API` → `Output Guardrail (Number Check)` → `Story Cache / DB` (tagged with `release_at_utc`).
2. **Online / Midnight Serving Path:**
   * `Mobile App` fetches the static share card directly from the **CDN**.
   * `Mobile App` requests the story through the **API Gateway**, which enforces `now_utc >= release_at_utc`.
   * **Active Users (Cache Hit):** Served immediately from `Story Cache` with zero live LLM latency.
   * **Dormant Users (Cache Miss):** Routed to a **Model Gateway** (protected by circuit breakers and secondary provider fallback) → `Online LLM` → `Output Guardrail` → written to `Story Cache`. If all LLM providers fail, the gateway falls back to a **Template Story**.

## 4. Ship & Operate

* **Pre-Launch Evaluation (Before Dec 31):**
  * Run offline evaluations across diverse user slices: 1-run beginners, marathoners, 0 km dormant accounts, and extreme edge cases.
  * Combine **deterministic exact checks** (verifying every number in the output against `Stats DB`, plus length/format checks) with **AI-as-a-judge** (tone and factual consistency) and human spot checks.
* **New Year's Eve Observability:**
  * **Throughput & Capacity:** Batch completion percentage ahead of each time zone's midnight, live RPS/TPS, and provider rate-limit headroom.
  * **Reliability:** Error rates, timeouts, **MTTD** (Mean Time to Detect), and **MTTR** (Mean Time to Recover).
  * **Quality:** Output guardrail rejection rates (empty responses or numerical mismatches).
* **Fallback Ladder:**
  1. **Precomputed Story Cache** (handles the active majority with zero live LLM dependency).
  2. **Model Gateway Failover** (automatic rerouting to a secondary LLM provider using exponential backoff with jitter).
  3. **Circuit Breaker & Load Shedding** (prevents retry storms and cascading failures during an outage).
  4. **Deterministic Template Fallback** (populates pre-written narrative templates with exact stats so every user still gets an accurate story at midnight).

## Key Design Questions & Answers

### 1. Which parts of the Year in Review need AI, and which don't?
* **Deterministic (No AI):** Computing the annual stats (distance, run counts, personal bests) and rendering the share card. Arithmetic and templated graphics require 100% precision; using an LLM here adds cost and hallucination risk with zero upside.
* **AI (LLM):** Writing the personalized narrative story. Turning structured stats into engaging, human-sounding copy is well suited to an LLM, provided it is strictly constrained to the precomputed numbers.

### 2. Do you generate everything in advance or when each runner opens the app? When does each part run?
Use a **hybrid approach**:
* **Stats & Share Cards:** Aggregated incrementally throughout the year (event-driven or scheduled rollups) and locked before midnight, with cards pushed to the CDN ahead of time.
* **Stories for Active Runners (In Advance):** Precomputed via **Batch API** hours before each time zone's midnight and stored in `Story Cache`.
* **Stories for Inactive/Churned Runners (On Demand + Cached):** Generated only if they actually open the app on Dec 31, then saved to an exact cache so repeat views and shares are instant.

### 3. How do you make sure everything is ready at midnight in every time zone, and that nobody sees theirs too early?
* **Time Zone Waves & Skewed Workloads:** Partition users by local time zone and trigger Batch API jobs several hours ahead of each local midnight to absorb batch turnaround times. Provision rate limits for **skewed workloads**—major population waves (East Asia, Europe, US coasts) dwarf oceanic time zones.
* **Event Time vs. Processing Time:** Aggregate runs by **event time** (when the run occurred in the runner's local time zone), not server processing time. Handle offline mobile sync delays (**stragglers**) either with a clean cutoff (e.g., Dec 30) or by allowing post-sync cache updates.
* **Preventing Early Access:** Store a `release_at_utc` timestamp (the user's local midnight converted to UTC) alongside every precomputed record. Enforce `now_utc >= release_at_utc` on the **server-side API Gateway** so users cannot unlock their Year in Review early by changing their phone's clock.

### 4. How much will the stories cost? Make a rough estimate, and tell me how you'd bring it down.
Assuming \~500 input tokens and \~200 output tokens per runner, generating all 5M stories online would consume **2.5B input tokens** and **1.0B output tokens** (with output tokens typically costing **2–4× more** than input tokens). Using a small, efficient model tier (\~\$0.20–\$1.00 per 1M tokens blended), raw full-catalog online generation would run into the thousands of dollars.

**Four ways to bring the cost down:**
1. **Skip dormant users:** Hybrid on-demand generation eliminates upfront spend on inactive accounts (often 40–60% of the base).
2. **Use Batch APIs (–50%):** Batch endpoints cut both input and output token costs by 50% in exchange for multi-hour turnaround.
3. **Prompt Caching (–75% to –90% on shared prefixes):** Cache the identical system prompt and few-shot examples shared across all 5M requests.
4. **Smaller model + concise output:** Route this straightforward narrative task to a lightweight model and enforce short, no-preamble outputs to minimize expensive output tokens.

### 5. What happens if your LLM provider goes down that night? And how do you stop a story from inventing numbers?
* **Surviving an LLM Outage:**
  * Active users are already insulated because their stories are precomputed in `Story Cache` hours before midnight.
  * For on-demand requests, a **Model Gateway** automatically fails over to a secondary provider, protected by **circuit breakers**, **load shedding**, and **exponential backoff with jitter** to prevent retry storms.
  * If all providers are unreachable, the system immediately falls back to **deterministic narrative templates** filled with the runner's exact stats.
* **Stopping Hallucinated Numbers (Local Factual Consistency):**
  * Pass only the finalized, exact stats in the prompt and explicitly forbid estimation.
  * Set `temperature` to `0` (or near zero) and keep outputs short to reduce drift.
  * Enforce an **Output Guardrail** before caching: a deterministic parser extracts every number in the generated text and verifies it against the input JSON (optionally paired with an NLI/faithfulness check). Any mismatch is rejected and regenerated or routed to the template fallback.

## The Decision You're Least Sure About
**Where to draw the cutoff between "active" (precompute) and "inactive" (on-demand) runners.**
* **Too strict** (e.g., ran in the last 30 days): A viral wave of social shares on New Year's Eve could bring back hundreds of thousands of dormant users at once, creating a sudden spike on the live on-demand LLM path.
* **Too broad** (e.g., opened the app once in the last 12 months): You waste batch compute and token budget generating stories for churned users who never open the app.
* **Mitigation:** Calibrate the threshold using last year's New Year's Eve open rates, and pre-warm on-demand capacity (plus template fallbacks) ahead of the highest-traffic time zones.
