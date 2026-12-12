# Is Fish Audio cheaper than ElevenLabs? 2.7x to 5.3x on the English API, roughly 55% on subscriptions, and three cases where it costs more (full plan table)

Yes, on English text. Fish Audio's S2.1 Pro lists at **$15 per million UTF-8 bytes**. ElevenLabs lists **$40 per million characters** for v4 Turbo, v3 Conversational and Flash v2.5, and **$80** for Eleven v4, v3 and Multilingual v2 — about 2.7x cheaper against the budget tier and 5.3x against the flagship.

Subscriptions tell a smaller story. Divide each published plan price by the minutes it advertises and Fish Plus works out to roughly $4.50 per hour of speech and Pro to about $3.70, against $12 for ElevenLabs Starter, $10.90 for Creator and $9.90 for Pro. That's **55–60% less**, not five times less.

Two things can flip the answer. Fish bills by UTF-8 byte, so Chinese, Japanese and Korean characters cost three bytes each and the advantage disappears. And the lower price doesn't buy the same accuracy on numbers, or the same licence freedom if you plan to self-host.

> **Pick by workload.** Steady English narration: Fish Audio Plus at $15/month, or $11/month on annual billing, up to 200 minutes with commercial rights. API-only pipeline: pay-as-you-go S2.1 Pro at $15 per million bytes, no monthly fee. Scripts that read out amounts, booking references or phone numbers: stay where the numbers come out right, because there's a documented miss on the Fish side. 👉 [Compare the current Fish Audio plans and API rates](https://fish.audio/?fpr=updths)

## Every Fish Audio plan, and what each one actually buys

| Plan | Price | What's included | Terms worth knowing | Get it |
| --- | --- | --- | --- | --- |
| **Free** | $0 | 8,000 credits a month (up to ~7 minutes), 500 characters per run, 3 public voice slots | Personal, non-commercial use only; no credit card required | [Start on the free tier](https://fish.audio/?fpr=updths) |
| **Plus** | $15/month, or $11/month billed yearly ($132/year) | 250,000 credits (up to 200 minutes), 15,000 characters per run, 10 private voice slots, 1 professional slot | Commercial use on voices you own and have verified; unused credits don't roll over | [Open the Plus plan](https://fish.audio/?fpr=updths) |
| **Pro** | $100/month (yearly billing discounted) | 2,000,000 credits (up to 1,620 minutes, about 27 hours), 3 team seats, 5 professional voice slots | Same no-rollover rule; the seat count is what separates it from Plus | [Open the Pro plan](https://fish.audio/?fpr=updths) |

Fish also publishes a free API model, `s2.1-pro-free`, at $0 per million bytes. It's the cheapest way to test latency and voice quality before committing to a plan.

One upgrade rule worth writing down: if you only need more raw synthesis volume, Pro is the wrong purchase. At $15 per million bytes, generating Pro's full 27 hours through the `s2.1-pro` API costs roughly **$33.75** by ToolColumn's arithmetic, about a third of the $100 monthly price. Keep Plus for the browser editor and voice design, and push bulk batch jobs through the API.

## How much cheaper? Three ways to count, three different answers

| Method | Fish Audio | ElevenLabs | Difference |
| --- | --- | --- | --- |
| Per 1,000 characters, cheapest tier | $0.015 (S2.1 Pro) | $0.04 (v4 Turbo, Flash v2.5, v3 Conversational) | 2.7x cheaper |
| Per 1,000 characters, vs flagship | $0.015 | $0.08 (v4, v3, Multilingual v2) | 5.3x cheaper |
| Per audio hour, 54,000 characters per hour | ~$0.81 | ~$2.16 / ~$4.32 | 2.7x / 5.3x |
| Plan price divided by included minutes | Plus ≈ $4.50/hr, Pro ≈ $3.70/hr | Starter ≈ $12/hr, Creator ≈ $10.90/hr, Pro ≈ $9.90/hr | 55–60% cheaper |

Three numbers, one product pair. The per-character figures come straight off both price pages. The per-hour figures are somebody's assumption about how much text fits in a minute of speech, and the two vendors assume differently. Fish's own documentation estimates **1 million bytes ≈ 12 hours of audio**, which works out to about 83,000 bytes per audio hour and $1.25 per hour at the S2.1 Pro rate. A 54,000-character baseline gives $0.81. Neither is wrong; they describe different speaking densities.

The plan figures are a third animal again, because plans bundle credits, seats and voice-slot counts rather than raw text. That's why a reader who calculated "5x cheaper" from the API can sign up for Plus and find the saving closer to half.

The "4 to 11 times cheaper" claims still circulating are built on ElevenLabs' older prices. Its current list is $40 and $80 per million characters, and the gap narrowed when those took effect.

At scale, Fish's own comparison puts it this way: a team spending $1,000 a month on the Eleven v4 API would pay about **$190** on Fish's S3 Pro for the same character count. 👉 [Check the current per-byte API rate before you budget](https://fish.audio/?fpr=updths)

## Where the price advantage disappears

**Non-Latin scripts.** A Chinese, Japanese or Korean character occupies 3 bytes in UTF-8. At $15 per million bytes, that's $0.045 per 1,000 CJK characters — slightly *above* ElevenLabs' $0.04 per 1,000 characters on the Turbo tier. The same happens with Hindi and other Devanagari text. Fish's byte-based billing can close the gap almost entirely for these languages, which is the opposite of what the headline number suggests.

**Drama 3.** Fish's expressive model lists at **$50 per million bytes**, more than three times S2.1 Pro and well above ElevenLabs' $40 Turbo tier. There's a launch price of $10 per million bytes running through December 14, 2026 (until 08:00 UTC on December 15), after which the list rate applies. Budget-conscious narration belongs on S2.1 Pro, not Drama 3.

**Speech-to-text.** The one category that runs the other way: ElevenLabs lists $0.20–$0.22 per audio hour for batch and realtime transcription, while Fish's transcription models have been quoted at $0.36 per hour. Fish's docs currently show lower launch pricing on the newer `transcribe-2-pro` and `transcribe-stream-2` models through December 31, 2026, so check before you assume either number.

**Concurrency.** A new Fish API account starts at **5 concurrent requests**. Cumulative spend of $100 raises it to 15, and $1,000 to 50. If your pipeline fires off twenty parallel renders on day one, the per-byte price isn't the constraint you'll hit first.

## What the lower price doesn't buy

**Numbers, amounts and identifiers.** In a hands-on test published by Hash Kader at Tech Stackups on October 15, 2026, a clinic-style script containing amounts, booking references and phone numbers was read correctly by ElevenLabs across the board. Fish read **R1,249.50 as "over one million dollars."** For anything that tells a customer what they owe, that's a defect rather than a stylistic quirk.

**Leaderboard position.** The two vendors describe the same arena differently and the dates matter. When Haass checked the Artificial Analysis Speech Arena in November 2026, Eleven v4 and v4 Turbo held the top two spots and Fish's highest-ranked model, Drama 3, sat seventh. Fish's own comparison page, dated December 8, 2026, lists S3 Pro at Elo 1334 with a 95% interval of 1314–1354; the top score of 1352 falls inside that interval, which is the basis for its "tied for #1" line. The same table shows Qwen-Audio-3.1-TTS-Plus at 1352, Eleven v4 Turbo at 1345 and v4 at 1338, all above 1334. One reading is a vendor interpreting its own confidence interval; the other is a third party's November ranking. Test your own ten hardest lines rather than picking a side.

**Pronunciation accuracy.** Fish claims 95.8% against 91.7% for Eleven v4, citing Artificial Analysis' Pronunciation Robustness chart. The claim appears on Fish's own page quoting that chart, so treat it as a vendor's citation rather than an independent finding.

**Language coverage.** The counts differ by model and shouldn't be merged: **83 languages on S2.1 Pro**, **68 on S3 Pro** according to Fish's own pages, against **90+ on Eleven v4 and v4 Turbo**.

**Voice cloning.** From a 34-second sample of his own voice, Kader found Fish kept his accent and identity better, though the audio came out softer; the ElevenLabs clone was crisper but sounded like a different, more generic person. Neither would fool someone who knows him, and he didn't test either vendor's professional cloning tier. Fish advertises cloning from 10 seconds of audio, ElevenLabs recommends 1–2 minutes. One practical catch: on Fish's free plan a clone can only be published as a public voice, so private cloning requires a paid tier.

**Latency.** ElevenLabs quotes around 100ms median for v4 Turbo and Flash v2.5. Fish quotes about 40ms median time to first audio, measured server-side and excluding network, and elsewhere describes its streaming API as sub-300ms. Those aren't the same measurement, so don't read 40ms as four times faster than 100ms.

## The restrictions that aren't on the pricing page

**The open weights aren't open source.** Fish publishes models under the Fish Audio Community License. Commercial use of the weights is allowed only while your organisation's annual revenue stays **under $500,000**, and at no revenue level may you offer the model as a hosted service to third parties. Anything beyond that needs written permission from Fish. Drama 3 weights can be downloaded from Hugging Face, fine-tuned and self-hosted under those terms; S2 Pro weights are limited to research and non-commercial use. If self-hosting is the reason you're switching, read that licence before you build around it.

**The free plan isn't for work.** It's personal, non-commercial only, which rules out a monetised YouTube channel or client deliverables. Commercial rights start at Plus, and only for voices you own and have verified.

**Credits expire monthly.** Fish doesn't roll unused plan credits into the next month on any tier. ElevenLabs lets paid-plan credits roll over for up to two months. If your output is bursty — a big launch month, then two quiet ones — that difference is worth more than the headline discount.

**One model is being retired.** Fish's S1 model is scheduled for retirement on **December 31, 2026**. After that date, requests specifying `s1` are served by `s3-pro` and billed at `s3-pro` rates, so any script pinned to S1 needs an update this month.

**Training on your content.** A secondary review reports that Fish's terms allow using content to train models, which is the kind of clause to read yourself if your recordings contain anything confidential. It isn't something the pricing page will tell you.

## Who should switch, and who should stay

- **English narration at volume, 3+ hours a month** → Fish Plus at $15/month, or $11/month yearly. 200 minutes covers two to four 10-minute episodes a week with room to spare.
- **You need 5 professional clones or 3 seats** → Pro at $100/month is cheaper than ElevenLabs' team tiers, which reach that clone count much higher up the ladder.
- **You're API-only and shipping English** → pay-as-you-go S2.1 Pro, $15 per million bytes, and skip the subscription entirely.
- **Your scripts are full of prices, dates and reference numbers** → stay on ElevenLabs. A 5.3x saving doesn't survive one misread invoice amount.
- **Your catalogue is Chinese, Japanese or Korean** → run the byte math first. At $0.045 per 1,000 CJK characters, Fish is no longer the cheaper option against the $0.04 Turbo tier.
- **You need SOC 2, ISO 27001, HIPAA with a BAA, or data residency in the US, EU, India or Singapore** → ElevenLabs publishes that list; Fish's compliance documentation isn't public and has to be confirmed directly with them.

Two things to confirm before you enter a card: the character mix of your actual scripts, since a bilingual catalogue gets a smaller discount than an English-only one, and whether the tier you're buying carries commercial rights, because the free plan doesn't. 👉 [Start with the plan that matches your monthly minutes](https://fish.audio/?fpr=updths)
