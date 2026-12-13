# VoiceHue Free Credits: How Many You Get, What 6,000 Characters a Day Covers, and the Cheapest Way to Pay (Full Plan and Top-Up Table)

VoiceHue doesn't hand out a stock of credits you can bank up. Free use comes as a daily character allowance: **2,000 characters a day on standard voices without an account, 6,000 a day once you sign in**, and a separate 10,000 characters a month on the free API. Nothing on the pricing page or FAQ offers bonus characters for signing up, referring a friend or entering a code, so if a video told you there was a credit drop to claim, that's the misunderstanding worth clearing up first.

The cheapest paid step is **$5.99**, and that same $5.99 buys two very different things depending on which button you press: a 30-day Starter plan with 12,000 characters, or a Starter top-up with roughly 10,000 characters that stay valid for 12 months. Which one is right depends on whether you'll use them this month.

Here's the short version before the detail:

> **Most people should stay on the free tier until 6,000 characters a day stops being enough.** If you only need extra characters now and then, take the **$5.99 top-up** (12 months of validity, one purchase per account). If you use voices every month, take **Starter at $5.99/30 days** or **Standard at $9.99/30 days** for the larger allowance and longer upload limits. Neither renews on its own.
> 👉 [See the current plan and top-up prices](https://voicehue.com/pricing?via=cash20)

## Every VoiceHue plan side by side

Five tiers, all billed in USD, all valid for 30 days, none of them auto-renewing. Minutes are VoiceHue's own estimate: about 1,000 characters per minute of English, 250 per minute of Chinese.

| Plan | Characters per month (speech) | What else changes | Price and term | Get it |
| --- | --- | --- | --- | --- |
| **Free** | 6,000/day standard voices (2,000 signed out); API 10,000/month | 10 min STT/day, 3-min live, MP3 downloads, 1 trial / 2 standard streams | $0 forever, no card | [ Start on the free tier](https://voicehue.com/?via=cash20) |
| **Starter** | 12,000 (~10 min) | 40 min Pro STT/Live, 45-min uploads, 15-min live sessions, 500 MB cloud, 3 streams | $5.99 / 30 days | [ Starter plan at $5.99](https://voicehue.com/pricing?via=cash20) |
| **Standard** (marked Recommended) | 20,000 (~20 min) | 66 min Pro STT/Live, 60-min uploads, 20-min live, 1 GB cloud, 4 streams | $9.99 / 30 days | [ Standard plan at $9.99](https://voicehue.com/pricing?via=cash20) |
| **Pro** (for creators) | 48,000 (~45 min) | 160 min Pro STT/Live, 90-min uploads, 30-min live, 2 GB cloud, 5 streams | $19.99 / 30 days | [ Pro plan at $19.99](https://voicehue.com/pricing?via=cash20) |
| **Studio** (high volume) | 110,000 (~110 min) | 366 min Pro STT/Live, 120-min uploads, 30-min live, 5 GB cloud, 8 streams | $49.99 / 30 days | [ Studio plan at $49.99](https://voicehue.com/pricing?via=cash20) |

Every paid tier includes the same feature set, so the differences are volume and limits, not access: 790+ voices across 40+ languages, all premium voices, speech to text and live captions (55+ languages, 99 on Pro, with SRT/VTT export), AI speaking practice at 120–500 turns a day, multi-voice dialogue, document and PDF reading, unlimited MP3 downloads, share links kept 90 days, usage emails at 50/80/100%, and no ads.

The OpenAI-compatible TTS and STT API draws on the same balance as the website, and so does the MCP server you can plug into Claude, ChatGPT or Codex.

A few parameters the main table doesn't have room for:

- Standard-voice concurrency runs 4 / 5 / 6 / 10 streams from Starter up to Studio.
- Audio upload ceilings: 30 MB on Starter, 40 MB on Standard, 50 MB on Pro, 60 MB on Studio. Video files get 500 MB to 2 GB.
- Cloud storage is 500 MB on Starter and doubles through the tiers to 5 GB on Studio, always kept 30 days on a monthly plan.
- Paid accounts can upload files up to 60 minutes and run live sessions up to 30 minutes, on top of the free daily minutes.

## What 6,000 characters a day actually sounds like

This is where the free tier either works for you or doesn't.

In English, 6,000 characters is about **six minutes of finished speech** a day, or roughly 180 minutes a month if you use it every day. Signed out, those 2,000 characters are about two minutes. In Chinese the same 6,000 characters stretch to roughly **24 minutes**, because the character rate is about 250 per minute.

Six minutes a day covers a short video voiceover, a batch of social clips, a handful of product demos, or reading a few pages of a document aloud. It doesn't cover narrating a full audiobook chapter in one sitting. The API's 10,000 characters a month is a separate, smaller pot: about ten minutes of English audio per month, useful for testing an integration rather than shipping with it.

Both reset on a rolling daily basis, with the daily limits clearing at 00:00 UTC. The API's monthly allowance renews on the first of the month.

## How to get the most out of what's free

**Sign in before you paste.** This is the single biggest free upgrade available: 2,000 characters a day to 6,000, no payment involved, no card asked for. The pricing page states it plainly, and the FAQ repeats it.

**Use the free speech-to-text as a separate allowance.** It doesn't come out of your character balance. You get 10 minutes a day in the browser with 20 MB or 10-minute file limits, 3 minutes of live captioning, and 3 minutes a day through the API.

**Take the premium voice trial.** Premium voices come with a small free trial each day that resets at 00:00 UTC. VoiceHue doesn't publish a fixed number on the pricing page, and the figure circulating in third-party write-ups isn't something I can confirm. What you can do is read your own remaining trial straight from the API: a successful premium request returns an `X-VoiceHue-Premium-Trial-Characters` header showing how many characters today's trial covered. One test call tells you your real number instead of a blog's guess.

**Run two API keys.** The free API plan allows up to 2 keys per account, 10 requests a minute per key, standard voices only, and 5,000 characters per request (20,000 if you queue a background job). That's enough to build and debug an integration before spending anything.

**Call it from your assistant.** The MCP server at voicehue.com/mcp exposes text-to-speech and voice listing as tools, and it shares the same free characters as the website. If you already work inside Claude or ChatGPT, you can spend the daily allowance without opening a browser tab.

👉 [Start with the free plan, no card needed](https://voicehue.com/?via=cash20)

## Top-ups: same $5.99, twelve times the shelf life

VoiceHue's top-ups are prepaid character packs valid for **12 months**, and they behave differently from plans in ways that matter.

| Pack | Price | Rate per 1,000 characters | Extras | Get it |
| --- | --- | --- | --- | --- |
| **Starter** | $5.99 | about $0.599 | up to 33 min Pro STT/Live, 2 streams, one purchase per account | [ Starter top-up](https://voicehue.com/pricing?via=cash20) |
| **Standard** | $9.99 | about $0.5994 | up to 55 min Pro STT/Live, 2 streams | [ Standard top-up](https://voicehue.com/pricing?via=cash20) |
| **Creator** | $19.99 | about $0.4997 (Save 17%) | up to 133 min Pro STT/Live, 2 streams | [ Creator top-up](https://voicehue.com/pricing?via=cash20) |
| **Studio** | $49.99 | about $0.4999 (Save 17%) | up to 333 min Pro STT/Live, 2 streams | [ Studio top-up](https://voicehue.com/pricing?via=cash20) |

Any top-up, even the $5.99 one, raises your standard-voice ceiling to **200,000 characters a day**, allows longer text per synthesis, and gives you 2 premium plus 3 standard concurrent streams. The balance is shared across premium voices, speech to text, live captions and Voice Studio. Standard voices remain free on top of it.

Put the two $5.99 options next to each other and the trade-off is sharp. The Starter **plan** gives 12,000 characters that expire in 30 days. The Starter **top-up** gives roughly 10,000 characters at the listed per-1,000 rate, and they last 12 months. Around 2,000 fewer characters in exchange for eleven extra months of validity is a good deal for anyone who publishes sporadically. The catch is the one-per-account limit on the Starter top-up, so it isn't a repeatable trick.

Per-character pricing also improves with size: the two larger packs land at roughly $0.50 per 1,000 characters against $0.599 for the small ones, which is where the "Save 17%" labels come from.

👉 [Compare the $5.99 top-up with the $5.99 monthly plan](https://voicehue.com/pricing?via=cash20)

## The rules that catch people out

**You can't spend a month's allowance in a day.** Every plan caps daily use at one third of the monthly characters. On Pro that means 16,000 characters in a single day even though you've paid for 48,000. The API enforces the same rule and returns a `premium_daily_cap` error with the reset time. If you were planning to batch a whole project into one afternoon, spread it over three days or buy a bigger tier.

**Plans expire in 30 days, top-ups in 12 months.** Unused allowance is gone at the end of the term. There's no rollover.

**Nothing renews automatically.** VoiceHue states this directly: a monthly plan lasts 30 days and nothing charges again unless you buy again. There's no subscription to cancel and no surprise renewal price, because there's no renewal.

**Refunds cover 14 days and only unused value.** An untouched plan or pack can be refunded within 14 days of purchase. Characters you've already generated are not refundable.

**No tax invoices.** You get a receipt from the payment processor (Stripe). VoiceHue does not issue tax invoices or VAT-ID invoices. If you need to expense this through a company that requires a proper invoice, that's a hard stop, not a detail.

**Commercial use depends on the voice.** The pricing FAQ points to a separate commercial licence page and doesn't give one blanket answer. Read it before you publish anything client-facing.

**Running past your allowance has its own price.** Overflow on standard voices bills at 150 characters a minute, and 99-language Pro transcription and live captions at 300 characters a minute, charged to the actual second.

**Yearly billing is a prepayment, not a discount code.** You pay once for twelve months at 25% off what twelve monthly payments would cost, and a fresh monthly allowance is released each month for the year. The characters still arrive month by month, so the one-third daily rule and the monthly reset both still apply.

Payment methods are cards, Apple Pay, Google Pay, Alipay and Link, with WeChat Pay available after switching the currency to CNY or HKD. Card details are handled by Stripe and not stored by VoiceHue.

## Which one to buy

Match the purchase to how often you'll actually generate audio, not to how much you think you might.

- **Testing the product or publishing a few short clips a week:** stay free. Sign in for the 6,000 daily characters and use the standard voices, which never cost anything.
- **A one-off project, a demo reel, a single narrated video:** the $5.99 Starter top-up. It sits unused for months without evaporating, and one purchase per account is all you need.
- **Regular monthly output up to about 20 minutes of speech:** Starter or Standard, depending on whether 12,000 or 20,000 characters matches your month. Standard's jump in upload length and live-session time is the real reason to pay the extra $4, so pick it if you're transcribing long recordings.
- **Creators shipping 45 minutes or more a month, or full-time teams:** Pro or Studio. Below that volume the per-character rate doesn't justify the step up.
- **Building an integration:** start on the free API's 10,000 characters a month and two keys. Any purchase, down to the $5.99 pack, unlocks premium voices and 99-language Pro transcription across all your keys.

Two things to settle before you check out. First, whether you need a tax invoice, because you won't get one. Second, whether you'll use the characters inside 30 days; if the honest answer is "probably not," the top-up's 12-month window beats the plan's larger allowance.

👉 [Check the current VoiceHue prices and pick a plan](https://voicehue.com/pricing?via=cash20)
