# VoiceOps — The Production Layer for AI Voice Agents
### Complete Platform Specification, Architecture & Build Plan

---

## Table of Contents
1. [Vision](#1-vision)
2. [The Four Modules](#2-the-four-modules)
3. [What It Is (deeper)](#3-what-it-is)
4. [Why It Exists (deeper)](#4-why-it-exists)
5. [How It Works — Architecture](#5-how-it-works--architecture)
6. [Data Model & Interfaces](#6-data-model--interfaces)
7. [Call Flow Diagrams](#7-call-flow-diagrams)
8. [Monorepo Structure](#8-monorepo-structure)
9. [Tech Stack](#9-tech-stack)
10. [Competitive Differentiation](#10-competitive-differentiation)
11. [Two-Month Scope & Timeline](#11-two-month-scope--timeline)
12. [Roadmap Beyond 2 Months](#12-roadmap-beyond-2-months)
13. [Compliance Ladder](#13-compliance-ladder)
14. [Pricing, GTM, Risks](#14-pricing-gtm-risks)
15. [Division of Labor](#15-division-of-labor)
16. [The Build Prompt](#16-the-build-prompt)

---

## 1. Vision

Everyone is building voice *agents* (Vapi, Retell, Bland, thousands of indie devs). Almost nobody is building the layer that takes those agents from **demo → production**. **VoiceOps is that layer**: one platform that plugs into any voice agent runtime and makes it safe to put in front of real customers — **Test it, Secure it, Observe it, Tune it.**

It is the **"Datadog + Sentry + Vault + Cypress" for voice AI.**

We **lead with the Secure module** (real-time PII/PCI redaction + payment descoping) as the wedge — it has the clearest buyer and the strongest moat — then expand module by module to the same customers.

**Tagline:** *"You built a voice agent. We make it safe to put in front of real customers."*

---

## 2. The Four Modules

```
┌──────────────────────────────── VoiceOps ────────────────────────────────┐
│                                                                           │
│   🛡️ SECURE (wedge)    🧪 TEST           📊 OBSERVE         🎯 TUNE        │
│   ────────────────     ───────────       ────────────      ───────────    │
│   PII/PCI/PHI          Simulate AI       Latency           Semantic       │
│   redaction           callers            waterfall         turn-taking    │
│   Pre-LLM strip       Regression tests   Call analytics    Interruption   │
│   Audio bleep         CI integration     Failure           handling       │
│   PCI vault descope   Adversarial        clustering        Naturalness    │
│   Audit + compliance  red-team           Prod replay       scoring        │
│                                                                           │
│   = Vault + Snyk       = Cypress          = Datadog         = quality edge │
│   BUILD 1st            BUILD 3rd          BUILD 2nd         BUILD 4th      │
└───────────────────────────────────────────────────────────────────────────┘
        Wedge → Platform: ship Secure deep, win customers, upsell the rest.
```

| Module | What it does | Buyer | Analogue |
|---|---|---|---|
| 🛡️ **Secure** | Remove sensitive data from transcript + audio before it reaches the LLM, logs, or storage; PCI payment descoping via vault | Compliance / Security | Vault + Snyk |
| 📊 **Observe** | Per-call latency waterfall (STT/LLM/TTS), call analytics, failure clustering, production call replay | Engineering / Ops | Datadog |
| 🧪 **Test** | Simulate thousands of AI callers (personas, accents, noise, interruptions), assert on outcomes, regression-test prompt changes, adversarial red-team | Engineering | Cypress |
| 🎯 **Tune** | Semantic turn-taking, interruption handling, naturalness scoring — mostly an internal quality edge | Product / Quality | — |

---

## 3. What It Is

VoiceOps is a **control plane** that sits *alongside* a voice agent's runtime. It does **not** replace the agent or the agent platform (Vapi/Pipecat/LiveKit). It **taps into the call**, observes/transforms the call's event stream, and provides tooling around it.

Two integration shapes:
1. **Inline processor** (Secure, Tune) — a Pipecat `FrameProcessor` / LiveKit node inserted into the live pipeline that can *transform* frames (e.g., redact before the LLM).
2. **Out-of-band consumer** (Observe, Test) — receives a copy of the normalized event stream for analysis, storage, replay.

Everything is built on one shared abstraction: **a normalized `CallEvent` stream**. Every module is a producer or consumer of that stream. That is what makes it **one platform instead of four apps**.

---

## 4. Why It Exists

1. **The demo→production gap is real and unsolved.** Spinning up a voice agent is now easy; making one reliable, compliant, observable, and natural enough for production is brutally hard. Teams rebuild the same broken plumbing.
2. **Regulated buyers are blocked today.** Fintech/health/collections legally cannot ship voice agents without redaction/compliance. That's revenue on the table now — the wedge.
3. **The modules share one customer.** Whoever buys Secure also needs Test, Observe, Tune. **Land once, expand four times** → high net revenue retention.
4. **The moat compounds.** Compliance certs (SOC2/HIPAA/PCI) + a proprietary adversarial-test corpus + accuracy data = barriers that grow over time and keep GPT-wrapper copycats out.
5. **Agent-builders commoditize each other; the ops layer they all depend on does not.** Picks and shovels.

---

## 5. How It Works — Architecture

The whole platform rests on **one core** so adding modules later is *plugging in a consumer*, not a rewrite.

```
        VOICE AGENT RUNTIME (Pipecat / LiveKit / Vapi)
                        │
                        ▼
   ┌──────────────────────────────────────────────┐
   │  GATEWAY / TAP  (SDK + Pipecat FrameProcessor) │  ◀── the ONE thing every module needs
   │  normalizes everything into a CallEvent stream │
   └──────────────────────────────────────────────┘
                        │  CallEvent stream:
                        │  audio_chunk, partial/final_transcript(+word timings),
                        │  llm_request, llm_response, tool_call, turn_boundary, metric
                        ▼
   ┌──────────────────────────────────────────────┐
   │  EVENT BUS / PIPELINE  (in-proc now, queue later)│
   └──────────────────────────────────────────────┘
        │            │             │            │
        ▼            ▼             ▼            ▼
   🛡️ SECURE     📊 OBSERVE     🧪 TEST      🎯 TUNE
   (transform)   (sink)         (source+sink)(sink)
   redact &      metrics &      replay &     turn/timing
   re-emit       traces         simulate     analysis
        │            │             │            │
        └────────────┴──────┬──────┴────────────┘
                            ▼
   ┌──────────────────────────────────────────────┐
   │  STORAGE   Postgres (sessions, events, audit,  │
   │  configs) │ Object store (recordings) │ Metrics│
   └──────────────────────────────────────────────┘
                            │
                            ▼
   ┌──────────────────────────────────────────────┐
   │  CONTROL PLANE API (FastAPI): tenants, API     │
   │  keys, config, billing/metering                │
   └──────────────────────────────────────────────┘
                            │
                            ▼
   ┌──────────────────────────────────────────────┐
   │  DASHBOARD (Next.js): one UI, a tab per module │
   └──────────────────────────────────────────────┘
```

**The key bet:** build the **Gateway + CallEvent schema + Storage + Control Plane + Dashboard shell ONCE**. Each module is a `CallProcessor` that subscribes to the event stream. Module #2/#3/#4 = a new processor + a new dashboard tab. **No rewrite.**

---

## 6. Data Model & Interfaces

### Core data model
```
Tenant(id, name, plan, api_keys[])
CallSession(id, tenant_id, agent_id, started_at, ended_at, status, metadata)
CallEvent(id, session_id, seq, ts_offset_ms, type, payload_json)
   type ∈ { audio_chunk, partial_transcript, final_transcript,
            llm_request, llm_response, tool_call, turn_boundary, metric, redaction }
   final_transcript.payload = { text, words:[{word, start_ms, end_ms}] }   # timings = how we bleep audio
Recording(session_id, raw_uri, redacted_uri)
RedactionEvent(session_id, entity_type, ts_start_ms, ts_end_ms, char_span, detector, action)
```

### The processor interface (every module implements this)
```python
from typing import Protocol

class CallProcessor(Protocol):
    name: str
    async def on_event(self, event: "CallEvent", ctx: "CallContext") -> list["CallEvent"] | None:
        # transform processors (Secure/Tune) return modified events
        # sink processors (Observe) return None and write to storage/metrics
        # source processors (Test) synthesize event streams
        ...
```

- **Secure** = *transform*: intercept transcript → redact → re-emit (LLM downstream never sees raw PII).
- **Observe** = *sink*: read events, write metrics/traces.
- **Test** = *source*: synthesize fake call event streams to attack/exercise the agent.
- **Tune** = *sink*: analyze turn-boundary timings.

---

## 7. Call Flow Diagrams

### 7a. Secure module — redaction flow (the core demo)
```
Caller speaks: "My card is 4242 4242 4242 4242"
   │
   ▼
Deepgram STT (streaming)  ──▶  final_transcript event
   │                            { text, words:[{w,start_ms,end_ms}] }
   ▼
SecureProcessor.on_event():
   1. sliding buffer accumulates digit tokens
   2. regex + Luhn check → CARD detected, span known
   3. transcript → "My card is [REDACTED-CARD]"
   4. emit RedactionEvent(entity=CARD, ts_start, ts_end)
   │
   ├──▶ to LLM:  prompt contains "[REDACTED-CARD]"  (raw digits NEVER sent)
   │
   └──▶ to audio_redactor: beep samples [ts_start..ts_end] in recording
   │
   ▼
Dashboard shows: redacted transcript + bleeped audio + audit entry
```

### 7b. PCI descope flow (Phase 2 — keeps you out of PCI scope)
```
Agent: "I'll take your card now."
   │
   ▼
SecureProcessor detects PAYMENT_INTENT
   │
   ▼
Switch capture mode → DTMF (keypad) OR vault-proxied audio
   │
   ▼
Digits routed straight to Payment Vault (VGS / Skyflow / Basis Theory)
   (NEVER touch STT / LLM / your servers)
   │
   ▼
Vault returns token  →  agent receives "tok_4242"
   │
   ▼
DTMF tones suppressed from the recording. PCI scope = SAQ-A (small).
```

---

## 8. Monorepo Structure

```
voice_ops/
├── docker-compose.yml
├── .env.example
├── README.md
├── VOICEOPS_SPEC.md
├── core/                      # shared foundation (built ONCE)
│   ├── events.py              # CallEvent schema + types
│   ├── gateway/
│   │   └── pipecat_tap.py     # FrameProcessor that emits CallEvents
│   ├── bus.py                 # in-proc event bus (queue later)
│   ├── processor.py           # CallProcessor interface + registry
│   ├── storage/               # Postgres models, object store, repos
│   └── stt/                   # provider-agnostic STT adapters
│       ├── base.py
│       └── deepgram.py
├── modules/
│   ├── secure/                # 🛡️ WEDGE — build first
│   │   ├── detectors/         # luhn_card.py, ssn.py, presidio.py
│   │   ├── redactor.py        # transcript + pre-LLM stripping
│   │   ├── audio_redactor.py  # beep over timestamps
│   │   ├── pci/               # DTMF capture + vault descope (phase 2)
│   │   └── processor.py       # SecureProcessor(CallProcessor)
│   ├── observe/               # 📊 later
│   ├── test/                  # 🧪 later
│   └── tune/                  # 🎯 later
├── api/                       # FastAPI control plane
│   ├── main.py
│   ├── tenants.py
│   └── metering.py
├── dashboard/                 # Next.js — one UI, tab per module
│   └── app/(calls | secure | observe | test | tune)
└── evals/                     # accuracy test corpora + metrics
```

---

## 9. Tech Stack

- **Runtime/integration:** Pipecat (Python), custom `FrameProcessor`. LiveKit adapter later.
- **STT:** Deepgram (streaming + word timestamps); adapter interface for AssemblyAI etc.
- **PII detection:** regex + Luhn (cards), Microsoft Presidio (names/addresses/PHI), custom recognizers.
- **Audio:** numpy / ffmpeg for sample-range bleep/mute.
- **PCI vault:** VGS / Skyflow / Basis Theory (Phase 2).
- **LLM:** Claude (tool-calling, prompt caching) for the agent + payment state machine.
- **Backend:** FastAPI. **DB:** Postgres. **Objects:** S3/MinIO. **Metrics:** Postgres now → TSDB later.
- **Dashboard:** Next.js + Tailwind.
- **Telephony (demo):** Twilio / Telnyx.
- **Infra:** Docker Compose (dev) → multi-tenant cloud. **Compliance:** Vanta/Drata when needed.

---

## 10. Competitive Differentiation

The voice AI stack today has four tiers. **VoiceOps is deliberately NOT competing in the crowded tier.**

| Tier | Players | Crowded? | VoiceOps relationship |
|---|---|---|---|
| **1. Orchestration / runtime** | Vapi ($500M val), Retell, Bland, ElevenLabs Agents, LiveKit, Pipecat, Synthflow | **Very — well funded** | We do NOT compete. We plug INTO these. They are our distribution. |
| **2. Testing / evals / observability** | Hamming, Coval, Roark (YC W25), Cekura, Braintrust, Cyara | Growing, seed-stage | We OVERLAP later (Observe/Test modules) but do NOT lead here. |
| **3. Execution / reliability middleware** | VoiceRun ($5.5M), SLNG (€3.3M), AethexAI | Young | Adjacent — they route/failover; we secure/redact data. |
| **4. Telephony substrate** | Twilio, Telnyx, Daily | Commodity | We sit above it. |

### Why VoiceOps is different — the five wedges

1. **We lead with a category nobody owns: real-time compliance/redaction (Secure).**
   Every tier-2 player (Hamming, Coval, Roark, Cekura) leads with **testing/evals/observability**. **None lead with real-time PII/PCI redaction + payment descoping.** That's whitespace. Redaction is a *legal blocker* for regulated buyers — a sharper, more urgent purchase than "test your agent better."

2. **Compliance moat > eval moat.**
   Tier-2's moat is tooling quality (copyable). VoiceOps' moat is **certifications (SOC2/HIPAA/PCI) + PCI descoping**, which take competitors *years* and lock in regulated buyers. Deeper, more durable defensibility.

3. **Provider-agnostic, plugs into ALL orchestrators.**
   Deepgram/AssemblyAI ship redaction *tied to their own STT*. Vapi/Retell lock you to their runtime. VoiceOps works **across** Vapi, LiveKit, Pipecat and any STT — we're Switzerland. We benefit from tier-1's growth instead of fighting it.

4. **Pre-LLM redaction — the gap others miss.**
   Existing redaction tools redact for *storage* (after the fact). VoiceOps strips PII **before the LLM hop** — so sensitive data never reaches third-party models. That's a distinct technical position nobody in tier-2 occupies.

5. **Unified platform vs. point solutions.**
   Roark = replay only. Coval = simulation only. Hamming = testing+monitoring. VoiceOps unifies Secure → Observe → Test → Tune on **one shared event stream**, anchored by the stickiest entry point (compliance). We land via compliance, then expand into the eval/observability space *from inside the account* — where the point-solution players have to win each deal cold.

**The honest read:** the "voice agents are won on infrastructure, not models" thesis is correct, and tiers 2–3 are the whitespace. VoiceOps' specific bet within that whitespace is that **compliance/security is a better wedge than testing** — more urgent, more defensible, less crowded — and that owning that wedge buys the right to expand into testing/observability later as a platform, not a feature.

---

## 11. Two-Month Scope & Timeline

**2 months delivers: the platform shell + the Secure module working end-to-end + a live demo + first design partners.** NOT the full 4-module platform (that's a 6–12 month arc). This is the correct, sellable 2-month outcome — architected so the other 3 modules plug in later without a rewrite.

### 8-week plan (part-time solo + Claude pairing)
| Week | Goal | Output |
|---|---|---|
| 1 | Foundations | Monorepo, `CallEvent` schema, FastAPI skeleton, Postgres, Docker, Pipecat "hello world" + Deepgram streaming STT runs locally |
| 2 | Gateway/tap | `FrameProcessor` that emits normalized events; capture transcript + word timestamps + audio; persist `CallSession` + raw recording |
| 3 | Secure core | Card (regex+Luhn), SSN, phone, email detection; transcript redaction; **pre-LLM stripping**; audit log |
| 4 | Secure audio | Beep/mute over PII using timestamps → redacted recording; eval harness v0. 🎯 **Milestone: the demo works** |
| 5 | Dashboard shell | Next.js auth + tenant; call list; **call detail**: redacted transcript + audio playback + audit log |
| 6 | Presidio + adapters | Names/addresses/DOB/medical via Presidio; configurable policies; 2nd STT provider adapter |
| 7 | Demo polish | Live Twilio number; "speak a card → it bleeps" end-to-end; deploy to a cloud env; README |
| 8 | Harden + GTM | Accuracy eval suite; basic usage metering; pricing page; outreach materials; in front of 1–2 design partners |

🎯 **Milestone moment (~week 4):** a live call where the caller says a credit card number and you watch (1) transcript shows `[REDACTED-CARD]`, (2) the LLM never received the digits, (3) the saved recording has a beep over it, (4) the dashboard logs the event. *That 2-minute demo sells.*

---

## 12. Roadmap Beyond 2 Months

- **Month 3–4:** PCI descope (DTMF + vault, SAQ-A docs). Start SOC 2 (Vanta). Convert design partners to paid.
- **Month 4–6:** **Observe** module (latency waterfall, analytics, replay) — upsell to existing customers.
- **Month 6–8:** **Test** module (caller simulation, regression, adversarial/red-team — reuses prod replay from Observe).
- **Month 8–10:** **Tune** module (semantic turn-taking quality) as a differentiator.
- **Ongoing:** SOC 2 Type II → HIPAA BAA → PCI as enterprise deals require. LiveKit/Vapi adapters.

---

## 13. Compliance Ladder

Sell at each rung; **the code is never wasted — certs just endorse code you already wrote.**

```
No certs                  SOC 2 Type I        SOC 2 Type II       PCI(SAQ-A)/HIPAA BAA
(design partners,    →    (~$5-15k,       →   (~3-6mo          →  (enterprise gates:
 small biz, self-host)    few weeks)          evidence)           banks, hospitals)
```

Build technically-compliant software now (encryption, redaction, audit logs, access control). Certs are funded-later milestones; their difficulty IS the moat. The PCI vault/descope design keeps PCI at the small **SAQ-A** level instead of a brutal full audit.

---

## 14. Pricing, GTM, Risks

- **Pricing:** Secure $500–3k/mo by call volume + enterprise compliance tier $2k–10k+/mo; PCI descope premium add-on; bundle discount as modules are added.
- **GTM:** niche fintech/health/collections first; live demo number; 3 design partners on free pilots for logos/testimonials; outbound to compliance/eng leads. The bleep-the-card demo sells itself.
- **Risks:**
  1. **Accuracy is existential** — miss one PII = breach. Over-redact by default; build eval suites from week 4.
  2. **Compliance is the long pole** — code is fast, certs are slow; fund from revenue.
  3. **Platform risk** (Deepgram/AssemblyAI built-ins) — defend via provider-agnostic + pre-LLM + PCI descope + multi-module platform.
  4. **Scope creep** — resist building >1 module at a time. Secure first.
  5. **Your time** — part-time is fine; it just stretches the calendar.

---

## 15. Division of Labor

- **Claude (AI pair):** writes most of the code, designs architecture, explains every step, debugs, writes tests/eval suites, drafts docs.
- **You:** product/business decisions, provides API keys, runs things locally, deploys, **talks to customers**, handles compliance/legal/partnerships, sets priorities.

Pair-programming model — ideal for building slowly and learning as you go. Claude builds the software; the non-code moat (design partners, BAAs, SOC 2, vault partnerships) is yours and is funded customer-by-customer.

---

## 16. The Build Prompt

> Paste this into a fresh Claude Code session inside this repo to start building.

```
I'm building "VoiceOps" — a production layer for AI voice agents, architected as a
platform with 4 modules (Secure, Test, Observe, Tune). I'm building the SECURE module
first as the wedge: real-time PII/PCI redaction for voice agents.

Build the platform CORE + the SECURE module MVP. Architect so the other 3 modules plug
in later as CallProcessors on a shared CallEvent stream — do NOT hardcode for redaction
only.

TECH STACK: Python, Pipecat, Deepgram (streaming STT + word timestamps), Microsoft
Presidio + regex/Luhn for PII, FastAPI control plane, Next.js dashboard, Postgres,
Docker Compose. Monorepo: core/ (events, gateway tap, bus, processor interface, storage,
stt adapters), modules/secure/, api/, dashboard/, evals/.

WEEK 1-2 GOAL (start here):
1. Scaffold the monorepo as above with docker-compose, .env.example, README.
2. Define the CallEvent schema (audio_chunk, partial_transcript, final_transcript with
   word timings, llm_request, llm_response, tool_call, turn_boundary, metric, redaction)
   and the CallProcessor Protocol (on_event -> transformed events or None).
3. Build a Pipecat pipeline (Deepgram STT -> processor chain -> Claude LLM -> TTS) that
   runs locally with mic or audio files (telephony later).
4. Build the Gateway tap: a Pipecat FrameProcessor that normalizes frames into CallEvents,
   persists a CallSession + events + raw recording to Postgres/object store.

THEN (week 3-4) the SECURE module:
5. SecureProcessor(CallProcessor): detect credit cards (regex + Luhn), SSN, phone, email
   on the transcript with a sliding buffer for multi-token numbers; replace with tokens;
   strip PII BEFORE the LLM hop; write RedactionEvents to the audit log.
6. audio_redactor: use Deepgram word timestamps to beep/mute the PII spans and output a
   redacted .wav.
7. A Next.js dashboard page: call list + call detail (redacted transcript, audio playback,
   audit log).

Explain the architecture as you build, keep modules cleanly separated from core, write a
README, and ask me for API keys (Deepgram, Anthropic). Target demo: caller speaks a card
number -> transcript shows [REDACTED-CARD], LLM never sees it, recording is bleeped,
dashboard logs it.
```
