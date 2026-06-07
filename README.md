# voice_ops

**VoiceOps — The Production Layer for AI Voice Agents.**

You built a voice agent. We make it safe to put in front of real customers.

VoiceOps plugs into any voice agent runtime (Pipecat / LiveKit / Vapi) and makes it
production-ready across four modules — built on one shared `CallEvent` stream:

| Module | What it does | Status |
|---|---|---|
| 🛡️ **Secure** | Real-time PII/PCI/PHI redaction (transcript + audio), pre-LLM stripping, PCI payment descoping | **Building first (wedge)** |
| 📊 **Observe** | Latency waterfall, call analytics, failure clustering, prod replay | Planned |
| 🧪 **Test** | Simulate AI callers, regression tests, adversarial red-team | Planned |
| 🎯 **Tune** | Semantic turn-taking, interruption handling, naturalness | Planned |

> **The wedge:** lead with **Secure** — real-time redaction is a *legal blocker* for
> regulated buyers (fintech, health, collections), a category no incumbent owns. Then
> expand module-by-module to the same customers.

## Why it's different
- **Leads with compliance/redaction** — whitespace the testing/eval players (Hamming, Coval, Roark, Cekura) don't own.
- **Provider-agnostic** — plugs into any orchestrator + STT, not locked to one vendor.
- **Pre-LLM redaction** — strips PII *before* it reaches third-party models, not just before storage.
- **Compliance moat** (SOC2/HIPAA/PCI) — deeper and more durable than eval tooling.
- **Unified platform** on one event stream vs. point solutions.

## Tech stack
Python · Pipecat · Deepgram · Microsoft Presidio · FastAPI · Next.js · Postgres · Docker · Claude

## Docs
- **New here? Start with [`EXPLAINER.md`](./EXPLAINER.md)** — plain-English explanation anyone can follow.
- [`VOICEOPS_SPEC.md`](./VOICEOPS_SPEC.md) — full spec: architecture, diagrams, data model, competitive analysis, build timeline.

## Focus
Wedge: **letting AI voice agents take card payments compliantly (PCI)** — the genuine gap
incumbents (Vapi/Retell) haven't filled. Built as a learning + portfolio project with a
path to a real product. See [`EXPLAINER.md`](./EXPLAINER.md).

## Status
Pre-MVP. Targeting an 8-week build of the platform core + Secure module + live demo.
