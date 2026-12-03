# Trawd AI | Final Product Requirements
Ross Cashin · ESTM 60244 · 3 December 2026

## Who it is for

An independent tradesperson might get a text about a leak while they are already out on a job. The message says what is broken but leaves out where the job is, how urgent it is or whether the customer has the right replacement part. Before the tradesperson can even decide whether to call back, they have to ask for the basics. Trawd's primary user is that tradesperson. The homeowner is the person supplying the information, so the intake needs to be easy for them too.

The aim is to give the tradesperson enough information to decide what to ask or check next. Trawd does not decide whether a job is safe, what caused the issue, what to charge or whether to accept it.

## The main journey

1. **Describe the job.** The customer enters a repair enquiry, or selects a fictional example to try the prototype. An empty enquiry is rejected.
2. **Fill in what is missing.** For a sparse enquiry the form asks short questions about the type of work and affected item, area, visit timing, urgency and any safety concern. The customer can add an optional photo or continue without it. The form is where the customer corrects their information.
3. **Review a short brief.** Submitting opens a separate tradesperson screen in the same browser tab. The brief shows the stated job, possible trades, location and timing if known, relevant cautions, and follow-up questions. The tradesperson can mark the brief as reviewed locally. That does not accept or send a job.

Try the [customer page](https://trade-lead-ai.replit.app/customer), choose the fictional kitchen tap enquiry, and follow it through to the review. Use fictional details throughout.

## What is in the checkpoint build

| Feature | Status | What that means |
|---|---|---|
| Separate customer and tradesperson screens | Functional | The customer supplies details on one page; the tradesperson sees a read-only brief on the other. |
| Enquiry interpretation | Simulated and partial | Prepared responses cover known examples. Limited browser rules handle some explicit dates, places and repair details; unfamiliar wording can need manual follow-up. |
| Missing information and safety cues | Functional within tested examples | Unknown facts stay unconfirmed. Supported overlapping jobs can list more than one possible trade. Relevant electrical examples show a caution, not a diagnosis. |
| Optional photo | Functional for human review | The photo can be attached, removed and previewed. There is no image analysis. |
| Handoff | Local simulation | Brief and photo stay in same-tab browser session storage. The handoff expires after an hour. No accounts, cross-device delivery, live model calls or job dispatch. |

## Where AI would add value

The intended AI task is to take a customer's wording and their structured answers and turn them into a short draft brief, with the stated facts separated from likely trades and questions still to ask. It would run after intake and before human review. The customer supplies and can correct the detail; the tradesperson makes the final call about what to verify and whether to follow up.

A template is useful for collecting the same basic fields every time, and rules are useful for obvious phrases and for keeping known cautions visible. Search can retrieve a similar repair example. Trawd’s intended task is to pull stated facts out of the customer’s own message and identify which fields still need an answer. People describe the same problem in quite different ways. A live language model might recognise those variations and ask a more relevant next question. The prototype does not establish that a model would do this reliably. There is no connected language or vision model in this build. A small Node server serves the pages and assets; the browser selects a prepared example or applies the limited rules, stores the result in the tab and renders the review page. An optional photo is displayed for a person to inspect.

## What changed after testing

| Evidence | Decision and limit |
|---|---|
| A classmate changed only “next Tuesday” to “next Wednesday” in the tap enquiry. The old build fell back and dropped the day. The revised build retained Wednesday, South Bend and useful plumbing follow-ups. | Keep the prepared examples but add bounded handling for clear time and place phrases. This demonstrates one useful edit surviving the handoff, not general date interpretation. [Before-and-after replay](docs/evidence/current/before-after-weekday.json) |
| In a very vague enquiry with no extra answers, the brief correctly left trade, area and timing unconfirmed. Its label still implied that clarifications had been supplied. | Keep missing facts visible, but distinguish a brief that is ready for manual follow-up from one with actual customer answers. The label remains a known limitation of this build. [Test table](docs/testing-evidence.md) |
| A reviewer valued seeing the original enquiry beside the summary. I chose a short, separate view for the tradesperson. In the fence-and-faulty-socket case, the brief retained both items, two possible trades and the electrical caution. | The short view can preserve useful detail in a tested case, but without the original message a reviewer cannot spot every omission. [Feedback response](docs/feedback-response.md) · [Risk example](docs/screenshots/current/fence-socket.jpg) |

The checkpoint passed 162 automated tests. Assistant-run QA also checked the clean-start path and key live flows. That supports reproducibility and the specific software behaviours recorded. It does not measure time saved, correct handling of unfamiliar enquiries, or how working tradespeople act on the brief. [Evaluation and logs](docs/testing-evidence.md)

## Next priority

I would first ask a small group of tradespeople to triage unfamiliar, de-identified enquiries using their usual messages and then using Trawd. I would compare how quickly they reach a next action and track which facts they miss or still need to confirm, especially on ambiguous or mixed-trade jobs. I would also test a way to reveal the original wording on demand. That would tell me whether the short brief saves effort without hiding information someone needs, before deciding if a live model earns its place.
