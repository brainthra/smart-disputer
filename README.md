# Smart Disputer

> **An AI dispute agent for service businesses — where the proof is a conversation, not a tracking number.**

Built for the Alfrd Fintech AI Hackathon. **Status: idea and planning stage. No code yet.**

---

## The problem

Chargebacks are painful for small businesses, and most owners deal with them the same way: they refund immediately. Fighting a dispute takes time, they don't know what evidence the bank wants, and they can't tell which disputes are winnable.

Existing dispute tools (Chargeflow, Justt, Stripe Smart Disputes and others) were mostly built for **e-commerce**. There the evidence is structured: tracking numbers, delivery confirmations, AVS/CVV matches.

**Service businesses** are different. Think med spas, contractors, agencies, coaches and photographers. Their proof lives in unstructured places:

- signed contracts and consent forms
- text and email threads with the client
- booking and check-in records
- before/after photos and job-site photos
- package and membership usage

Generic tools can't read any of that, and they don't understand how a service business actually works.

## The idea

Smart Disputer connects to the tools a service business already uses. When a dispute arrives, it:

1. **Understands** the reason code *and* what is really going on, using the business's own policies and terms.
2. **Investigates** across bookings, messages, documents and payment history.
3. **Decides** whether to fight, offer a partial refund or accept, and shows the dollar math behind the call.
4. **Drafts** a rebuttal in the structure the card network requires, plus an evidence packet. Every claim is cited to a source document.
5. **Asks the owner to approve** with one click before anything is submitted.
6. **Learns and prevents.** Outcomes improve future judgments, and recurring causes of disputes get surfaced.

## Hero vertical for the demo: med spas and aesthetic clinics

- High-ticket packages ($500 to $5k)
- Frequent disputes over prepaid packages, memberships and "I didn't like the results"
- Rich evidence: consent forms, before/after photos, treatment notes, check-ins, texts
- Owners who aren't finance people and refund out of fear

Backup vertical: home services and contractors (signed estimates, change orders, job photos, no health data).

## Why context matters: service-business dispute patterns

| What the bank sees | What's often really happening | Evidence Smart Disputer looks for |
|---|---|---|
| Duplicate charge | A deposit plus the final balance look like two charges | Invoice showing the split; the deposit policy the client accepted |
| Service not provided | No-show or late-cancellation fee | Booking record, SMS reminders, timestamped cancellation-policy acceptance |
| Not as described | Unhappy with the *results*, not the service | Consent form saying results vary; before/after photos; touch-up offered |
| Credit not processed | A partially used package | Usage ledger, and a fair partial refund calculated instead of fighting the full amount |
| Cancelled recurring | Membership terms required notice | Signed agreement; visits after the claimed cancellation date |
| Fraud / unauthorized | A real client committing friendly fraud | Earlier undisputed visits paid with the same card (Visa Compelling Evidence 3.0) |
| Unrecognized | The statement shows the legal entity name, not the business name | Flagged as a prevention item: fix the statement descriptor |

## The decision layer

Smart Disputer doesn't fight every dispute. For each case it estimates:

```
expected value = P(win) × amount − dispute fees − time cost − relationship cost
```

Then it recommends **fight**, **partial refund** or **accept**. It also explains its confidence and names the evidence that is strong or missing.

## Principles

- **No fabrication.** The agent never makes a claim it can't cite to a source.
- **Human in the loop.** Nothing goes to the bank without the owner's approval.
- **Data minimization.** Sensitive details, such as health information, are redacted. Only what a given reason code needs is shared.

## Planned demo

Two disputes, back to back:

1. **$1,800 "not as described"** on a treatment package. The agent finds the signed consent form, the check-in record and a follow-up text from the client saying they love the results. Recommendation: **fight**, with a cited evidence packet.
2. **$45 late-cancellation fee** dispute. Recommendation: **refund**, because fighting it isn't worth the cost.

## Hackathon scope (half day, team of 4)

**Must have**
- Two seeded disputes for one fictional med spa (the demo cases above)
- Mock data sources: booking records, a message thread, a consent form, photos, payment history
- Business profile: policies, deposit rules, packages
- Agent that investigates, decides fight / partial refund / accept with the expected-value math, and drafts a cited rebuttal
- One screen: dispute list → recommendation, math, evidence and draft → Approve button

**Only if time allows**
- Trigger from a real Stripe test-mode dispute webhook
- Prevention insights panel
- Redaction of sensitive data

**Cut for today**
- Real integrations (booking systems, Gmail, SMS)
- Submitting evidence back to Stripe
- Learning from outcomes, onboarding flow

## Team split

| Person | Owns | Done when |
|---|---|---|
| 1. Data | Fictional med spa: business profile, two dispute cases, booking JSON, message thread, consent form, photos | Both demo cases have all the evidence they need, plus one "missing evidence" case |
| 2. Agent | LLM pipeline: classify → investigate with tools over the mock data → decide → draft with citations | Given a dispute ID, returns structured JSON: decision, math, evidence list, rebuttal |
| 3. UI | Dispute list, case view, Approve button, citation links to source evidence | Renders the agent's JSON for both cases |
| 4. Pitch + glue | Agree the JSON contract between 2 and 3 first, then deck, demo script, rehearsals; Stripe webhook if time allows | A 3-minute demo that runs end to end |

## Rough timeline

| Time | Milestone |
|---|---|
| 0:00–0:30 | Agree the data shapes and the agent's output JSON. Everyone starts in parallel. |
| 0:30–2:30 | Build: data, agent and UI against the agreed shapes |
| 2:30–3:30 | Wire the agent into the UI and run both demo cases end to end |
| 3:30–4:30 | Polish, fix demo-breaking bugs, rehearse the pitch |
| Last 30 min | Feature freeze. Rehearse only. |

More detail in [`docs/`](docs/).

## Status

Idea and planning stage. Implementation has not started.
