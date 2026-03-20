# 🛡️ ShieldRide — Parametric Income Protection for India's Q-Commerce Delivery Partners

> **Guidewire DEVTrails 2026 | Phase 1 Submission**
> **Team:** Catalyzt
> **Video Pitch:** [ShieldRide.mov](#)

---

## 📌 TL;DR

**ShieldRide** is an AI-powered, zero-touch **parametric income insurance SDK** built specifically for India's hyperlocal Q-Commerce delivery ecosystem — serving riders on platforms like **Zepto, Blinkit, and Swiggy Instamart**.

Unlike conventional indemnity insurance that is slow, opaque, and unsuited to gig workers, ShieldRide implements a **Step-Function Payout Model** that directly insures a rider's **Milestone Progress** — the non-linear, bonus-heavy income structure that defines their true earnings.

Premiums are collected through a **frictionless Dynamic Wallet Sachet** (₹1.50/delivery, capped weekly). Claims are **fully automated** via parametric API triggers. Fraud is eliminated through **hardware-level Sensor Fusion AI** and **Graph Neural Network (GNN) syndicate detection**. Every decision is explained in the rider's native language via a **multilingual LLM agent**.

> ⚠️ **Scope Note:** ShieldRide strictly covers **Loss of Income** due to external disruptions. It does **not** cover health, vehicle damage, or accidents, as per hackathon constraints.

---

## 🗂️ Table of Contents

1. [The Problem: The Milestone Trap](#1-the-problem-the-milestone-trap)
2. [User Personas & Scenario Walkthroughs](#2-user-personas--scenario-walkthroughs)
3. [Application Workflow](#3-application-workflow)
4. [Financial Architecture: Sachet Premiums & Step-Function Payouts](#4-financial-architecture-sachet-premiums--step-function-payouts)
5. [Parametric Triggers](#5-parametric-triggers)
6. [Platform Choice: Mobile-First Architecture](#6-platform-choice-mobile-first-architecture)
7. [AI/ML Integration](#7-aiml-integration)
8. [Tech Stack & Development Plan](#8-tech-stack--development-plan)
9. [Key Innovations](#9-key-innovations)
10. [Future Scope](#10-future-scope)

---

## 1. The Problem: The Milestone Trap

### The Q-Commerce Earnings Reality

India's Q-Commerce sector operates on a **hyper-local Dark Store model** with strict 1.5–2 km service radii. This creates a deceptively fragile income structure for delivery riders:

| Income Component | Amount | Share of Weekly Earnings |
|---|---|---|
| Base Pay (per delivery) | ₹25–₹35 | ~60–65% |
| Daily Milestone Bonus | ₹150–₹300 | ~15–20% |
| Weekly Consistency Bonus | ₹800–₹1,200 | ~20–25% |

**35–40% of a rider's total weekly income depends on hitting volume-based targets.** These bonuses are not linear — missing a single threshold can mean losing the entire bonus tier.

### The Cascade Effect

```
Friday Evening Scenario
━━━━━━━━━━━━━━━━━━━━━━

[6:30 PM] Heavy waterlogging → Dark Store pauses ops for 3 hours
[9:30 PM] Rider is 4 orders short of the weekly 80-order target
[Monday]  ₹1,200 weekly bonus — FORFEITED

Net Income Loss: ₹1,200+ from a single external event
Traditional Insurance Response: ₹0 (no health/vehicle claim exists)
ShieldRide Response: ₹500 parametric payout, triggered automatically
```

This is the **Milestone Trap** — and it is entirely unaddressed by existing insurance products.

---

## 2. User Personas & Scenario Walkthroughs

### 👤 Persona 1 — Arjun, 26 | Full-Time Delivery Partner, Bengaluru

**Background:** Arjun works 10–12 hours/day, 6 days/week for Blinkit. He has a ₹12,000/month target income. He barely understands insurance and has never filed a claim in his life.

**Disruption Event:** A sudden BBMP road digging activity blocks his Dark Store's entire service zone for 4 hours on a Thursday afternoon.

| Without ShieldRide | With ShieldRide |
|---|---|
| Loses 12–15 potential orders | Automated disruption detected via MapmyIndia civic API + order volume drop |
| Misses ₹300 daily milestone | SDK submits parametric claim within 60 seconds |
| No recourse, no claim | ₹350 payout deposited to wallet within 10 minutes |
| Frustration, dropout risk | Trust in platform increases; rider retention improves |

---

### 👤 Persona 2 — Priya, 31 | Part-Time Rider, Mumbai

**Background:** Priya rides 4 hours/day in the evenings to supplement her household income. She switches her availability on and off based on her schedule.

**Disruption Event:** AQI hits "Severe Plus" during a November smog event. The GRAP Stage IV lockdown restricts vehicle movement across her zone.

**ShieldRide Behavior:**
- Priya has no premium deducted on days she doesn't ride ("Switch-off" model)
- AQI threshold breach auto-detected via CPCB/Tomorrow.io API
- Step-function payout of ₹200 issued for a 2-hour peak-hour disruption
- Multilingual LLM generates explanation in Marathi: *"आज AQI 450+ असल्याने ऑर्डर बंद झाल्या. तुम्हाला ₹200 मिळाले."*

---

### 👤 Persona 3 — Ravi, 34 | Power Rider, Delhi-NCR

**Background:** Ravi is a top-tier rider who hits 100+ orders/week. He relies on bonuses for 40% of his income and is acutely aware of milestone thresholds.

**Disruption Event:** A coordinated GPS spoofing syndicate in his area is fraudulently triggering claims during a Bandh.

**ShieldRide Behavior:**
- Ravi's genuine claim is validated via Sensor Fusion (GPS + IMU match)
- Fraud cluster of 47 fake claimants detected via GNN → group blocked instantly
- Ravi's ₹500 Friday-peak payout is approved and delivered without delay
- Pool integrity maintained → premiums stay stable for honest riders like Ravi

---

## 3. Application Workflow

```
┌─────────────────────────────────────────────────────────────────────┐
│                     SHIELDRIDE ZERO-TOUCH WORKFLOW                  │
└─────────────────────────────────────────────────────────────────────┘

  [RIDER OPENS APP / GOES ONLINE]
          │
          ▼
  ┌───────────────────┐
  │  SDK Activates    │  ← Encrypted IMU + GPS telemetry begins streaming
  │  Background Mode  │
  └────────┬──────────┘
           │
           ▼
  ┌───────────────────┐       ┌────────────────────────────────┐
  │  Per-Delivery     │       │  Dynamic Wallet Sachet         │
  │  Premium Deduct   │──────▶│  ₹1.50/delivery → Escrow      │
  │  (Auto, Silent)   │       │  Weekly cap: ₹40               │
  └────────┬──────────┘       └────────────────────────────────┘
           │
           ▼
  ┌───────────────────────────────────────────────────────┐
  │             PARAMETRIC TRIGGER MONITOR                │
  │                                                       │
  │  🌧️  Tomorrow.io     → Rainfall ≥ 15mm/hr (30 min)   │
  │  🌫️  CPCB API        → AQI = "Severe Plus"           │
  │  🚦  MapmyIndia      → Civic Strike / Road Block      │
  │  📡  Cloudflare Radar → Zero traffic / BGP collapse   │
  └──────────────────────────┬────────────────────────────┘
                             │  TRIGGER FIRED
                             ▼
  ┌───────────────────────────────────────────────────────┐
  │             AI VALIDATION LAYER                       │
  │                                                       │
  │  Step 1: Sensor Fusion Check                          │
  │    → GPS trajectory vs IMU (accelerometer/gyro)       │
  │    → Battery drain pattern analysis                   │
  │    → Wi-Fi BSSID + Cell tower triangulation           │
  │                                                       │
  │  Step 2: GNN Syndicate Detection                      │
  │    → Check shared device fingerprints                 │
  │    → VPN subnet overlap                               │
  │    → Synchronized claim timestamps                    │
  └──────────────────────────┬────────────────────────────┘
                             │
               ┌─────────────┴──────────────┐
               ▼                            ▼
     ✅ CLAIM APPROVED              ❌ CLAIM DENIED
               │                            │
               ▼                            ▼
   Step-Function Payout          LLM Explanation Generated
   → Razorpay instant transfer   → Rendered in rider's language
   → Wallet credited in < 10 min → Transparent, actionable reason
```

---

## 4. Financial Architecture: Sachet Premiums & Step-Function Payouts

### 4.1 Dynamic Wallet Sachet (Premium Model)

Traditional insurance premiums are incompatible with gig workers — no weekly salary, no bank mandate, no predictable income. ShieldRide solves this with a micro-premium model aligned to the **Wednesday "Hafte ka Hisaab"** payout cycle.

| Feature | Detail |
|---|---|
| Per-delivery deduction | ≈ ₹1.50 |
| Weekly cap | ₹40 (deductions stop once reached) |
| Zero-work days | No deduction (true "Switch-off" logic) |
| Escrow mechanism | Held in compliant insurance escrow account |
| Rider awareness | Frictionless — completely invisible in normal flow |

**Why this works:** A rider doing 200 deliveries/week pays ₹40 — less than a cup of chai — for protection worth up to ₹1,200 in bonus preservation.

---

### 4.2 Step-Function Payout Model

Linear indemnity insurance pays proportionally to time lost. But rider income is **non-linear** — a 2-hour disruption on a Friday night costs far more than the same disruption on a Tuesday morning.

**Payout Formula:**

```
P = f(T_disruption, D_week, H_peak)

Where:
  T_disruption  = Duration of disruption (hours)
  D_week        = Day of the week (Mon=1 ... Sun=7)
  H_peak        = Peak-hour indicator (1 = active, 0 = off-peak)
```

**Example Payout Table:**

| Disruption Duration | Day | Time | Estimated Payout |
|---|---|---|---|
| 1 hour | Wednesday | Afternoon | ₹80 |
| 2 hours | Wednesday | Afternoon | ₹150 |
| 2 hours | Friday | Evening Peak | ₹500 |
| 3 hours | Saturday | Evening Peak | ₹750 |
| 4 hours | Any | Off-peak | ₹200 |

This model directly mirrors the **economic reality** of milestone-based income — ensuring compensation reflects actual loss, not just elapsed time.

---

## 5. Parametric Triggers

All claim triggers are **fully automated, objective, and API-verified** — zero manual claims processing, zero human adjuster intervention.

### Trigger 1 — Hydrological Disruption (Waterlogging)

- **Source:** Tomorrow.io Weather API
- **Condition:** Rainfall intensity ≥ **15 mm/hr** sustained over a **30-minute rolling window**
- **Validation:** Cross-referenced with IMU data to confirm rider is stationary (not riding in rain)
- **Rationale:** At 15mm/hr, Q-Commerce platforms routinely pause operations in Indian cities

### Trigger 2 — Toxic Smog & GRAP Lockdowns

- **Source:** Central Pollution Control Board (CPCB) AQI API
- **Condition:** AQI classification = **"Severe Plus" (AQI > 450)**
- **Validation:** GRAP Stage IV directive cross-check; confirms zone-level enforcement
- **Rationale:** GRAP Stage IV prohibits BS-III/IV petrol 2-wheelers — directly preventing most riders from operating

### Trigger 3 — Civic Strikes & Bandhs

- **Source:** MapmyIndia Civic Incident API + Internal Order Volume Monitor
- **Condition (dual-signal):**
  1. Active civic incident classification in rider's zone
  2. **100% drop in order volume** from the Dark Store for > 30 minutes
- **Rationale:** Dual-signal prevents false positives from minor slowdowns

### Trigger 4 — Digital Blackouts

- **Source:** Cloudflare Radar API (BGP Route Analysis)
- **Condition:** Zero traffic signal or confirmed BGP collapse affecting rider's network zone
- **Rationale:** Platform outages prevent order acceptance entirely — equivalent to a zone shutdown

---

## 6. Platform Choice: Mobile-First Architecture

### Why Mobile (React Native) — Not Web

| Consideration | Mobile (React Native) | Web |
|---|---|---|
| IMU Sensor Access | ✅ Native accelerometer + gyroscope | ❌ Limited/unavailable |
| GPS Telemetry | ✅ Background location (persistent) | ❌ Foreground only |
| Offline Capability | ✅ Local data buffering | ❌ Requires connectivity |
| Rider Demographic Fit | ✅ 100% smartphone-native workforce | ❌ Low desktop usage |
| Push Notifications | ✅ Native, instant | ⚠️ Web Push limited on Android |
| Fraud Resistance | ✅ Hardware-level signals | ❌ Easily spoofed via browser |

**The fraud detection architecture is the decisive factor.** Without native IMU access, the Sensor Fusion layer cannot function. The entire anti-spoofing system — which protects pool integrity and honest riders — depends on hardware-level telemetry only available via a native mobile SDK.

**React Native** was chosen over native iOS/Android because:
- Single codebase for Android-first deployment (>95% of Indian delivery riders use Android)
- Access to all required native sensors
- Faster iteration for hackathon and MVP phases

---

## 7. AI/ML Integration

ShieldRide embeds AI/ML at three distinct layers of the pipeline:

---

### 7.1 Dynamic Premium Pricing — GLM (Tweedie Distribution)

**Model:** Generalized Linear Model with Tweedie distribution

**Why Tweedie?**
- Naturally handles the **compound distribution** of insurance claims: a large mass of zero claims (no disruption) and occasional high-value losses
- Outperforms Gaussian GLMs for sparse, skewed claim distributions

**Credibility Theory Formula:**

```
P_c = Z × P_obs + (1 − Z) × P_expected

Where:
  P_obs      = Local risk signal (Dark Store level)
  P_expected = City-wide actuarial baseline
  Z          = Credibility factor (function of historical data volume)
```

This balances hyper-local risk (a specific Dark Store in a flood-prone lane) against city-wide baselines — preventing both over-pricing in safe zones and under-pricing in high-risk ones.

**Training Data Signals:**
- Historical weather events per pin code
- Platform order-volume time series
- Dark Store operational pause logs
- Rider-level claim history

---

### 7.2 Fraud Detection — Sensor Fusion Heuristics

**The Problem:** GPS spoofing via rooted Android devices (Magisk framework, Smali patching) can simulate movement without the rider being present. A coordinated 500-user syndicate could drain the insurance pool in hours.

**The Solution: Physics Validation**

```
FRAUD SIGNAL EXAMPLE:
━━━━━━━━━━━━━━━━━━━━━
GPS Data  → Rider moving at 42 km/h along a route
IMU Data  → Accelerometer: 0.0 m/s² | Gyroscope: 0.0 rad/s

CONCLUSION: Physics mismatch → FRAUD FLAG
```

**Multi-Signal Fusion Stack:**

| Signal | Legitimate Rider | Spoofing Device |
|---|---|---|
| GPS velocity | Matches road network | May match (spoofed) |
| IMU acceleration | Non-zero, road-consistent | Near-zero (device stationary) |
| Battery drain | High (GPS active + motor) | Low (device idle) |
| Wi-Fi BSSID | Changes as rider moves | Static (rider at home) |
| Cell tower ping | Transitions over route | Same tower throughout |

**False Positive Protection:** If all physical environment signals are consistent (tower transitions, BSSID changes), the claim is auto-approved instantly — honest riders face no friction.

---

### 7.3 Syndicate Detection — Graph Neural Network (GNN)

**Architecture:** PyTorch Geometric GNN trained on fraud cluster graphs

**Features per node (device):**
- Device fingerprint hash
- VPN subnet membership
- Claim timestamp distribution
- Smali patch signature (rooting indicator)
- Historical claim frequency

**Graph edges** are drawn between devices sharing:
- Same VPN IP range
- Synchronized claim windows (< 5-second variance)
- Shared BSSID anchors

**Detection Logic:**
- If a connected subgraph of N > 5 devices exhibits synchronized fraud indicators → **entire cluster blocked**
- Blocking is instantaneous and covers all future claims from flagged devices
- Legitimate riders in the same geography are **unaffected** (protected by environment validation)

---

### 7.4 Multilingual Explainability — LLM Agent (Llama-3)

Every claim outcome — approval or denial — is converted into a **human-readable, empathetic explanation** in the rider's preferred language.

**Why this matters:**
- India has 22 official languages; English-only explanations erode trust
- IRDAI guidelines increasingly require transparent, consumer-friendly disclosures
- Riders who understand *why* a claim was denied are less likely to churn

**Example Outputs:**

```
APPROVED (Hindi):
"आपके क्षेत्र में 45 मिनट तक 17mm/hr बारिश दर्ज की गई।
आपको ₹500 का तत्काल भुगतान किया गया है।"

DENIED (Tamil):
"மழை அளவு 12 mm/hr இருந்தது. தூண்டுதல் வரம்பு 15 mm/hr ஆகும்.
தற்போது கோரிக்கை செயலாக்கப்படவில்லை."

DENIED (English):
"Claim Denied: Rainfall was 12 mm/hr over your zone.
The activation threshold is 15 mm/hr. No payout issued."
```

**Implementation:** Llama-3 (7B quantized) runs as a FastAPI microservice, receiving structured JSON logs and returning language-specific explanations. The system prompt is parameterized by locale and claim outcome type.

---

## 8. Tech Stack & Development Plan

### 8.1 Tech Stack

```
┌─────────────────────────────────────────────────────────┐
│                    SHIELDRIDE STACK                     │
├──────────────────┬──────────────────────────────────────┤
│ Layer            │ Technology                           │
├──────────────────┼──────────────────────────────────────┤
│ Mobile SDK       │ React Native (IMU, GPS, background)  │
│ Backend API      │ FastAPI (Python 3.11)                │
│ Premium ML       │ Scikit-learn (GLM Tweedie)           │
│ Fraud Detection  │ PyTorch + PyTorch Geometric (GNN)    │
│ LSTM Forecasting │ PyTorch (order volume prediction)    │
│ Explainability   │ Llama-3 7B (quantized, self-hosted)  │
│ Weather API      │ Tomorrow.io                          │
│ Traffic/Civic    │ MapmyIndia Traffic & Incident API    │
│ AQI              │ CPCB Open Data API                   │
│ Outage Detection │ Cloudflare Radar API                 │
│ Payments         │ Razorpay Sandbox (escrow + payout)   │
│ Database         │ PostgreSQL + Redis (claim state)     │
│ Infra            │ AWS EC2 / GCP Cloud Run              │
└──────────────────┴──────────────────────────────────────┘
```

---

### 8.2 Development Plan

#### Phase 1 — Ideation & Architecture (Current)
- [x] Problem definition and persona research
- [x] Financial model design (Step-function + Sachet premium)
- [x] Parametric trigger specification
- [x] AI/ML architecture design
- [x] Tech stack selection and justification
- [x] README documentation and video pitch

#### Phase 2 — Core SDK & Backend
- [ ] React Native SDK: IMU data collection, GPS telemetry, background service
- [ ] FastAPI backend: Trigger monitor, claim state machine, payout orchestrator
- [ ] Razorpay sandbox integration: Escrow deductions + instant payouts
- [ ] Tomorrow.io + MapmyIndia API integration and polling engine

#### Phase 3 — AI/ML Integration
- [ ] GLM Tweedie model training on synthetic rider/weather data
- [ ] Sensor Fusion heuristic engine: IMU vs GPS cross-validation
- [ ] GNN prototype: synthetic fraud cluster generation + detection training
- [ ] Llama-3 integration: multilingual explanation generation

#### Phase 4 — Testing & Demo
- [ ] End-to-end integration test: trigger → validation → payout
- [ ] Fraud simulation: GPS spoof → sensor fusion flag → GNN block
- [ ] Rider-facing UI: claim status, wallet balance, explanation display
- [ ] Load testing and latency benchmarking (target: < 10 min payout)

---

## 9. Key Innovations

| Innovation | Description |
|---|---|
| 🎯 **Step-Function Payouts** | Payouts reflect non-linear income elasticity, not just time lost |
| 💸 **Dynamic Wallet Sachet** | ₹1.50/delivery micro-premium with weekly cap and zero-work protection |
| 🔭 **Sensor Fusion Fraud Detection** | Physics-layer validation: GPS + IMU + battery + BSSID cross-correlation |
| 🕸️ **GNN Syndicate Blocking** | Graph-based detection of coordinated fraud clusters; entire group blocked instantly |
| ⚡ **Zero-Touch Parametric Claims** | No manual intervention; API-verified triggers auto-execute payouts |
| 🗣️ **Multilingual LLM Explainability** | Claim outcomes explained in rider's native language via Llama-3 |
| 📐 **Credibility-Weighted Pricing** | Local Dark Store risk balanced against city-wide actuarial baseline |

---

## 10. Future Scope

- **Nationwide Scaling:** Expand from pilot cities (Bengaluru, Mumbai, Delhi-NCR) to Tier-2 cities with localized risk models
- **Multi-Risk Coverage:** Explore regulatory pathways to add vehicle breakdown and health micro-coverage as separate modules
- **Behavioral Risk Modeling:** Use long-term rider telemetry for personalized premium optimization — safer riders pay less
- **Platform API Integration:** Direct Dark Store order-volume feeds from Zepto/Blinkit for even faster trigger detection
- **Advanced Adversarial AI:** Continuously retrain GNN against evolving spoofing techniques; adversarial red-team testing pipeline
- **IRDAI Sandbox Registration:** Pursue formal regulatory approval under IRDAI's Insurance Regulatory Sandbox framework

---

## 👥 Team

**Catalyzt** — Guidewire DEVTrails 2026

---

> *ShieldRide exists because ₹1,200 isn't just a bonus — it's the difference between dignity and debt for a delivery rider who just worked 60 hours in the rain.*
