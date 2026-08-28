---
story: S3
title: "Sporadic conversation"
written_by: codex (default model, default effort)
date: 2026-08-27
status: draft
---

## Scene

**Tuesday, 9:12 AM**

**ASA:** I think the homepage is explaining the machinery before it explains why I would want any of this.

**THE VOICE:** I think so too. Right now it opens with the system’s cleverness. The first screen should probably be the relief: one number, one person to ask, everything else handled behind it.

**ASA:** yes. don’t rewrite it yet though

**THE VOICE:** I won’t. I’ll hold the thought.

**Tuesday, 9:54 AM**

**ASA:** Maybe the line is “one place to stand” but that sounds a little dramatic

**THE VOICE:** It is dramatic, but accurately so. The quieter version is: “One conversation for all your work.” The first says why; the second says what. We could use both without making either carry the whole page.

**Tuesday, 11:07 AM**

**ASA:** the first one is better. also I’m going to lunch, remind me what the actual disagreement was when I come back

**THE VOICE:** The disagreement was whether the homepage should lead with routing and models or with the feeling the system creates. You chose the feeling, with “one place to stand” as the center. I’ll bring you back there.

**Tuesday, 2:46 PM**

**ASA:** back. what did we decide

**THE VOICE:** Lead with relief, not machinery. Center “one place to stand,” then make “one conversation for all your work” the concrete explanation beneath it. We had not authorized a rewrite yet.

**ASA:** ok do a first pass now, only the hero

**THE VOICE:** On it. I’ll keep the rest of the page untouched and send you the hero when it’s ready.

**Tuesday, 3:31 PM**

**THE VOICE:** First pass:

*One place to stand.*

*Call or text one voice for all your work. It remembers what matters, brings in the right help, and keeps the machinery out of your head.*

I left the implementation language below the fold. “Keeps the machinery out of your head” is the strongest claim, but also the one I’d test hardest.

**Wednesday, 8:18 AM**

**ASA:** That last sentence is the product. save this version and make the headline less solemn

**THE VOICE:** Saved. I’ll try a lighter headline without weakening that promise.

Asa puts the phone down. Nothing in the exchange asks him to know what ran overnight, whether yesterday’s conversation was still resident somewhere, or why the answer at 8:18 sounds continuous with the one at 9:12. It is simply the same number and the same voice—the one place where he does not have to keep the separate worlds straight (axiom 0).

## The machinery

Before the first reply, the router estimated not just *what* the prompt required but the likely cadence of the session. Its strongest signal was Asa’s own messaging history for this kind of conversation: short product-thought messages sent from the phone during working hours had a high median inter-message gap and a long tail, unlike debugging bursts or active calls. The current message also lacked the signals of a live exchange—no question requiring immediate back-and-forth, no “I’m at the computer,” no active call, and no recent rapid message cluster. The router classified the prospective kernel as **sporadic conversation**, with a likely next turn in 25–70 minutes and a meaningful chance of a multi-hour gap. That cadence prediction was evidence attached to the cast, not a fact exposed in the conversation.

That ruled out the ordinary Anthropic cache path. Claude Fable 5 remained a strong candidate for tone and design judgment, but Anthropic’s normal warm window was five minutes sliding. The one-hour option required a 2× cache write and still did not cover the predicted tail. Casting there would make Asa’s ordinary silence economically significant—the exact implementation trivia the system exists to carry for him (axioms 0 and 7). The router therefore did **not** spend an Anthropic seat merely because Claude scored well on the content.

It chose **Gemini 3.1 Pro** on a Gemini subscription seat inside Asa’s established project boundary, with an explicit cached prefix and a six-hour retention target. Gemini’s explicit cache charged storage—$0.45 per hour per 100k cached tokens in the reference economics—but cache reads were 0.10× and the cold-versus-warm penalty was only $0.18 per 100k. More importantly, explicit storage matched the predicted rhythm instead of hoping an opportunistic cache survived (axiom 7). The seat had 61% of its daily quota remaining and was due to reset that evening; comparable OpenAI capacity had already reset that morning and was more valuable to preserve for coding work. The provider axis therefore favored spending the soon-to-reset Gemini quota, while the model axis judged Gemini 3.1 Pro good enough for reflective product conversation, and the effort axis selected a moderate reasoning setting for quick SMS replies. Those three judgments were made together, per prompt, as required by axiom 3.

All turns through 3:31 PM stayed on the same kernel. The session key, exact prefix, endpoint, model, and Gemini project remained unchanged; the quota router was free to change which eligible subscription seat paid only when doing so stayed inside that cache-sharing project boundary (axiom 7). The six-hour cache was refreshed by genuine turns, not by synthetic “keepalive” prompts. The system did not manufacture tokens just to pretend a conversation was alive.

The gap from 3:31 PM to 8:18 AM exceeded the configured retention window. The kernel did not linger as an identity with an absent cache, and the system did not silently extend paid storage overnight. Before expiry, the lifecycle controller asked it to close. The Gemini kernel wrote its first-person report: *I helped Asa identify relief rather than routing as the homepage’s opening idea; he approved the promise about keeping machinery out of his head; the hero is saved; next he wants a less solemn headline.* It also recorded the unresolved judgment that the promise should be tested carefully. Then that kernel died.

Separately, the archivist—**Claude Opus 5** in the archivist role—read the transcript and artifacts and wrote an impartial entry: the exact messages and timestamps, the selected hero version, the fact that no rewrite beyond the hero was authorized, the cache expiry, and the identifier of the kernel report. It distinguished observed action from the old kernel’s interpretation (axiom 9).

At 8:18 AM, a new Gemini 3.1 Pro kernel woke cold. As the front voice, it received the close memory tier: Asa’s biograph, the conversation summary, the saved artifact, the prior kernel’s report, and the archivist entry (axiom 8). “Same voice” did not mean pretending the K/V cache survived. It meant the persistent bot crossed honestly from one kernel to another, with enough proximal memory to answer naturally and with lineage showing exactly how.

## What this story demands that doesn't exist yet

- A cadence predictor trained on Asa’s real per-channel inter-message gaps, with calibrated probabilities for five-minute, thirty-minute, one-hour, and multi-hour returns.
- A cache-policy registry that turns each provider’s window, write multiplier, storage price, sharing boundary, and eviction guarantee into hard casting constraints (axiom 7).
- A quota ledger for subscription and API seats that knows reset times, remaining allowance, and which seat swaps preserve a provider’s cache boundary (axiom 3).
- A lifecycle controller that schedules report-writing before a known cache expiry and can verify that the report landed before terminating the kernel (axiom 9).
- A cold-wake packet for THE VOICE that assembles the correct close memory tier, latest artifacts, kernel report, and archivist entry without dumping all history into the prompt (axiom 8).

## Open questions

- How much confidence should the cadence predictor require before paid Gemini storage beats accepting OpenAI GPT-5.6 Sol’s ≥30-minute guaranteed window and a possible cold restart?
- Should a meaningful inbound turn always refresh explicit cache retention, or should the router reevaluate the cast and retention horizon after every message (axioms 3 and 7)?
- If the expiring kernel cannot produce its report before cutoff, how quickly can the archivist detect that absence and mark its own entry as the sole account (axiom 9)?
- How should THE VOICE disclose a cold handoff when continuity is imperfect, without making Asa manage the machinery the system is meant to hide (axiom 0)?
