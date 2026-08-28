# Personal phone-based AI agent: 2026 comparison

## Bottom line

Under the strict interpretation—“the carrier may supply the number and PSTN/mobile-network transport, but call control, media processing, storage, automation, and AI must run on the user’s own machine”—the best fit is:

1. **Wholesale SIP DID + self-hosted Asterisk or FreeSWITCH**, with SMS/MMS enabled only if the carrier exposes them through a minimal API.
2. **Telnyx SIP trunk + self-hosted PBX**, if Telnyx qualifies as the rented wire provider. Its programmable Voice API is less pure because Telnyx then performs hosted call control and WebSocket media handling.
3. **Twilio Programmable Voice/Messaging**, technically convenient but rents a substantial CPaaS layer behind the number.
4. **Telegram or Signal as secondary asynchronous channels**, not replacements for a phone number.
5. **WhatsApp Cloud API**, operationally heavy and necessarily Meta-hosted.
6. **Google Voice**, not viable for an automated agent.

A crucial limitation applies to every SMS/MMS provider: SMS/MMS is a carrier-store-and-forward service. The provider and mobile carriers necessarily process message content, and inbound MMS images normally reside temporarily on provider-hosted media servers. Thus, literal end-to-end “only wire is rented” privacy is impossible for MMS. The realistic rule is: download immediately, delete where supported, and do not use vendor AI, transcription, recording, or long-term storage.

Prices below are USD, pay-as-you-go list prices as checked on **August 27, 2026**. Carrier pass-through charges, taxes, emergency-service fees, registration resubmissions, international destinations, and hosting/electricity are additional.

---

## At-a-glance PSTN comparison

| Option | One US number | US voice | SMS / MMS | MMS image delivery | Live two-way audio to local AI | Strict-rule fit |
|---|---:|---:|---:|---|---|---|
| **Twilio** | $1.15/mo | Out $0.0140/min; in $0.0085/min; Media Streams +$0.0044/min | SMS $0.0083 each direction; MMS out $0.022, in $0.0165, plus carrier fees | Webhook contains provider-hosted media URLs | Yes, bidirectional WebSocket | Weak |
| **Telnyx Voice API** | $1.00/mo | SIP starts out $0.005/min, in $0.0032/min; Voice API +$0.002/min; media stream +$0.0035/min | SMS $0.004 each direction; MMS out $0.015, in $0.005, plus carrier fees | Webhook `media[]` contains expiring URLs | Yes, bidirectional RTP/audio over WebSocket | Medium |
| **Wholesale SIP DID, e.g. VoIP.ms** | From $1.10/mo | Example US DID: in $0.009/min; US outbound about $0.01/min | SMS $0.0075 each direction; MMS $0.02 each direction | Provider/API dependent | Yes, natively through SIP/RTP into PBX | Best |
| **Google Voice** | Free consumer tier, or $10/mo standalone Starter | Domestic calling bundled rather than metered on listed plans | Consumer product; no supported programmable pricing/API | No supported agent webhook | No supported programmable stream | Not viable |

Twilio prices: [US Voice pricing](https://www.twilio.com/en-us/voice/pricing/us), [US SMS/MMS pricing](https://www.twilio.com/en-us/sms/pricing/us).  
Telnyx prices: [voice-agent component rates](https://telnyx.com/pricing/voice-ai-agents), [SIP trunking rates](https://telnyx.com/pricing/elastic-sip), [Messaging API pricing](https://telnyx.com/pricing/messaging).  
VoIP.ms prices: [VoIP.ms pricing](https://voip.ms/pricing), with a representative New York DID example in its [service explanation](https://wiki.voip.ms/article/How_it_works).  
Google Voice prices and capabilities: [Google Voice standalone-plan comparison](https://support.google.com/voice/answer/16515632?hl=en).

---

# 1. Twilio Programmable Voice and Messaging

## Cost

A US local number is **$1.15/month**. Domestic local calls are **$0.0140/min outbound** and **$0.0085/min inbound**. Bidirectional Media Streams add **$0.0044/min**, making the published platform subtotal approximately:

- Inbound AI call: **$0.0129/min**
- Outbound AI call: **$0.0184/min**

These exclude carrier surcharges, transcription, TTS, recording, AI inference, and taxes. [Twilio US Voice pricing](https://www.twilio.com/en-us/voice/pricing/us)

For a US long code:

- SMS outbound: **$0.0083 per segment**
- SMS inbound: **$0.0083 per segment**
- MMS outbound: **$0.022**
- MMS inbound: **$0.0165**

Carrier fees are additional and vary by destination carrier; Twilio’s page explicitly marks the prices as platform charges plus applicable carrier fees. [Twilio US Messaging pricing](https://www.twilio.com/en-us/sms/pricing/us)

## MMS and links

Incoming MMS triggers the configured messaging webhook. Twilio supplies message fields plus **media URLs**, from which the self-hosted agent downloads the image. [Twilio MMS documentation](https://www.twilio.com/en-us/messaging/channels/mms)

Plain links work as ordinary SMS text, subject to segment length and carrier filtering. SMS is billed by segment rather than logical message. [Twilio US Messaging pricing](https://www.twilio.com/en-us/sms/pricing/us)

## Real-time voice

Twilio’s `<Connect><Stream>` creates a bidirectional secure WebSocket:

- Twilio sends the caller’s μ-law/8 kHz audio to the self-hosted server.
- The server sends base64 μ-law/8 kHz audio back.
- `clear` supports interruption/barge-in.

[Twilio Media Streams overview](https://www.twilio.com/docs/voice/media-streams), [WebSocket message format](https://www.twilio.com/docs/voice/media-streams/websocket-messages)

This is a good engineering interface, but Twilio remains in the active media and call-control path. It is more than a passive DID/SIP wire.

## A2P 10DLC burden for one person

A personal AI sending application-generated messages from a US local number should assume it is A2P traffic, even if there is only one user. Twilio offers **Sole Proprietor** registration for a US/Canadian individual without an EIN:

- Brand registration: **$4 one time**
- Campaign review: **$15 per submission**
- Campaign maintenance: **$2/month**
- One campaign and one phone number
- Identity/mobile-phone verification and declared use case
- Approximately 3,000 US segments/MMS per day, with a hard 1,000/day T-Mobile limit

[Twilio 10DLC pricing and sole-proprietor explanation](https://www.twilio.com/en-us/phone-numbers/a2p-10dlc), [registration comparison](https://help.twilio.com/articles/4407882914971)

Campaign approval entails sample messages, opt-in language, STOP/HELP handling, privacy-policy/terms material, and manual vetting. Twilio estimates campaign approval at under a week but does not guarantee a timeline. [Twilio A2P overview](https://www.twilio.com/en-us/phone-numbers/a2p-10dlc)

Therefore the realistic idle monthly floor for voice plus registered local-number messaging is approximately **$3.15/month**: $1.15 number + $2 campaign, excluding usage and initial $19 registration/review.

## Data-path verdict

**Fails the strongest interpretation.** Twilio terminates call signaling, handles media framing/WebSockets, generates webhooks, temporarily hosts MMS media, and records billing/metadata. You can keep transcription, AI, TTS, memory, and durable content on your own server, but Twilio is still a hosted application layer behind the number.

---

# 2. Telnyx

Telnyx can be used in two materially different ways:

- **Voice API + media WebSockets**, broadly comparable to Twilio.
- **Elastic SIP trunk directly into Asterisk/FreeSWITCH**, much closer to the wholesale-DID model.

## Cost

Published US component prices include:

- US local number: **$1.00/month**
- SIP inbound: from **$0.0032/min**
- SIP outbound: from **$0.005/min**
- Voice API platform fee: **$0.002/min**
- WebSocket media streaming: **$0.0035/min**

[Telnyx component pricing](https://telnyx.com/pricing/voice-ai-agents), [Elastic SIP pricing](https://telnyx.com/pricing/elastic-sip)

Consequently, a Voice API/WebSocket AI call starts around:

- Inbound: **$0.0087/min**
- Outbound: **$0.0105/min**

A direct SIP-to-PBX deployment avoids the Voice API and WebSocket-media add-ons and uses the SIP rates. Exact destination prefixes can differ; “starting at” is not a guarantee for every US number. [Telnyx SIP pricing](https://telnyx.com/pricing/elastic-sip)

Long-code Messaging API base charges are:

- SMS out/in: **$0.004 per segment**
- MMS outbound: **$0.015**
- MMS inbound: **$0.005**
- Carrier fees additional

[Telnyx Messaging pricing](https://telnyx.com/pricing/messaging)

## MMS and links

An inbound SMS or MMS produces a `message.received` webhook. MMS payloads contain a `media` array with URL, content type, size, and hash. Telnyx says its MMS media links expire after 30 days, so the receiver should immediately download anything it needs. [Telnyx inbound-message documentation](https://developers.telnyx.com/docs/messaging/messages/receive-message), [webhook payload documentation](https://developers.telnyx.com/docs/messaging/messages/receiving-webhooks)

Links work in ordinary SMS text, with the same carrier filtering and segment-count concerns as Twilio.

## Real-time voice

Telnyx supports bidirectional WebSocket streaming. It can return RTP or audio to the call and supports PCMU, PCMA, G.722, Opus, AMR-WB, and 16 kHz linear PCM. The last option is attractive for local speech models because it avoids an extra μ-law decode/resample boundary. [Telnyx Media Streaming documentation](https://developers.telnyx.com/docs/voice/programmable-voice/media-streaming)

Alternatively, direct SIP places RTP into the self-hosted PBX. Asterisk or FreeSWITCH can then bridge audio to a local process without a Telnyx-specific streaming service. Telnyx documents assigning a number directly to a SIP connection. [Telnyx SIP trunk product documentation](https://telnyx.com/products/sip-trunks)

## Registration and KYC

For a sole proprietor without an EIN, Telnyx requires:

- Name, address, birth date, and other personal information
- A US/Canadian mobile number
- SMS OTP verification
- One brand, one campaign, and one phone number

Published sole-proprietor fees are **$4 brand**, **$15 campaign submission**, and **$2/month**. [Telnyx Sole Proprietor registration](https://developers.telnyx.com/docs/messaging/10dlc/sole-proprietor)

Telnyx’s more recently updated fee page lists standard registration as $4.50 brand, $15 campaign review, and $1.50–$10/month depending on campaign, while retaining **$2/month** for a sole-proprietor campaign. [Telnyx 10DLC fees](https://support.telnyx.com/en/articles/5634625-10dlc-fees-and-charges)

Campaign documentation requires explicit SMS opt-in, terms/privacy links, sample messages, and carrier review. Resubmission can incur another $15. [Telnyx campaign compliance requirements](https://support.telnyx.com/en/articles/9940291-10dlc-campaign-compliance-requirements)

## Data-path verdict

- **Voice API/WebSocket mode:** similar strict-rule problem to Twilio.
- **Direct SIP mode:** substantially better. Telnyx supplies the DID, PSTN interconnection, SIP signaling, and RTP transport; call logic and AI stay local.
- **Messaging:** still hosted API/webhook delivery with temporary Telnyx media storage.

The direct-SIP configuration is one of the strongest practical choices.

---

# 3. Wholesale SIP DID + self-hosted PBX

Examples include VoIP.ms and Flowroute, fronted by:

- Asterisk
- FreeSWITCH
- FreePBX or FusionPBX as management layers

This architecture most closely matches the rule:

```text
PSTN/mobile network
        │
rented DID + SIP/RTP transport
        │
self-hosted Asterisk/FreeSWITCH
        │
local STT → local agent/LLM → local TTS
```

## Representative VoIP.ms cost

VoIP.ms publishes:

- US local DID: from **$1.10/month**
- One-time DID setup: from **$0.40**
- Long-code SMS: **$0.0075 sent or received**
- Long-code MMS: **$0.02 sent or received**

[VoIP.ms pricing](https://voip.ms/pricing)

Its documentation gives a representative New York per-minute DID at **$1.10/month + $0.009/min inbound**, and US outbound at approximately **$0.01/min**. Rates vary by DID, route, and destination. [VoIP.ms service/rate explanation](https://wiki.voip.ms/article/How_it_works)

I could not verify a current public Flowroute self-service rate card with sufficiently clear one-number, voice, SMS, and MMS values, so I have not invented Flowroute figures.

## Voice architecture

SIP/RTP is inherently suitable for self-hosting:

- The provider routes inbound SIP to your public PBX.
- Your PBX answers, originates calls, handles DTMF, queues, routing, and recordings.
- Audio can be passed to a local pipeline with Asterisk ARI/AudioSocket/external-media mechanisms or FreeSWITCH media bugs/ESL.
- Outbound calls originate through the same SIP trunk.

No hosted “media stream” product is necessary; RTP already is the media stream.

The tradeoff is operational responsibility: NAT, firewalling, certificates, SIP authentication, fail2ban/rate limits, toll-fraud protection, codecs, jitter buffers, RTP port ranges, STIR/SHAKEN configuration, and PBX patching.

## SMS/MMS caveat

A SIP trunk by itself does not necessarily carry SMS/MMS. These often arrive through a separate provider REST API, polling interface, email forwarding, or webhook. That weakens the architectural purity compared with voice.

VoIP.ms publicly confirms SMS and MMS service and prices, but I could not verify from current public documentation all of the following:

- That every MMS-capable DID delivers inbound media to an arbitrary webhook
- The precise inbound-media URL lifetime
- Whether media can be programmatically deleted immediately
- Whether new one-person accounts can complete sole-proprietor 10DLC entirely self-service

Treat these as pre-purchase questions. Do not assume that “SMS/MMS supported” means a clean real-time webhook with image bytes or short-lived URLs.

## 10DLC burden

Using a wholesale carrier does **not** exempt application-generated US long-code messaging from A2P registration. Registration is a US carrier ecosystem requirement, not merely a Twilio product feature. The exact portal, fee markup, and sole-proprietor availability vary by wholesale provider. Telnyx explicitly describes registration as required before sending US A2P long-code messages. [Telnyx 10DLC registration documentation](https://developers.telnyx.com/docs/messaging/10dlc/brand-registration/index)

For a one-user system, ask whether the provider offers:

- Sole-proprietor registration without EIN
- One number/one campaign
- Personal or “conversational/customer care” use-case approval
- MMS as well as SMS registration
- Webhook delivery
- STOP/HELP automation
- Carrier-fee pass-through schedule

## Data-path verdict

**Best strict-rule fit for voice.** The carrier necessarily sees signaling and transports encoded audio, but call-control logic, recordings, speech processing, agent memory, and generated audio can all remain on your machine.

For MMS, the provider remains a store-and-forward application intermediary. That is unavoidable with conventional carrier MMS.

---

# 4. Google Voice

## Cost and ordinary functionality

Google currently lists:

- Consumer Google Voice: **$0**
- Standalone Voice Starter: **$10/month**
- Standalone Voice Standard: **$20/month**

These products provide apps, calling, texting, voicemail transcripts, forwarding, and—in paid tiers—features such as desk-phone support and call recording. [Google Voice standalone plans](https://support.google.com/voice/answer/16515632?hl=en)

## API question

I found **no supported public Google Voice API** for:

- Sending or receiving consumer SMS/MMS
- Receiving message webhooks
- Answering or originating calls programmatically
- Streaming two-way call media
- Controlling a Google Voice number from a self-hosted agent

The APIs sometimes called “Google Voice APIs” in unofficial projects are generally browser automation, reverse-engineered private endpoints, or unrelated Google Cloud speech services.

Worse, Google Voice’s acceptable-use policy explicitly prohibits using scripts to send automated messages and prohibits automating the system to place calls. [Google Voice Acceptable Use Policy](https://support.google.com/voice/answer/9230450?hl=en)

## Verdict

**Not viable.** Even if browser automation could be made to work temporarily, it would be unsupported, fragile, contrary to the published automation restrictions, and unable to provide a proper low-latency two-way media stream.

What I could not verify is an official Google statement literally saying “Google Voice has no API.” The conclusion is based on the absence of such an API from official developer offerings, the feature documentation, and the explicit anti-automation policy.

---

# Messaging-app fallbacks

These are useful for voice notes, photos, links, and long text, but they are not equivalent to a PSTN phone number. The user must install and use the corresponding app.

They also fail the literal “only the wire is rented” rule: Telegram, Signal, or Meta servers necessarily carry and queue the content.

## Telegram Bot API

### Capabilities and cost

Telegram’s Bot API supports:

- Text and links
- Photos
- Attachments
- Incoming and outgoing voice notes
- Webhooks or long polling

The Bot API and Telegram client APIs are generally free; paid broadcast capacity applies only above Telegram’s free broadcast limits, which is irrelevant to a single-user bot. [Telegram APIs](https://core.telegram.org/), [Bots FAQ and limits](https://core.telegram.org/bots/faq)

Incoming media is represented by a file identifier and downloaded using `getFile`. Telegram documents a 20 MB bot-download limit. Bots can send voice notes and photos using `sendVoice` and `sendPhoto`. [Telegram Bot API](https://core.telegram.org/bots/api/)

### Voice calls

The ordinary Bot API supports **voice-note files, not live bot voice calls**. There is no Bot API equivalent of answering a Telegram call and streaming its audio to a self-hosted pipeline.

### Hosting/data

The bot program can run locally, but Telegram states that its intermediary server handles Bot API encryption and communication. Thus messages and media necessarily pass through Telegram infrastructure. [Telegram API architecture](https://core.telegram.org/)

### Friction

Low: create a bot with BotFather, retain the token, and use polling or expose HTTPS for a webhook. No 10DLC or business verification.

**Best asynchronous fallback.**

---

## Signal with `signal-cli`

### Capabilities and cost

`signal-cli` is an unofficial, self-hostable command-line client supporting:

- Send/receive messages
- Attachments, including photos
- Voice-note attachments
- Local daemon mode
- Unix socket, TCP, HTTP, DBus, or JSON-RPC integration

[signal-cli manual](https://github.com/AsamK/signal-cli/blob/master/man/signal-cli.1.adoc), [JSON-RPC interface](https://github.com/AsamK/signal-cli/blob/master/man/signal-cli-jsonrpc.5.adoc)

There is no Signal per-message API fee, but registration requires a phone number able to receive an SMS or call. [signal-cli README](https://github.com/AsamK/signal-cli)

### Voice calls

`signal-cli` is useful for messages and attachments; I could not verify supported automated live Signal call answering or bidirectional call-audio streaming. Treat it as **voice notes only**, not a live calling API.

### Hosting/data

The integration and cryptographic keys run locally. Signal servers still transport encrypted envelopes and attachments. This is stronger than a conventional cloud bot API for content confidentiality, but it still uses Signal’s external service and is not the rented phone wire.

### Friction and risk

Medium:

- Unofficial client
- Must be kept current with Signal server changes
- Project warns that old releases can stop working
- Phone registration/linking required
- More maintenance than Telegram

[signal-cli maintenance warning](https://github.com/AsamK/signal-cli)

**Best privacy-oriented messaging fallback, but least operationally stable.**

---

## WhatsApp Cloud API

### Capabilities

WhatsApp Cloud API supports text, links, images, audio/voice media, and webhook delivery. It is a business messaging product hosted by Meta, not a self-hostable WhatsApp transport.

As of the research date, I could not verify a generally available first-party Cloud API mechanism that lets a small deployment answer ordinary WhatsApp voice calls and stream the live media to its own pipeline. Therefore this comparison treats it as **voice notes, photos, and links—not true programmable calls**.

### Cost

Cloud API does not have a simple “one number per month” price comparable to a DID. Billing is primarily per delivered business message/template and depends on category and the recipient’s country.

Meta’s March 2026 pricing documentation says:

- Non-template messages within the 24-hour customer-service window are free.
- Template-message prices depend on category and destination country.

A preserved copy of that Meta documentation is available here: [WhatsApp Business Platform pricing documentation mirror](https://support.chatarchitect.com/books/meta-whatsapp/page/pricing-on-the-whatsapp-business-platform-developer-documentation).

However, sources published in July 2026 report that Meta intends to begin charging service/free-form messages on **October 1, 2026**, with final rates not yet published at the time checked. [2026 pricing-change summary](https://alcmeon.helpjuice.com/en_US/facturation-par-meta-des-modeles-de-message)

Therefore I cannot give a reliable fixed “per message” US figure for the whole remainder of 2026. The amount depends on message category, date, and Meta’s then-current rate card.

### Friction

High:

- Meta business portfolio
- WhatsApp Business Account
- Business/identity verification and display-name review
- Phone-number enrollment
- Template approval for business-initiated messages
- 24-hour customer-service-window rules
- Payment method and policy compliance

### Hosting/data

**Fails the strict rule outright.** “Cloud API” is Meta-hosted at `graph.facebook.com`; message and media processing necessarily runs through Meta infrastructure. The old on-premises Business API is not a practical new-deployment escape hatch.

**Useful only when WhatsApp reach matters more than self-hosting purity.**

---

# Self-hosted real-time speech stack

## Fully local cascade

A practical local call loop is:

```text
SIP/RTP or WebSocket audio
  → resample/VAD/echo control
  → faster-whisper
  → local LLM/tool agent
  → Piper or Kokoro TTS
  → PBX/provider media return
```

### Speech recognition

`faster-whisper` supports CPU, CUDA, quantization, multiple Whisper model sizes, and concurrent workers. [faster-whisper implementation documentation](https://github.com/SYSTRAN/faster-whisper/blob/master/faster_whisper/transcribe.py)

A published laptop RTX 3060 benchmark transcribed 13 minutes with `large-v3-turbo` in about 19.2 seconds under one tested configuration—roughly 40× faster than audio duration—but this is an offline benchmark, not turn latency. Hardware, VAD, chunking, language, and beam settings materially change results. [faster-whisper benchmark](https://github.com/SYSTRAN/faster-whisper/issues/1030)

For interactive calls, reasonable engineering targets—not vendor guarantees—are:

- Partial transcript: **150–500 ms** after sufficient speech accumulates
- End-of-turn detection: **300–800 ms** after the caller stops
- Local LLM first tokens: **50–800 ms**, highly hardware/model dependent
- TTS first playable chunk: **50–300 ms**
- Total perceived reply delay: roughly **0.7–2.0 seconds** on a well-tuned GPU system; **2–5+ seconds** on CPU-heavy or poorly tuned systems

Endpointing is often the dominant latency, not raw Whisper inference.

### Local TTS

Piper is designed as fast, offline neural TTS, although the original Rhasspy repository was archived in October 2025 and development moved elsewhere. [Original Piper repository and migration notice](https://github.com/rhasspy/piper)

Kokoro is another attractive local TTS option, generally with better voice naturalness at somewhat greater integration/model cost. I could not locate an authoritative, hardware-normalized Kokoro latency benchmark suitable for quoting a universal number; benchmark it on the intended host.

For phone audio, generate incrementally and start sending the first phrase before the whole response is synthesized. Asterisk/FreeSWITCH should support barge-in by cancelling queued TTS when VAD detects caller speech.

## Rented speech-to-speech alternatives

### OpenAI Realtime

OpenAI Realtime provides native speech-to-speech through WebRTC, WebSocket, or SIP. Current `gpt-realtime` prices are:

- Audio input: **$32 per million audio tokens**
- Audio output: **$64 per million audio tokens**
- Text input/output: **$4/$16 per million tokens**

[OpenAI `gpt-realtime` model and pricing](https://developers.openai.com/api/docs/models/gpt-realtime), [Realtime API interfaces](https://platform.openai.com/docs/api-reference/realtime)

It reduces cascade latency and simplifies interruption handling, but raw caller audio and conversational context leave the self-hosted machine. It therefore violates the strict rule.

### Gemini Live

Gemini Live provides real-time bidirectional audio over WebSockets. Google recommends 20–40 ms audio chunks and warns against large client buffers. [Gemini Live best practices](https://ai.google.dev/gemini-api/docs/live-api/best-practices?hl=en), [WebSocket guide](https://ai.google.dev/gemini-api/docs/live-api/get-started-websocket)

Pricing is token-based rather than a stable flat call-minute charge, with accumulated session context potentially rebilled each turn unless context compression is configured. Google’s pricing page gives model-specific audio rates; for example, Gemini 3.5 Live Translate is approximately **$0.0368/min combined audio input and output** under the stated 25-token/second assumptions. [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing)

Gemini Live also violates the strict rule because audio and context are processed by Google.

---

# Ranked recommendation

## 1. Wholesale SIP DID + Asterisk/FreeSWITCH

**Why first:** fewest rented components. The provider rents the number and PSTN/SIP path; the PBX, call logic, media, STT, LLM, TTS, recordings, and memory stay local.

Preferred design:

- One low-cost US SIP DID
- TLS/SRTP where the provider supports it
- Asterisk or FreeSWITCH on a hardened VM
- Local VAD and echo cancellation
- `faster-whisper` plus local LLM
- Piper for minimum compute or Kokoro for better voice quality
- Separate SMS/MMS provider interface only if its webhook/media behavior is acceptable

Main pain: PBX operations and inconsistent wholesale SMS/MMS APIs.

## 2. Telnyx DID in direct SIP mode

**Why second:** nearly the same architecture, clearer APIs and documentation, inexpensive number/voice rates, strong codec support, and a clean upgrade path to WebSocket media if desired.

Use direct SIP rather than Voice API media streaming when strict self-hosting is the priority. Add Telnyx Messaging only after completing sole-proprietor 10DLC.

## 3. Telnyx Voice API + Messaging

**Why third:** lower published base rates than Twilio, good bidirectional streaming, excellent MMS webhooks, and explicit sole-proprietor registration. It rents a hosted programmable-media layer, however.

## 4. Twilio Programmable Voice + Messaging

**Why fourth:** easiest documentation and mature webhook/media-stream ecosystem, but more expensive and furthest from “only the wire is rented” among credible PSTN choices. Sole-proprietor 10DLC is available but still involves campaign paperwork, one-time fees, and $2/month maintenance.

## 5. Telegram Bot API as a fallback channel

Use for photos, links, long messages, and voice notes. It is inexpensive and easy but not a phone-call channel and is Telegram-hosted.

## 6. Signal through `signal-cli`

Use when encrypted messaging and local key custody outweigh maintenance risk. Do not depend on it for true live calls or as the sole always-on access path.

## 7. WhatsApp Cloud API

Choose only when the user strongly prefers WhatsApp. It has the most business-verification and policy friction, changing pricing, no verified general live-call stream for this design, and an unavoidable Meta-hosted application layer.

## 8. Google Voice

Do not use it. It lacks the supported programmable interfaces required for the project, and its acceptable-use policy prohibits the relevant automation.

---

# Items I could not verify

- A current official statement using the exact words “Google Voice has no API”; official documentation nevertheless exposes no suitable API, while the acceptable-use policy prohibits scripted calling/messaging.
- A complete current Flowroute self-service price sheet covering one US DID, inbound/outbound voice, SMS, MMS, and all carrier fees.
- Whether every VoIP.ms MMS-capable DID provides arbitrary inbound webhooks containing downloadable image URLs, their retention lifetime, and deletion controls.
- Current VoIP.ms sole-proprietor 10DLC fees and whether registration is fully self-service for a non-business individual.
- A universally available WhatsApp Cloud API live voice-call streaming interface appropriate to a single-user bot.
- Final WhatsApp US service-message prices expected after the reported October 1, 2026 pricing change.
- Hardware-independent latency figures for Kokoro or Piper; local TTS and end-to-end turn latency must be benchmarked on the intended machine.
- Exact carrier pass-through fees for every Twilio/Telnyx message. They depend on the recipient’s carrier and can change independently of the provider platform price.
