# WorldMonitor — Intelligence Platform Report

> **Date:** February 2026
> **Purpose:** Platform analysis, AI pipeline deep-dive, and strategic recommendations

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [The Problem It Solves](#2-the-problem-it-solves)
3. [Platform Variants](#3-platform-variants)
4. [The Interactive Map — What You See](#4-the-interactive-map--what-you-see)
5. [Data Layers — What Gets Plotted on the Map](#5-data-layers--what-gets-plotted-on-the-map)
6. [How Data Is Collected — All Data Sources](#6-how-data-is-collected--all-data-sources)
7. [News Intelligence — How Articles Are Processed](#7-news-intelligence--how-articles-are-processed)
8. [The AI Pipeline — Most Important Section](#8-the-ai-pipeline--most-important-section)
9. [How AI Decides What Matters — The Intelligence Engine](#9-how-ai-decides-what-matters--the-intelligence-engine)
10. [Signal Intelligence — 12 Types of Alerts](#10-signal-intelligence--12-types-of-alerts)
11. [Country Instability Index (CII)](#11-country-instability-index-cii)
12. [Technical Architecture & Stack](#12-technical-architecture--stack)
13. [API Endpoints — The Backend Layer](#13-api-endpoints--the-backend-layer)
14. [Security & Reliability — How It Stays Up](#14-security--reliability--how-it-stays-up)
15. [Desktop App (Tauri)](#15-desktop-app-tauri)
16. [Why This Platform Is Impressive](#16-why-this-platform-is-impressive)
17. [Strategic Recommendations for Our Organisation](#17-strategic-recommendations-for-our-organisation)
18. [Recommended AI Models to Use](#18-recommended-ai-models-to-use)
19. [Priority Data Sources to Start With](#19-priority-data-sources-to-start-with)
20. [Roadmap & What's Next](#20-roadmap--whats-next)

---

## 1. Executive Summary

**WorldMonitor** is a free, open-source, real-time global intelligence dashboard — think of it as Google Maps crossed with a news aggregator, powered by AI, built specifically for tracking what is happening in the world: wars, military movements, cyber attacks, natural disasters, market crashes, infrastructure outages, and more — all on a single screen, updated every few minutes, for free.

![WorldMonitor Dashboard](https://raw.githubusercontent.com/koala73/worldmonitor/main/new-world-monitor.png)

**Built by:** Elie Habib (solo developer)
**Open Source:** Yes — AGPL v3 licence on GitHub
**Live at:** [worldmonitor.app](https://worldmonitor.app)
**Tech Stack:** TypeScript, Vite, deck.gl, MapLibre GL, Tauri
**Version:** 2.5.1

[![GitHub Stars](https://img.shields.io/github/stars/koala73/worldmonitor?style=social)](https://github.com/koala73/worldmonitor)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)

**One sentence summary:** WorldMonitor is what you get when you replace 50 different analyst tools, 100 news tabs, and 10 different government data portals with one intelligent, AI-powered dashboard that does the wa tching, reading, correlating, and alerting for you — completely free.

---

## 2. The Problem It Solves

Before tools like this existed, anyone trying to monitor global events had to:

| The Old Way (Painful) | The WorldMonitor Way |
|---|---|
| Open 50+ news websites manually | 150+ sources aggregated automatically |
| No map context for news events | Interactive 3D globe with 35+ data layers |
| No idea if a story is escalating or dying | AI velocity detection flags rising stories |
| Expensive OSINT tools costing thousands/month | 100% free and open-source |
| News arrives without financial context | Markets, prediction markets, and news on one screen |
| Flat 2D maps with no intelligence | WebGL 3D globe with military, conflict, and infrastructure data |
| Cloud-only AI requiring API subscriptions | Local AI support — your data never leaves your machine |
| Web-only tools | Native desktop app for macOS, Windows, and Linux |

**The core insight:** Information scattered across 100 places is useless. Information correlated, clustered, scored, and surfaced in one place is intelligence.

---

## 3. Platform Variants

WorldMonitor runs **three specialised dashboards from a single codebase**. Think of it like one engine powering three different cars — you switch between them with one click in the header.

| Variant | URL | Who It's For | Focus Areas |
|---|---|---|---|
| **World Monitor** | worldmonitor.app | Geopolitical analysts, OSINT researchers, journalists | Wars, military bases, conflicts, infrastructure, sanctions, nuclear facilities |
| **Tech Monitor** | tech.worldmonitor.app | Tech investors, startup ecosystem watchers | AI startups, cloud regions, cybersecurity, tech company HQs, accelerators |
| **Finance Monitor** | finance.worldmonitor.app | Traders, economists, policy analysts | 92 stock exchanges, 13 central banks, 19 financial centres, Gulf FDI tracking |

The fact that one person built three production-grade intelligence dashboards from a single codebase says a lot about the architecture's quality.

---

## 4. The Interactive Map — What You See

The centrepiece of WorldMonitor is its **3D interactive globe** — not a flat map, but a rotatable WebGL-rendered Earth that can display thousands of data points simultaneously at 60 frames per second without lagging.

### Map Modes

| Mode | Technology | Best For |
|---|---|---|
| 3D Globe (Desktop) | deck.gl + MapLibre GL (WebGL) | Full situational awareness, desktop monitoring |
| Flat Map (Mobile) | D3.js + TopoJSON (SVG) | Battery-efficient mobile browsing |

### Navigation Features

- **8 regional preset views** — Global, Americas, Europe, MENA, Asia, Africa, Oceania, Latin America — jump instantly to any region
- **Time filtering** — filter events to last 1h, 6h, 24h, 48h, or 7 days
- **URL state sharing** — your exact map view (position, zoom, layers, time range) is encoded in the URL. Share a link and your colleague sees exactly what you see
- **Smart clustering** — when zoomed out, hundreds of nearby markers merge into a single badge showing the count. Zoom in and they expand
- **Zoom-adaptive opacity** — markers fade in as you zoom in, keeping the view clean at global scale and detailed at street level

### Example Shareable URL

```
https://worldmonitor.app/?lat=20.0&lon=-1.0&zoom=1.0&view=global
&timeRange=7d&layers=conflicts,bases,hotspots,nuclear,sanctions,
weather,economic,waterways,outages,military,natural
```

Everything about what you are looking at is encoded right in the URL.

---

## 5. Data Layers — What Gets Plotted on the Map

WorldMonitor has **35+ toggleable data layers** organised into categories. Toggle any layer on or off — when off, no API call is made, saving bandwidth and rate limits.

### Geopolitical Layers

| Layer | What It Shows | Data Source |
|---|---|---|
| **Conflicts** | Active war zones with escalation tracking | UCDP + ACLED |
| **Hotspots** | Intelligence hotspots scored by live news volume | Internal keyword correlation |
| **Sanctions** | Countries under economic sanctions regimes | Static curated data |
| **Protests** | Civil unrest events (riots sorted first) | ACLED + GDELT (deduplicated) |

### Military & Strategic Layers

| Layer | What It Shows | Data Source |
|---|---|---|
| **Military Bases** | 220+ global installations (US, NATO, Russia, China, 9 operators) | Static curated database |
| **Nuclear Facilities** | Power plants, weapons labs, enrichment sites | Static curated database |
| **Gamma Irradiators** | IAEA-tracked Category 1–3 radiation sources | Static curated database |
| **APT Cyber Groups** | State-sponsored hacker groups with geographic attribution | Static curated database |
| **Spaceports** | 12 major launch facilities (NASA, SpaceX, Roscosmos, CNSA, ESA) | Static curated database |
| **Critical Minerals** | Lithium, cobalt, rare earth deposits | Static curated database |
| **Military Flights** | Live military aircraft positions | OpenSky Network (ADS-B) |
| **Naval Vessels** | Live ship positions in strategic waterways | AISStream.io (WebSocket) |

### Infrastructure Layers

| Layer | What It Shows | Data Source |
|---|---|---|
| **Undersea Cables** | 55 submarine fibre routes + cable repair ships | Static + NGA navigational warnings |
| **Pipelines** | 88 oil & gas pipelines across all continents | Static curated database |
| **Internet Outages** | Real-time network disruptions | Cloudflare Radar |
| **AI Datacenters** | 111 major AI compute clusters (≥10,000 GPUs) | Static curated database |
| **Strategic Ports** | 83 ports: container, oil, LNG, naval, bulk | Static curated database |

### Natural Events Layers

| Layer | What It Shows | Data Source |
|---|---|---|
| **Natural** | Earthquakes M4.5+, storms, wildfires, volcanoes, floods | USGS + NASA EONET + GDACS |
| **Weather** | Severe weather warnings and alerts | NWS (National Weather Service) |
| **Satellite Fires** | NASA VIIRS thermal hotspots | NASA FIRMS |

### Economic Layers

| Layer | What It Shows | Data Source |
|---|---|---|
| **Economic** | FRED indicators, EIA oil analytics, US federal spending | FRED + EIA + USASpending.gov |
| **Waterways** | Strategic chokepoints (Strait of Hormuz, Suez Canal, etc.) | Static curated data |

---

## 6. How Data Is Collected — All Data Sources

This is the full data pipeline input. Every single source WorldMonitor uses, what it provides, and whether an API key is required:

### News & Media

| Source | What It Provides | Key Required |
|---|---|---|
| **RSS2JSON (proxy)** | Parses 150+ RSS feeds from BBC, Reuters, AP, Al Jazeera, TASS, Xinhua, Bellingcat, RAND, IAEA, WHO, Pentagon, White House, and more | No |
| **YouTube IFrame API** | 8 live news streams auto-discovered every 5 minutes | No |
| **19 Live Webcams** | Real-time streams from geopolitical hotspots | No |

### Geopolitical & Military

| Source | What It Provides | Key Required |
|---|---|---|
| **ACLED** | Armed conflict & protest data (human-verified, academic grade) | Yes (free registration) |
| **GDELT Geo** | News-derived event geolocation | No |
| **GDELT Doc** | Topic-based intelligence feeds (military, cyber, nuclear, sanctions) | No |
| **OpenSky Network** | Military aircraft tracking via ADS-B transponders | Yes (free + OAuth2 relay) |
| **AISStream.io** | Live vessel positions via maritime AIS transponders | Yes (relay) |
| **Wingbits** | Aircraft enrichment: owner, operator, aircraft type, manufacturer | Yes (free) |

### Natural Events & Infrastructure

| Source | What It Provides | Key Required |
|---|---|---|
| **USGS** | Earthquake feed (M4.5+ global) | No |
| **NASA EONET** | Natural events: storms, wildfires, volcanoes, floods | No |
| **NASA FIRMS** | Satellite fire/thermal hotspot detection (VIIRS) | No |
| **GDACS** | UN disaster alert system: red/orange/green severity alerts | No |
| **NWS** | US National Weather Service severe weather alerts | No |
| **Cloudflare Radar** | Internet outage detection (BGP-level disruptions) | Yes (free) |
| **FAA NASSTATUS** | US airport delay and ground stop status | No |

### Markets & Economics

| Source | What It Provides | Key Required |
|---|---|---|
| **Finnhub** | Stock quotes — primary source | Yes (free) |
| **Yahoo Finance** | Stock indices & commodities — backup source | No |
| **CoinGecko** | Cryptocurrency: BTC, ETH, SOL prices | No |
| **FRED** (Federal Reserve) | Economic indicators, interest rates, bond yields | No |
| **EIA** | WTI/Brent oil prices, US production, US inventory | Yes (free) |
| **USASpending.gov** | US federal government contracts & awards | No |
| **Polymarket** | Prediction market probabilities for geopolitical events | No |

### Key Insight for Our Organisation

> **The majority of the data sources are completely free.** The tool delivers enterprise-grade intelligence using entirely public APIs. The only paid components are optional enrichments. This is the key reason it is 100% free to run.

---

## 7. News Intelligence — How Articles Are Processed

Raw RSS feeds are noise. WorldMonitor turns noise into signal through a multi-step pipeline:

### Step 1 — Fetch & Parse

150+ RSS feeds are fetched every 5 minutes through a proxy server (to avoid CORS browser restrictions). Each article gets: headline, source, publication time, URL, category.

### Step 2 — Jaccard Similarity Clustering

Think of this like a smart duplicate detector. When 5 outlets all report "Iran fires missiles," instead of showing 5 separate articles, the system groups them into one cluster. The algorithm:

```
Similarity = (words in common) ÷ (total unique words)

If similarity ≥ 0.5 → articles are about the same story → group them
```

An inverted-index optimisation reduces computation from ~10,000 comparisons to ~500 per cycle. The most authoritative source (Reuters > BBC > blogger) becomes the headline.

### Step 3 — Source Tier Ranking

All sources are ranked by authority:

| Tier | Examples | Characteristics |
|---|---|---|
| **Tier 1** | Reuters, AP, Bloomberg, Pentagon, White House | Wire services + official government — fastest, most reliable |
| **Tier 2** | BBC, Guardian, Al Jazeera, CNBC, Financial Times | Major outlets — high editorial standards |
| **Tier 3** | Defense One, Bellingcat, Foreign Policy, MIT Tech Review | Domain specialists — deep expertise |
| **Tier 4** | Hacker News, aggregators | Useful signal but needs corroboration |

When multiple sources cover the same story, the **lowest tier number wins** the primary headline slot.

### Step 4 — Propaganda Risk Flagging

Sources with known state affiliations are visually flagged so users can calibrate their trust:

| Source | Risk Level | State Affiliation |
|---|---|---|
| Xinhua | ⚠ High | China (CCP) |
| TASS | ⚠ High | Russia |
| RT | ⚠ High | Russia (registered foreign agent in US) |
| PressTV | ⚠ High | Iran |
| Al Jazeera | ! Medium | Qatar (government funded) |

They are included — not filtered — because what state media reports (and what it omits) is itself intelligence.

### Step 5 — Velocity Analysis

Each story cluster tracks how fast it is spreading:

| Level | Trigger | Meaning |
|---|---|---|
| **Normal** | < 3 sources/hour | Routine coverage |
| **Elevated** | 3–6 sources/hour | Story gaining traction |
| **Spike** | > 6 sources/hour | Breaking story accelerating across media |

### Step 6 — Sentiment Scoring

Headlines are scored against word lists:
- **Negative:** war, attack, killed, crisis, crash, invasion, missile, terror, sanctions
- **Positive:** peace, deal, agreement, breakthrough, recovery, ceasefire, treaty

---

## 8. The AI Pipeline — Most Important Section

This section is the most critical for our organisation's planning. WorldMonitor uses AI at multiple levels with a clever fallback architecture that ensures AI is always available regardless of API availability or cost.

### The AI Fallback Chain (Most Important Design Pattern)

```

        │
        ▼
┌───────────────────┐
│  1. Ollama/       │  Local model running on user's own machine
│     LM Studio     │  No API key, no cost, no data leaves device
│  (LOCAL — FIRST)  │  Default: llama3.1:8b
└────────┬──────────┘
         │ If unavailable or desktop app not used
         ▼
┌───────────────────┐
│  2. Groq API      │  Cloud inference — Llama 3.3 70B
│  (CLOUD — FAST)   │  ~2 second response time
│                   │  Free tier available
└────────┬──────────┘
         │ If rate-limited or unavailable (5-second timeout)
         ▼
┌───────────────────┐
│  3. OpenRouter    │  Cloud inference — Llama 3.3 70B
│  (CLOUD —         │  Multi-provider fallback router
│   FALLBACK)       │  ~3 second response time
└────────┬──────────┘
         │ If unavailable (5-second timeout)
         ▼
┌───────────────────┐
│  4. Browser T5    │  Runs INSIDE the user's browser
│  (OFFLINE —       │  ~60MB ONNX model downloaded once
│   ALWAYS ON)      │  Works with no internet for AI features
│                   │  ~5–10 second response time
└───────────────────┘
```

**Why this design is brilliant:** The system never blocks the UI waiting for AI. It tries the fastest option first, and if that fails, it gracefully degrades to the next tier — all within 5 seconds per tier. The user always gets a summary.

### AI Models Used

| Provider | Model | Context Window | Speed | Use Case |
|---|---|---|---|---|
| **Groq** (primary) | Llama 3.3 70B | 128K tokens | ~2s | World brief generation |
| **OpenRouter** (fallback) | Llama 3.3 70B | 128K tokens | ~3s | When Groq is rate-limited |
| **Browser ONNX** (offline) | T5-small | 512 tokens | ~5–10s | Full offline capability |
| **Browser ONNX** (sentiment) | DistilBERT | 512 tokens | ~3s | News tone classification |
| **Ollama** (local desktop) | Any local model | Model-dependent | Hardware-dependent | Privacy-first local AI |

### Redis Caching for AI (Critical Cost Control)

Every AI-generated summary is cached in **Redis** with a **24-hour TTL (time to live)**. This means:

- If 1,000 users visit at the same time, only **1 LLM API call** is made — not 1,000
- Content deduplication: identical headline sets trigger exactly one LLM call regardless of concurrent users
- This is how the tool stays free even at scale

### What AI Actually Does

**1. World Brief Generation** (every 2 minutes with rate limiting)

The AI receives a structured intelligence briefing prompt containing:
- Top scored headlines (filtered by military keywords, geopolitical multipliers)
- Focal points — entities appearing in both news AND map signals
- Signal summary (which countries have military flights, protests, outages)

The model produces a concise situation briefing like an analyst would write.

**2. Hybrid Threat Classification**

Headlines are first scored by a fast keyword classifier (instant). The LLM then provides an override with higher-confidence classification (async, doesn't block the UI).

**3. Focal Point Context**

The AI receives structured context like:

```
[INTELLIGENCE SYNTHESIS]
FOCAL POINTS (entities across news + signals):
- IRAN [CRITICAL]: 12 news mentions + 5 map signals
  (military_flight, protest, internet_outage)
  KEY: "Iran protests continue..."
- TAIWAN [ELEVATED]: 8 news mentions + 3 map signals
  (military_vessel, military_flight)
  KEY: "Taiwan tensions rise..."
```

This gives the model geospatial context, not just news text — which is what makes the summaries intelligence-grade rather than generic news summaries.

**4. AI Translation**

Integrated LLM translation for news headlines in non-English sources — enabling cross-language intelligence gathering. The interface supports 14 languages with lazy-loaded language bundles.

**5. Country Brief AI Analysis**

Click any country → get a full-page AI-generated dossier with CII score, analysis, top news with citations, 7-day event timeline, and active signals.

---

## 9. How AI Decides What Matters — The Intelligence Engine

This is the layer that transforms raw data into actionable intelligence. It has several components working together:

### The Focal Point Detector

**The problem it solves:** Without synthesis, you have news feeds talking about Iran AND a map showing military flights near Iran AND protests in Tehran — but no system connecting these three facts. The Focal Point Detector is that connection.

**How it works:**

```
Step 1: Extract entities from all news clusters
        (Iran, Taiwan, Boeing, OPEC...)
        Using a 600+ entity knowledge base with aliases

Step 2: Collect all map signals grouped by country
        (Iran: 5 military flights, 3 protests, 1 internet outage)

Step 3: Cross-reference — which entities appear in BOTH news AND signals?

Step 4: Score and rank
        FocalScore = NewsScore (0–40) + SignalScore (0–40) + CorrelationBonus (0–20)

Step 5: Classify urgency
        Score > 70 OR 3+ signal types → CRITICAL (red)
        Score > 50 OR 2+ signal types → ELEVATED (orange)
        Default → WATCH (yellow)
```

**Example output:**

> IRAN [CRITICAL] ✈️📢🌐
> 12 news mentions | 5 military flights, 3 protests, 1 internet outage
> "Iran protests continue amid military..."
> Evidence: Iran appears in both news (12) and map signals (9)

### The Entity Knowledge Base

A curated registry of **600+ entities** with rich metadata that the AI uses to understand relationships between things:

```typescript
{
  id: 'NVDA',
  name: 'Nvidia',
  type: 'company',
  sector: 'semiconductors',
  searchTerms: ['Nvidia', 'NVDA', 'Jensen Huang', 'H100', 'CUDA'],
  aliases: ['nvidia', 'nvda'],
  competitors: ['AMD', 'INTC'],
  related: ['AVGO', 'TSM', 'ASML'],
  country: 'US',
}
```

| Entity Type | Count | Examples |
|---|---|---|
| Companies | 100+ | Nvidia, Apple, Boeing, Lockheed Martin, TSMC |
| Countries | 200+ | Iran, Russia, China, Taiwan, Ukraine |
| Indices | 20+ | S&P 500, Dow Jones, NASDAQ |
| Commodities | 15+ | WTI Oil, Gold, Natural Gas, Copper |
| Currencies | 10+ | USD, EUR, JPY, CNY |

**Why this matters:** Simple keyword matching would say "AVGO is AVGO." This system knows AVGO is Broadcom, which competes with Nvidia, which is in the semiconductors sector. When Broadcom's stock moves, it searches news for all of those related terms — not just "AVGO."

### Dynamic Hotspot Activity Scoring

Every intelligence hotspot on the map is **not a static threat level**. It is recalculated in real-time from the live news feed:

| Activity Level | Criteria | Map Visual |
|---|---|---|
| **Low** | < 3 matching news articles, normal velocity | Gray marker |
| **Elevated** | 3–6 matches OR elevated velocity | Yellow pulsing marker |
| **High** | > 6 matches OR spike velocity | Red pulsing marker |

When the same keyword appears in multiple stories rapidly, the marker pulses red. When news volume drops, it goes back to gray. This is a live heat map of global attention.

---

## 10. Signal Intelligence — 12 Types of Alerts

The platform detects **12 distinct signal types** automatically, with confidence scores (60–95%) so you can judge reliability. Signals appear in the header as a badge (⚡).

### News & Source Signals

| Signal | What Triggers It | What It Means |
|---|---|---|
| **Convergence** | 3+ different source types report the same story within 30 minutes | Multiple independent channels confirming — higher reliability |
| **Triangulation** | Wire service + Government + Intelligence specialists all align | The "authority triangle" — gold standard for breaking news confirmation |
| **Velocity Spike** | Topic mention rate doubles with 6+ sources/hour | A story is accelerating rapidly — pay attention |

### Market Signals

| Signal | What Triggers It | What It Means |
|---|---|---|
| **Prediction Leading** | Polymarket moves 5%+ with low news coverage | Prediction markets pricing in information not yet in the news |
| **News Leads Markets** | High news velocity without market move | Breaking news not yet priced in — potential opportunity |
| **Market Move Explained** | Stock moves 2%+ with correlated news found | Price action has an identifiable news catalyst |
| **Silent Divergence** | Stock moves 2%+ with NO correlated news after exhaustive search | Unexplained price action — possible insider knowledge or algorithm |
| **Sector Cascade** | Multiple related sectors moving in same direction | Market reaction cascading through correlated industries |

### Infrastructure & Energy Signals

| Signal | What Triggers It | What It Means |
|---|---|---|
| **Flow Drop** | Pipeline disruption keywords detected in news | Physical supply constraint — may precede a price spike |
| **Flow-Price Divergence** | Pipeline disruption news BUT oil price is stable | Supply disruption not yet reflected in prices — information edge |

### Geopolitical & Military Signals

| Signal | What Triggers It | What It Means |
|---|---|---|
| **Geographic Convergence** | 3+ event types in the same 1°×1° grid cell | Multiple independent data streams converging on one location |
| **Military Surge** | Transport/fighter aircraft 2× baseline in a theater | Unusual military concentration — potential deployment or crisis |

### Deduplication — No Alert Fatigue

Signals have type-specific TTL (time-to-live) to prevent the same alert from firing repeatedly:

| Signal Type | TTL | Rationale |
|---|---|---|
| Silent Divergence | 6 hours | Market moves persist; don't re-alert on the same stock |
| Flow-Price Divergence | 6 hours | Energy events unfold slowly |
| Prediction Leading | 2 hours | Prediction markets update more frequently |
| Other signals | 30 minutes | Default for fast-moving events |

---

## 11. Country Instability Index (CII)

The CII is a **real-time composite risk score** for 22 monitored countries, pre-computed server-side every 10 minutes and cached in Redis so every user gets instant results.

### Score Formula

```
CII Score = Baseline Risk + Unrest Component + Information Component + Security Component

Baseline Risk (0–50 pts):    Static historical instability
Unrest Component (0–50 pts): ACLED protest/riot events × significance multiplier
Information Component (0–25 pts): News velocity (international attention proxy)
Security Component (0–25 pts): Baseline + riot weighting
```

### Country Significance Multipliers

The system accounts for political suppression — a protest in North Korea is far more significant than one in Paris:

| Multiplier | Countries | Rationale |
|---|---|---|
| **3.0×** | North Korea | Any visible unrest is historically unprecedented |
| **2.0–2.5×** | China, Russia, Iran, Saudi Arabia | Authoritarian states suppress protests — visible ones are notable |
| **1.5–1.8×** | Taiwan, Pakistan, Myanmar, Venezuela | Regional flashpoints |
| **0.5–0.8×** | US, UK, France, Germany | Protests are routine in stable democracies |

### Baseline Risk by Country

| Country | Baseline | Reason |
|---|---|---|
| Syria, Ukraine, Yemen | 50 | Active conflict zones |
| Myanmar, Venezuela, North Korea | 40–45 | Civil unrest, authoritarian |
| Iran, Israel, Pakistan | 35–45 | Regional tensions |
| Saudi Arabia, Turkey, India | 20–25 | Moderate instability |
| Germany, UK, US | 5–10 | Stable democracies |

### Strategic Risk Overview

The composite strategic risk score for the entire world is derived from the **top 5 CII scores** with diminishing weights:

```
Weights: [1.0, 0.85, 0.70, 0.55, 0.40]
Strategic Risk = (Σ CII[i] × weight[i]) ÷ 3.5 × 0.7 + 15
```

The most dangerous country contributes most heavily; the fifth contributes the least.

---

## 12. Technical Architecture & Stack

### Full Tech Stack

| Layer | Technology | Why This Choice |
|---|---|---|
| **Language** | TypeScript 5.x | Type safety across 60+ source files — prevents bugs at scale |
| **Build Tool** | Vite | Fast hot-reload in development, optimised production builds |
| **Map (Desktop)** | deck.gl + MapLibre GL JS | WebGL-accelerated — handles thousands of markers at 60fps |
| **Map (Mobile)** | D3.js + TopoJSON | SVG rendering — battery efficient, no GPU required |
| **Desktop App** | Tauri (Rust) | Native app for macOS, Windows, Linux — smaller than Electron |
| **Concurrency** | Web Workers | Expensive computations off the main thread — UI stays responsive |
| **Browser AI/ML** | ONNX Runtime Web | Run AI models inside the browser — zero server needed |
| **Caching** | Redis (Upstash) | Server-side cache for AI results and risk scores |
| **Client Storage** | IndexedDB | Megabytes of baselines, snapshots, historical data |
| **Preferences** | LocalStorage | Panel order, source toggles, keyword monitors |
| **Deployment** | Vercel Edge | Serverless functions distributed globally |
| **UI Framework** | **None** | Hand-crafted DOM — ~250KB gzipped (React would be ~1.5MB) |

**Notable design decision:** No React, Vue, or Angular was used. The entire UI is hand-crafted DOM manipulation. This keeps the bundle tiny (~250KB gzipped) and gives the developer precise control over rendering performance.

### System Data Flow Architecture

```
┌──────────────────────────────────────────────────────┐
│              EXTERNAL DATA SOURCES                    │
│  RSS Feeds │ REST APIs │ WebSockets │ Static Datasets │
└─────────────────────────┬────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
   ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
   │ RSS Parser  │ │ API Clients │ │  WebSocket  │
   │ (News)      │ │ (USGS,FAA..)│ │  Hub (AIS)  │
   └──────┬──────┘ └──────┬──────┘ └──────┬──────┘
          └───────────────┼───────────────┘
                          ▼
               ┌─────────────────────┐
               │   Circuit Breakers  │
               │ (Rate Limit / Retry)│
               └──────────┬──────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
   ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
   │  Freshness  │ │   Search    │ │  Web Worker │
   │  Tracker    │ │   Index     │ │ (Clustering)│
   └──────┬──────┘ └──────┬──────┘ └──────┬──────┘
          └───────────────┼───────────────┘
                          ▼
               ┌─────────────────────┐
               │      App State      │
               │ (Map + Panels + AI) │
               └──────────┬──────────┘
                          ▼
               ┌─────────────────────┐
               │  Rendering Pipeline │
               │  deck.gl Map +      │
               │  Intelligence Panels│
               └─────────────────────┘
```

### Refresh Intervals (How Fresh Is the Data)

| Data Type | Refresh Interval | Rationale |
|---|---|---|
| **News feeds** | 5 minutes | Balance freshness vs. rate limits |
| **Stock quotes** | 1 minute | Market hours require near-real-time |
| **Crypto prices** | 1 minute | 24/7 markets, high volatility |
| **Military tracking** | 5 minutes | Activity patterns need timely updates |
| **Earthquakes** | 5 minutes | USGS updates every 5 minutes |
| **Weather alerts** | 10 minutes | NWS alert frequency |
| **Internet outages** | 60 minutes | BGP events are rare |
| **AIS vessels** | **Real-time** | WebSocket streaming — live position updates |

### Project File Structure (Simplified)

```
src/
├── components/     — UI panels (map, news, markets, AI insights)
├── config/         — Static datasets (bases, cables, pipelines, entities)
├── services/       — Data fetching + processing (one file per data source)
├── workers/        — Web Worker for off-thread computation
└── utils/          — Circuit breakers, XSS sanitisation, URL state

api/                — Vercel Edge serverless proxy functions
```

---

## 13. API Endpoints — The Backend Layer

All backend logic lives in **Vercel Edge serverless functions** — these are the proxy endpoints the frontend calls:

| Endpoint | Purpose | Caching |
|---|---|---|
| `/api/cloudflare-outages` | Cloudflare Radar internet outage data | 5 min |
| `/api/coingecko` | Crypto prices (validated coin IDs) | 1 min |
| `/api/eia/[[...path]]` | EIA oil prices, production, inventory | 30 min |
| `/api/faa-status` | FAA airport delays and ground stops | 10 min |
| `/api/finnhub` | Stock quotes (batched, primary) | 1 min |
| `/api/fred-data` | Federal Reserve economic indicators | 30 min |
| `/api/gdelt-doc` | GDELT topic intelligence (cyber, military, nuclear) | 5 min |
| `/api/gdelt-geo` | GDELT event geolocation | 5 min |
| `/api/polymarket` | Prediction market odds | 5 min |
| `/api/yahoo-finance` | Stock indices & commodities (backup) | 1 min |
| `/api/opensky-relay` | Military aircraft tracking (OAuth2 relay) | 5 min |
| `/api/wingbits` | Aircraft enrichment proxy | 24 hours |
| `/api/risk-scores` | Pre-computed CII + strategic risk | **10 min (Redis)** |
| `/api/theater-posture` | Theater-level military force aggregation | **5 min (Redis)** |
| `/api/groq-summarize` | AI world brief via Groq | **24 hours (Redis)** |
| `/api/openrouter-summarize` | AI world brief via OpenRouter (fallback) | **24 hours (Redis)** |
| `/api/og-story` | Dynamic Open Graph images for social sharing | Per-request |
| `/api/download` | Desktop app binary downloads | Static |

### Why Proxy Endpoints?

Browsers have a security rule called CORS (Cross-Origin Resource Sharing) that prevents directly calling third-party APIs from a web page. The Vercel proxy functions solve this:

```
Browser → /api/finnhub (our server) → finnhub.io (third-party)
                                              ↓
Browser ←  clean JSON data  ←  our server  ←┘
```

This also keeps API keys secret — they live on the server, never in the browser.

---

## 14. Security & Reliability — How It Stays Up

### Circuit Breaker Pattern

Every external API is wrapped in a circuit breaker — like a fuse box for software. If an API fails 3 times in a row, the circuit "opens" and stops trying for 5 minutes, then automatically retries:

```
Normal → Failure #1 → Failure #2 → OPEN (5-min cooldown)
                                        ↓
                                   5 minutes pass
                                        ↓
                                     CLOSED (retry)
```

During cooldown, the last cached data continues to display — users see slightly stale data rather than an error. This is called **graceful degradation**.

### XSS Prevention

All content from external sources (news headlines, RSS feeds, user keywords) is sanitised before it is rendered on screen. Special characters are escaped so that malicious code in a news headline cannot execute in your browser.

### API Parameter Validation

All serverless proxy functions validate and clamp input parameters:

| Endpoint | Validation Applied |
|---|---|
| `/api/yahoo-finance` | Stock symbol format `[A-Za-z0-9.^=-]`, max 20 characters |
| `/api/coingecko` | Coin IDs alphanumeric + hyphen, max 20 IDs |
| `/api/polymarket` | Order field allowlist, limit clamped 1–100 |

This prevents upstream API abuse if someone tries to inject malicious queries.

### Privacy

- No user accounts
- No cloud sync
- All preferences stored in the browser's localStorage — on your own machine
- No telemetry beyond basic Vercel page-view analytics
- Local LLM mode: your data never leaves your machine

---

## 15. Desktop App (Tauri)

WorldMonitor ships as a **native desktop application** for macOS, Windows, and Linux — built with Tauri (a Rust-based alternative to Electron that produces much smaller binaries).

| Platform | Download |
|---|---|
| Windows | `.exe` installer |
| macOS Apple Silicon (M1/M2/M3) | `.dmg` |
| macOS Intel | `.dmg` |
| Linux | `.AppImage` |

### Desktop-Exclusive Features

- **OS Keychain integration** — API keys stored in macOS Keychain / Windows Credential Manager, never in plaintext files
- **Token-authenticated sidecar** — A local Node.js server runs all 60+ API handlers on your machine. A unique session token prevents other local processes from accessing it
- **Cloud fallback** — When a local API handler fails, requests transparently fall through to worldmonitor.app
- **Settings window** (Cmd+,) — Three tabs: LLMs (configure Ollama/Groq/OpenRouter), API Keys (12+ credentials with per-key validation), Debug & Logs
- **Automatic local model discovery** — Point the settings window at your Ollama or LM Studio endpoint; the app immediately queries available models and populates a dropdown (embedding-only models are filtered out)
- **Consolidated keychain vault** — All secrets stored as a single JSON blob in one keychain entry. This reduces macOS Keychain authorisation prompts from 20+ to exactly 1 per launch

---

## 16. Why This Platform Is Impressive

Let us step back and appreciate what was built here — by one developer, for free:

### 1. Breadth Without Bloat

35+ data layers, 150+ news sources, 3 platform variants, a native desktop app, browser-based AI, real-time WebSocket streams — bundled into a **250KB gzipped** web app with no frontend framework.

### 2. The AI Fallback Chain Is Production-Grade

The 4-tier fallback chain (Local → Groq → OpenRouter → Browser ONNX) is the same pattern used in enterprise-grade AI products. Most startups don't even implement one fallback.

### 3. True OSINT Tool — 100% Public Data

Every data source is either free or freemium. This is a proof of concept that enterprise-grade situational awareness does not require expensive proprietary data subscriptions.

### 4. Proto-First API Architecture

The backend uses Protocol Buffers (protobuf) for API contracts — this means TypeScript clients, server stubs, and OpenAPI documentation are all **auto-generated from a single schema file**. 17 typed services. No manual API documentation to maintain.

### 5. Intelligence, Not Just Data

The gap between "showing data on a map" and "providing intelligence" is enormous. Most tools show data. WorldMonitor provides intelligence by:
- Clustering related stories automatically
- Detecting velocity changes
- Cross-referencing news entities with map signals (Focal Point Detector)
- Pre-computing composite risk scores
- Generating AI briefings from enriched context, not just raw text

### 6. Temporal Anomaly Detection

Using Welford's online algorithm (typically used in statistics/academia), the system maintains a 90-day rolling baseline per event type, region, weekday, and month. It can alert: *"Military flights 3.2× normal for Thursday in January"* — accounting for day-of-week and seasonal patterns. This is genuine statistical analysis, not simple threshold alerting.

---

## 17. Strategic Recommendations for Our Organisation

If our organisation plans to build a similar intelligence platform, here is what we should learn from WorldMonitor:

### Architecture Decisions to Copy

| Decision | Why |
|---|---|
| **AI fallback chain (Local → Cloud → Browser)** | Guarantees AI availability; controls cost; enables offline use |
| **Redis caching for all AI outputs** | Critical for cost control — 1 LLM call serves 1,000 users |
| **Serverless proxy layer (Vercel Edge)** | Keeps API keys secure; handles CORS; adds caching layer |
| **Circuit breaker on every external API** | Prevents cascading failures; graceful degradation to cached data |
| **Entity knowledge base (600+ entities)** | Enables semantic correlation vs. naive keyword matching |
| **Web Workers for computation** | Keeps UI responsive during heavy analysis |
| **Jaccard similarity clustering** | Simple but effective news deduplication — fast enough for real-time |
| **Proto-first API contracts** | Auto-generated clients, servers, and docs — saves weeks of work |

### Build Priority Order (Recommended Phases)

**Phase 1 — Core Foundation**
- RSS aggregation with proxy layer
- Basic map (MapLibre GL or Leaflet)
- News clustering (Jaccard similarity)
- Source tier ranking

**Phase 2 — Intelligence Layer**
- Entity knowledge base
- Focal Point Detector
- Velocity analysis
- Signal correlation engine

**Phase 3 — AI Integration**
- Groq API for world brief
- OpenRouter as fallback
- Redis caching for AI outputs
- Browser ONNX as offline fallback

**Phase 4 — Advanced Data**
- AIS vessel tracking (WebSocket)
- Military flight tracking (OpenSky)
- Country Instability Index
- Temporal anomaly detection

**Phase 5 — Delivery**
- Desktop app (Tauri)
- Mobile-optimised view
- Social sharing / export
- URL state encoding

### Things to Improve Upon

| WorldMonitor Limitation | Our Opportunity |
|---|---|
| AIS coverage weak in Middle East / open ocean (terrestrial receivers only) | License Spire or Kpler for satellite AIS |
| ACLED free tier has restrictions | Negotiate a Research tier agreement |
| Single developer, no team | Build with a team; add automated tests |
| No user authentication | Add optional accounts for saved watchlists |
| No alert webhooks yet (on roadmap) | Build Slack/Discord/email alerting from day one |
| No historical playback yet (on roadmap) | Design data storage for replay from the start |

---

## 18. Recommended AI Models to Use

Based on WorldMonitor's choices and current (2026) model landscape:

### For Text Summarisation & World Briefs

| Model | Provider | Why Use It | Cost |
|---|---|---|---|
| **Llama 3.3 70B** | Groq | Fastest inference for a large model (~2s); free tier generous | Free tier available |
| **Llama 3.3 70B** | OpenRouter | Multi-provider routing; good fallback | Pay-per-token |
| **Claude Sonnet 4.6** | Anthropic API | Superior reasoning; better for nuanced geopolitical analysis | Pay-per-token |
| **Gemini 2.0 Flash** | Google | Very fast; large context window | Free tier available |

### For Local / Offline (Ollama)

| Model | Size | Why Use It |
|---|---|---|
| **llama3.1:8b** | ~5GB | WorldMonitor's default; good quality/speed trade-off |
| **llama3.2:3b** | ~2GB | Faster on lower-end hardware |
| **mistral:7b** | ~4GB | Strong at structured output |
| **phi3:mini** | ~2GB | Very fast on CPU |

### For Browser-Based Inference (ONNX Runtime Web)

| Model | Task | Size |
|---|---|---|
| **T5-small** | Text summarisation | ~60MB |
| **DistilBERT** | Sentiment classification | ~67MB |
| **MiniLM** | Semantic similarity / clustering | ~30MB |

### Recommended Architecture for Our Organisation

```
Primary:   Groq (Llama 3.3 70B) — fast, free tier
Fallback:  Anthropic Claude Sonnet — best quality
Local:     Ollama + llama3.1:8b — privacy-sensitive data
Browser:   ONNX T5-small — offline fallback
Cache:     Redis with 24-hour TTL for all AI outputs
```

---

## 19. Priority Data Sources to Start With

Not all data sources are equal. Here is a prioritised list for our build:

### Tier 1 — Free, No Key, Start Immediately

| Source | Data | URL |
|---|---|---|
| **USGS Earthquake API** | M4.5+ global earthquakes | earthquake.usgs.gov |
| **NASA EONET** | Natural events: storms, wildfires, floods, volcanoes | eonet.gsfc.nasa.gov |
| **GDELT Geo** | News-derived event geolocation (free, no key) | api.gdeltproject.org |
| **GDELT Doc** | Topic feeds: military, cyber, nuclear, sanctions | api.gdeltproject.org |
| **NWS** | US severe weather alerts | api.weather.gov |
| **CoinGecko** | Crypto prices | coingecko.com/en/api |
| **Yahoo Finance** | Stock indices and commodities | (via proxy) |
| **FRED** | Federal Reserve economic data | fred.stlouisfed.org |
| **USASpending.gov** | US federal contracts | usaspending.gov |
| **Polymarket** | Prediction market odds | polymarket.com |

### Tier 2 — Free Registration Required

| Source | Data | Registration |
|---|---|---|
| **ACLED** | Conflict & protest data (academic grade) | acleddata.com |
| **Finnhub** | Stock quotes | finnhub.io |
| **EIA** | Oil prices, production, inventory | eia.gov/opendata |
| **Cloudflare Radar** | Internet outage detection | cloudflare.com |
| **OpenSky Network** | Military aircraft tracking (ADS-B) | opensky-network.org |
| **Wingbits** | Aircraft enrichment (owner, type) | wingbits.com |
| **AISStream.io** | Live vessel positions | aisstream.io |

### Tier 3 — RSS Feeds (150+ Sources, No Key)

Start with these high-value feeds:

- **Wire services:** Reuters, AP, AFP, Bloomberg
- **Government:** Pentagon, White House, State Dept, CISA, UN News
- **Defence/Intel:** Defense One, Bellingcat, Breaking Defense, Janes
- **Think tanks:** Foreign Policy, Atlantic Council, RAND, CSIS, Brookings
- **Crisis:** International Crisis Group, IAEA, WHO, UNHCR

---

## 20. Roadmap & What's Next

### Already Completed in WorldMonitor

- ✅ Focal Point Detection — intelligence synthesis across news + signals
- ✅ AI-powered briefings — Groq / OpenRouter / Browser ML fallback chain
- ✅ Military Surge Detection — alerts when multiple operators converge
- ✅ GDACS Integration — UN disaster alert system
- ✅ WebGL Map (deck.gl) — high-performance 3D rendering
- ✅ Browser ML Fallback — ONNX Runtime for offline summarisation
- ✅ Country Instability Index (CII) — 22-country composite risk scores
- ✅ Infrastructure Cascade Visualisation — dependency graph for disruptions
- ✅ Strategic Posture Panel — theater-level military force aggregation
- ✅ Strike Capability Detection — tankers + AWACS + fighters assessment
- ✅ Server-Side Risk Score API — pre-computed with Redis caching
- ✅ Naval Vessel Classification — known vessel database + hull number matching
- ✅ Finance Monitor Variant — 92 stock exchanges, 13 central banks, Gulf FDI
- ✅ Desktop App (Tauri) — native macOS, Windows, Linux

### Planned Next

| Priority | Feature | What It Does |
|---|---|---|
| **High** | Temporal Anomaly Detection | Flag activity unusual for time of day/week/year (Welford algorithm) |
| **High** | Trade Route Risk Scoring | Real-time supply chain vulnerability for major shipping routes |
| **Medium** | Historical Playback | Review past dashboard states with timeline scrubbing |
| **Medium** | Election Calendar Integration | Auto-boost sensitivity 30 days before major elections |
| **Medium** | Choropleth CII Map Layer | Country-coloured overlay showing instability scores |
| **Future** | Alert Webhooks | Push critical alerts to Slack, Discord, email |
| **Future** | Custom Country Watchlists | User-defined monitoring for additional countries |
| **Future** | Additional Data Sources | World Bank, IMF, OFAC sanctions, UNHCR refugee data, FAO food security |

---

## Summary — Key Takeaways for Our Organisation

| Topic | Key Takeaway |
|---|---|
| **What WorldMonitor is** | A free, open-source, AI-powered OSINT dashboard that replaces dozens of tools |
| **Data collection** | 30+ free/freemium APIs + 150 RSS feeds — no expensive proprietary data needed |
| **Data processing** | Jaccard clustering + entity knowledge base + velocity analysis + statistical anomaly detection |
| **AI pipeline** | 4-tier fallback: Local Ollama → Groq → OpenRouter → Browser ONNX. Cache everything in Redis |
| **Best AI model to use** | Groq + Llama 3.3 70B for speed; Claude Sonnet for quality; Ollama for local/private |
| **Most important design pattern** | AI fallback chain + Redis caching = always-on AI at near-zero cost |
| **Biggest lesson** | Intelligence is not more data — it is better correlation. The Focal Point Detector is the core differentiator |
| **Build approach** | Start with free data sources, serverless proxy layer, Jaccard clustering, then add AI |
| **Licence** | Open source under AGPL v3 — the code is freely available to study and adapt |

---

*Report compiled from: [GitHub Repository](https://github.com/koala73/worldmonitor) | [Live Application](https://worldmonitor.app) | [Full Documentation](https://github.com/koala73/worldmonitor/blob/main/docs/DOCUMENTATION.md)*

*Author of WorldMonitor: Elie Habib*
