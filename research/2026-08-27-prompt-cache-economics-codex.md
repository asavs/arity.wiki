# Provider prompt-cache economics

_As of August 27, 2026. Scope: text-generation API prompt/KV caching, not stored conversation objects or OpenRouter’s separate identical-response cache._

## Executive summary

| Provider | Enablement | Warm-cache window | Read price | Cache survives model switch? | Cross-key behavior |
|---|---|---:|---:|---|---|
| Anthropic | Opt-in; top-level automatic breakpoint or explicit block breakpoints | 5 min default; 1 hour option; reads refresh | 0.10× input | No | Yes within the same workspace; not across workspaces |
| OpenAI GPT‑5.6 | Automatic by default; explicit breakpoints optional | At least 30 min | 0.10× input | No | Could not verify beyond organization isolation |
| Google Gemini | Implicit automatic; explicit named caches also available | Implicit: documented 24-hour in-memory TTL; explicit: 1-hour default, arbitrary TTL | 0.10× on Gemini 3.1 Pro | No | Yes within the same Google project |
| xAI | Automatic; stable conversation/cache key recommended | No guaranteed TTL; evictable at any time | 0.25× on Grok 4.6 | No practical portability | Could not verify |
| OpenRouter | Delegates prompt caching to the selected model/provider; sticky routing added | Underlying provider’s TTL | Underlying provider’s price | No | Could not verify for prompt caches; response cache is definitely API-key scoped |

## Common interpretation

“Single-model scope” below means that cached KV tensors cannot be reused by a model with different weights or tokenization. Even when documentation does not literally say “switching models invalidates the cache,” a cache object/key includes or is routed by model, so switching from Sonnet to Opus, Terra to Sol, Gemini Pro to Flash, or one Grok version to another should be treated as a cold recast.

The dollar calculations include only the reusable **100,000-token prefix**, not the new user message, generated output, tools, long-context surcharges, priority processing, or taxes.

---

# 1. Anthropic Claude

## Behavior

- **Automatic or explicit?** Opt-in, but both modes exist. A top-level `cache_control` automatically advances the breakpoint; block-level `cache_control` creates explicit breakpoints. It is not enabled merely by sending a repeated prefix. [Anthropic prompt-caching documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- **TTL:** The default is **5 minutes**; `"ttl": "1h"` provides a **1-hour** cache. [Anthropic TTL documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- **Does a read refresh TTL?** Yes. Every cache read refreshes the lifetime, measured from the start of that request. [Anthropic cache-lifetime documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- **Prices:** A 5-minute write is **1.25×** normal input, a 1-hour write is **2.00×**, and a read/refresh is **0.10×**. [Anthropic pricing table](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- **Minimum prefix:** For current flagship Claude Fable 5, **512 tokens** on the Claude API; Bedrock requires **1,024 tokens**. Other active Claude models range from **1,024 to 4,096 tokens**. [Anthropic cache limitations](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- **Model switching:** Treat the cache as model-specific. A request names the model whose KV representation is created; switching models is not listed as a portable-cache operation. Anthropic’s exact-match and model-specific minimums support this conclusion. [Anthropic caching documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- **Keys/accounts:** Since **February 5, 2026**, direct Claude API caches are isolated by **workspace**, not API key. Therefore, separate API keys or seats in the same workspace can hit the same cache; keys in different workspaces cannot. Bedrock and Google Cloud retain organization-level isolation. [Anthropic cache-isolation documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

## 100k-token flagship example: Claude Fable 5

Claude Fable 5 costs **$10 per million normal input tokens**, **$12.50 per million 5-minute writes**, **$20 per million 1-hour writes**, and **$1 per million cache reads**. [Anthropic pricing table](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

| Operation | 100k-prefix cost |
|---|---:|
| Cold turn without caching | **$1.00** |
| Cold turn creating 5-minute cache | **$1.25** |
| Cold turn creating 1-hour cache | **$2.00** |
| Warm read | **$0.10** |
| Penalty for losing a warm cache | **$0.90** versus a normal cold input turn |

## Cadence recommendation

- Use the 5-minute cache when messages begin less than **5 minutes** apart; every successful read resets that window. [Anthropic cache-lifetime documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- Use the 1-hour cache when messages begin between roughly **5 and 60 minutes** apart. [Anthropic 1-hour guidance](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- Economically, one reuse repays a 5-minute write: **1.25 + 0.10 = 1.35×**, versus **2.00×** for two uncached turns.
- A 1-hour write needs at least two warm reuses to beat three uncached turns: **2.00 + 2×0.10 = 2.20×**, versus **3.00×**. With only one reuse it costs **2.10×**, slightly more than two uncached turns.

---

# 2. OpenAI

## Behavior

- **Automatic or explicit?** GPT‑5.6 defaults to one implicit automatic breakpoint, and supports up to **four** explicit breakpoints. Setting `mode: "explicit"` disables the implicit breakpoint. [OpenAI Responses API reference](https://developers.openai.com/api/reference/cli/resources/responses/methods/create)
- **TTL:** GPT‑5.6’s `prompt_cache_options.ttl` defaults to **30 minutes**, currently the only supported minimum-lifetime value. The older `prompt_cache_retention: "24h"` setting is deprecated and expresses a maximum-retention policy, not the GPT‑5.6 minimum TTL. [OpenAI Responses API reference](https://developers.openai.com/api/reference/cli/resources/responses/methods/create)
- **Does a read refresh TTL?** OpenAI promises a **30-minute minimum cache life**, but I could not find current GPT‑5.6 documentation saying that each read restarts that minimum.
- **Prices:** GPT‑5.6 cache writes are **1.25×** normal input and reads are **0.10×** normal input. [OpenAI GPT‑5.6 announcement](https://openai.com/index/gpt-5-6/)
- **Minimum prefix:** OpenAI’s published general prompt-caching threshold is **1,024 tokens**. [OpenAI prompt-caching documentation](https://openai.com/index/api-prompt-caching/)
- **Model switching:** No. The cache is used as part of model inference and the request explicitly selects `gpt-5.6-sol`, `gpt-5.6-terra`, or `gpt-5.6-luna`; switching among them must be considered a new cache. [OpenAI GPT‑5.6 model guidance](https://developers.openai.com/api/docs/guides/latest-model)
- **Keys/accounts:** OpenAI explicitly states caches are not shared between organizations. I could not verify from current official documentation whether distinct API keys in one project, or keys in separate projects in one organization, share cache entries. [OpenAI prompt-caching documentation](https://openai.com/index/api-prompt-caching/)

## 100k-token flagship example: GPT‑5.6 Sol

The current promotional standard rate is **$4 per million input tokens** and **$0.40 per million cached input tokens**, with cache writes billed at **1.25×** input. The promotion is stated to remain available at least through **November 21, 2026**. [GPT‑5.6 Sol model page](https://developers.openai.com/api/docs/models/gpt-5.6-sol)

| Operation | 100k-prefix cost |
|---|---:|
| Cold turn without caching | **$0.40** |
| Cold turn writing the cache | **$0.50** |
| Warm read | **$0.04** |
| Penalty for losing a warm cache | **$0.36** versus a normal cold input turn |

One reuse repays the write premium: **1.25 + 0.10 = 1.35×**, compared with **2.00×** for two uncached turns.

## Cadence recommendation

Use **N < 30 minutes** as the conservative threshold for staying on GPT‑5.6 Sol rather than switching. OpenAI guarantees a cache lifetime of at least **30 minutes**, but because read-refresh semantics are not documented, do not assume an indefinitely sliding 30-minute session without measuring `cached_tokens`. [OpenAI GPT‑5.6 caching guide](https://openai.com/index/builders-guide-to-gpt-5-6/)

Switching between Terra and Sol loses the model-specific cache even though both are GPT‑5.6 variants.

---

# 3. Google Gemini

## Behavior

- **Automatic or explicit?** Both:
  - Implicit caching is automatic on Gemini **2.5 and newer**.
  - Explicit caching creates a named `CachedContent` resource. [Gemini context-caching guide](https://ai.google.dev/gemini-api/docs/generate-content/caching)
- **TTL:**
  - Explicit caching defaults to **1 hour**, with no documented minimum or maximum TTL; it can be updated through `caches.update`. [Gemini explicit-caching guide](https://ai.google.dev/gemini-api/docs/generate-content/caching)
  - Google’s ZDR documentation says implicit in-memory caches have a **24-hour TTL** and are project-isolated. This is a retention ceiling, not a guarantee that a matching prefix remains resident or yields a hit for the entire period. [Gemini ZDR documentation](https://ai.google.dev/gemini-api/docs/zdr)
- **Does a read refresh TTL?**
  - Explicit: no automatic refresh is documented. The resource exposes a fixed `expire_time`; extending it requires an explicit update.
  - Implicit: could not verify whether a read restarts the documented 24-hour TTL.
- **Prices on Gemini 3.1 Pro:** normal input is **$2 per million tokens** for prompts up to **200k tokens**; cached context reads are **$0.20 per million**, or **0.10×**; explicit storage is **$4.50 per million cached tokens per hour**. [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing)
- **Cache-write ratio:**
  - Implicit: no separate write line item; the cold request pays normal input, effectively **1.00×** for the first turn.
  - Explicit: the reusable tokens incur cached-token usage plus storage rather than a single universal write multiplier. It therefore cannot be represented accurately by one fixed ratio: storage varies with TTL. [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing)
- **Minimum prefix:** Gemini 3.1 Pro Preview requires **4,096 tokens**. [Gemini caching guide](https://ai.google.dev/gemini-api/docs/generate-content/caching)
- **Model switching:** No. An explicit cache’s `model` field is required and immutable. A cache created for Gemini 3.1 Pro cannot be attached to Gemini Flash. [Gemini caching API](https://ai.google.dev/api/caching)
- **Keys/accounts:** Implicit caching is isolated at the Google **project** level. Thus multiple API keys authenticating the same project can potentially share it; different projects cannot. [Gemini ZDR documentation](https://ai.google.dev/gemini-api/docs/zdr)

## 100k-token flagship example: Gemini 3.1 Pro Preview

| Operation | 100k-prefix cost |
|---|---:|
| Cold normal input | **$0.20** |
| Warm cached-context read | **$0.02** |
| Explicit storage for one hour | **$0.45** |
| Penalty for losing a warm cache | **$0.18** per turn, excluding storage |

The storage charge materially changes explicit-cache economics. Keeping a 100k cache for one hour costs **$0.45**, more than two full uncached 100k inputs at **$0.40** total. Explicit caching is therefore attractive only when the cache receives several reads during its lifetime, or when latency predictability matters.

## Cadence recommendation

- For automatic implicit caching, same-model reuse is always cheaper when it hits, but Google does not document a reliable inter-message hit window. The only official numeric ceiling I found is **24 hours**, and it is not a residency guarantee. Monitor `total_cached_tokens`. [Gemini ZDR documentation](https://ai.google.dev/gemini-api/docs/zdr)
- For an explicit 100k Gemini 3.1 Pro cache, with one follow-up per interval and a normal input baseline, approximate break-even is:
  
  `0.20 cold/create + 0.02 read + 0.45 × N/60 < 0.40 for two uncached turns`

  giving **N < 24 minutes**, under the simplifying assumption that storage is retained only until the follow-up. The source rates are from [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing).
- For longer gaps, shorten the explicit TTL, update it only when needed, or recast rather than maintaining paid storage.

---

# 4. xAI

## Behavior

- **Automatic or explicit?** Automatic. xAI recommends a stable `x-grok-conv-id` for Chat Completions or `prompt_cache_key` for Responses so requests reach the same server. [xAI prompt-caching guide](https://docs.x.ai/developers/advanced-api-usage/prompt-caching)
- **TTL:** No guaranteed TTL is published. xAI says entries may be evicted at any time because of server load or restarts. [xAI cache FAQ](https://docs.x.ai/developers/advanced-api-usage/prompt-caching/best-practices)
- **Does a read refresh TTL?** Could not verify; there is no promised TTL to refresh.
- **Prices on Grok 4.6:** normal input is **$2 per million** and cached input is **$0.50 per million**, so reads cost **0.25×** normal input. [Grok 4.6 model page](https://docs.x.ai/developers/models/grok-4.6)
- **Cache writes:** No separate cache-write charge is documented; the cold request pays full normal input, effectively **1.00×**.
- **Minimum prefix:** Could not find an official numeric minimum in current xAI documentation.
- **Model switching:** Treat caches as model-specific and non-portable. The routing key helps reach the same server, but xAI gives no mechanism for applying one model’s KV state to another model.
- **Keys/accounts:** Could not find official documentation stating whether two API keys in the same xAI team can share prompt-cache entries.

## 100k-token flagship example: Grok 4.6

| Operation | 100k-prefix cost |
|---|---:|
| Cold normal input | **$0.20** |
| Warm cached-input read | **$0.05** |
| Penalty for losing a warm cache | **$0.15** |

These are short-context rates because **100k** is below Grok 4.6’s **200k-token** long-context threshold. At or above that threshold, xAI doubles input and cached-input rates. [xAI pricing](https://docs.x.ai/developers/pricing)

## Cadence recommendation

There is no defensible numeric **N**. Stay on the same Grok model and preserve the same conversation ID whenever you want a cache hit, but design for a cold miss on every request. xAI explicitly says eviction can occur at any time. [xAI cache FAQ](https://docs.x.ai/developers/advanced-api-usage/prompt-caching/best-practices)

---

# 5. OpenRouter

## What OpenRouter actually caches

For a growing assistant conversation, OpenRouter prompt caching is primarily the underlying provider’s cache. OpenRouter adds sticky routing so the next request reaches the same provider endpoint. A stable `session_id` activates that stickiness after the first successful request. [OpenRouter prompt-caching guide](https://openrouter.ai/docs/guides/best-practices/prompt-caching)

This differs from OpenRouter’s opt-in **response cache**, which only helps when the entire request is identical and returns the old response verbatim. That cache defaults to **300 seconds**, supports **1–86,400 seconds**, and hits are free, but it is generally unsuitable for a conversation with a new user message each turn. [OpenRouter response-caching guide](https://openrouter.ai/docs/guides/features/response-caching)

## Requested properties

- **Automatic or explicit?** Depends on the routed provider. OpenAI, Gemini and xAI are generally automatic; Anthropic requires `cache_control`, though OpenRouter supports Anthropic’s top-level automatic-breakpoint mode. [OpenRouter prompt-caching guide](https://openrouter.ai/docs/guides/best-practices/prompt-caching)
- **TTL and refresh:** The provider’s rules apply. OpenRouter does not create one universal prompt-cache TTL.
- **Prices:** Provider cache prices are passed through; OpenRouter says inference pricing has no markup, although purchasing credits has a **5.5%** fee with an **$0.80** minimum. [OpenRouter FAQ](https://openrouter.ai/docs/faq)
- **Minimum prefix:** Underlying model/provider minimum.
- **Model switching:** No. Sticky routing is tracked per model, and changing the model changes the inference cache. Router models can pin the selected model when `session_id` is used. [OpenRouter sticky-routing guide](https://openrouter.ai/docs/guides/best-practices/prompt-caching)
- **Keys/accounts:** OpenRouter documents sticky routing at account/model/conversation granularity, but I could not verify that provider-side prompt caches remain addressable after rotating the OpenRouter API key. Its separate response cache definitely does **not**: that cache is scoped to a single API key. [OpenRouter response-cache scoping](https://openrouter.ai/docs/guides/features/response-caching)

## 100k-token illustration

OpenRouter has no proprietary flagship text model, so the cleanest comparison is routing `openai/gpt-5.6-sol`.

Using OpenAI’s current **$4/M input** and **$0.40/M cached-input** rates gives:

| Operation | 100k-prefix cost |
|---|---:|
| Cold normal input | **$0.40** |
| Cold GPT‑5.6 cache write | **$0.50** |
| Warm read | **$0.04** |
| Switching penalty | **$0.36** |

The underlying rates come from the [GPT‑5.6 Sol model page](https://developers.openai.com/api/docs/models/gpt-5.6-sol); OpenRouter’s pass-through-pricing policy is in its [FAQ](https://openrouter.ai/docs/faq). OpenRouter’s displayed model page may lag promotional provider price changes, so verify the selected endpoint’s live pricing before dispatch.

## Cadence recommendation

Use the underlying provider’s threshold, plus a stable `session_id`:

- Claude default: **N < 5 minutes**, or **N < 60 minutes** with the 1-hour cache.
- GPT‑5.6: conservative **N < 30 minutes**.
- Gemini explicit: choose and pay for the TTL; for this 100k example, roughly **N < 24 minutes** for one follow-up.
- xAI: no guaranteed N.

If OpenRouter falls back to a different provider endpoint, expect a cold cache even without changing the model.

---

# Practical recommendation

For the handoff design rule, track cache identity as:

`provider + provider endpoint + model/snapshot + workspace/project + stable session/cache key + exact prefix`

Then:

1. **Do not switch model families while the cache is warm.** The avoided cold-prefix costs for 100k tokens are approximately:
   - Claude Fable 5: **$0.90**
   - GPT‑5.6 Sol: **$0.36**
   - Gemini 3.1 Pro: **$0.18**, before explicit-storage cost
   - Grok 4.6: **$0.15**

2. **Use the provider’s assured window, not its maximum retention, for routing decisions.**
   - Claude: sliding **5-minute** or **1-hour** window.
   - OpenAI: guaranteed minimum **30-minute** life; do not assume refresh.
   - Gemini: explicit fixed expiry under your control; implicit hits are opportunistic.
   - xAI: opportunistic only.
   - OpenRouter: underlying provider window, with `session_id` to preserve endpoint stickiness.

3. **Quota rotation:** rotate API keys only inside a documented shared cache boundary:
   - Anthropic: same workspace.
   - Gemini: same project.
   - OpenAI/xAI/OpenRouter prompt caching: test empirically before relying on it.

# Could not verify

The following facts were not stated clearly enough in current official documentation to present as guarantees:

- Whether GPT‑5.6 cache reads restart its **30-minute** minimum lifetime.
- Whether OpenAI caches are shared across distinct API keys in the same project, or across projects in the same organization.
- Whether Gemini implicit-cache reads restart its documented **24-hour** in-memory TTL.
- xAI’s minimum cacheable prefix length.
- xAI’s cache TTL or read-refresh behavior; its documentation promises no minimum residency.
- Whether xAI prompt caches are shared across API keys in one team/account.
- Whether changing only an OpenRouter API key preserves access to the same provider-side prompt cache.
- A universal OpenRouter “flagship” or universal cache price; OpenRouter is a router, so those properties belong to the selected model and endpoint.
