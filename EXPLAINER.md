# VoiceOps — Simple Explainer

> A plain-English explanation of what this project is, the real problem it targets,
> and an honest look at where it fits. Written so anyone can understand it.

---

## 1. What's a "voice AI agent"?

It's a robot that talks on the phone. You call a number and, instead of a human, an
AI answers, understands what you say, and talks back — booking your appointment,
taking your order, or helping with your account.

These are everywhere now. Companies build them with tools like **Vapi, Retell,
LiveKit, and Pipecat.** Building one is easy in 2026. Making one *safe enough for a
bank or hospital* is not.

---

## 2. The problem: money over the phone

Imagine you call a business's AI agent to **pay a bill** and you say out loud:

> *"My card number is 4242 4242 4242 4242."*

Where do those numbers go?

```
You speak the card number
      ↓
Speech is turned into text
      ↓
The text can reach an outside AI model, log files, and the call recording
```

There's a global law called **PCI-DSS** that says card numbers must be handled inside
a specially-certified, locked-down system. If a card number touches a normal system,
the business can be fined or sued. So most businesses simply **can't let their voice
AI take card payments** — they're stuck.

---

## 3. The honest competitive picture

Two different things often get confused:

| Task | Do the big platforms already do it? |
|---|---|
| **Hiding / redacting** a card number so it doesn't leak into logs | ✅ **Yes** — Retell and Vapi already redact PII and have compliance certs |
| **Actually taking a card payment** over the call, compliantly | ❌ **Mostly no** — general voice platforms lack purpose-built payment infrastructure |

So the *redaction* problem is largely solved by the incumbents. **The real remaining
gap is letting a voice agent actually charge a card, the right way.** A few specialist
companies (Shuttle, Twilio Pay, Descope) are working on this — it's a smaller, less
crowded space, not an empty one.

---

## 4. What this project does

**VoiceOps focuses on the genuine gap: letting AI voice agents take card payments
without breaking PCI law.**

The trick is to make sure the card number **never touches the AI at all**:

```
Agent: "I'll take your card now."
      ↓
Switch to keypad entry (DTMF) — caller TYPES the digits, doesn't say them
      ↓
Digits go straight into a certified payment vault — NOT to the AI, logs, or recording
      ↓
The vault returns a safe "token"; the agent only ever sees tok_4242
      ↓
The payment is charged. The business stays legal. ✅
```

In short: **everyone else helps you build a talking robot. VoiceOps helps that robot
safely take a payment.**

---

## 5. This is also a serious learning / portfolio project

Building this teaches real, in-demand skills end-to-end:

- **Voice AI pipelines** (speech-to-text, LLMs, text-to-speech, real-time audio)
- **Compliance engineering** (PCI-DSS, PII/PHI handling, audit logging)
- **Payments infrastructure** (tokenization, vaults, DTMF capture)
- **Production architecture** (a modular platform on a shared event stream)
- **Full stack** (Python, FastAPI, Postgres, Next.js, Docker)

Even if it never becomes a company, it's a strong, hireable demonstration of building
something technically hard and real — not a toy chatbot.

---

## 6. The bigger vision (if it grows)

The payments piece is the *wedge*. The longer-term idea is a "production layer" that
makes any voice agent safer and better — built as modules on one shared core:

```
🛡️ Secure/Pay   →   📊 Observe      →   🧪 Test         →   🎯 Tune
(payments +         (call analytics     (simulate &         (sound more
 data safety)        & monitoring)       test agents)        human)
START HERE          add later           add later           add later
```

Land one customer with payments, then add the tools they need next.

---

## 7. Status & cost

- **Status:** Pre-MVP. Building the core + the payment/security wedge first.
- **Cost to build & demo:** ~$0–50 (free tiers of Deepgram + pay-as-you-go Claude;
  everything else open-source and local).
- **Big costs (compliance certs, ~$15k+):** optional and deferred — only needed when a
  paying enterprise customer requires them.

**Tech stack:** Python · Pipecat · Deepgram · Microsoft Presidio · FastAPI · Next.js ·
Postgres · Docker · Claude

See [`VOICEOPS_SPEC.md`](./VOICEOPS_SPEC.md) for the full technical spec and architecture.
