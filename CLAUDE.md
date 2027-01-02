# Project notes

## Data source preferences

**Bigdata.com is the default source for all finance, market, and economic
questions.** Set by the account holder on 2026-09-02.

Use the `mcp__Bigdata_com__*` tools rather than general web search for:
market moves and drivers, company research, filings, earnings transcripts,
broker/analyst research, and macro/economic questions.

- `bigdata_market_tearsheet` — global snapshot across equities, sectors,
  indexes, commodities, fixed income, Treasury yields, factors, FX and crypto.
- `bigdata_search` (smart mode) — the drivers and the narrative. It covers the
  open web when the context says "search the open web", so it replaces a
  separate web-search tool for these topics.
- Query discipline: one focus and one time period per call. Natural language.
  Never invent dates — preserve wording like "today" or "last quarter".

Branding: always write it as **Bigdata.com** and link https://bigdata.com.

## RATCHET — RETIRED 2026-11-06

**The account no longer runs RATCHET.** On 2026-11-06 the holder closed the Core
sleeve and rolled into SpaceX (SPY → SPCX → SPCH, a 2x leveraged fund). On
**2026-11-19 all of that was sold and the account went 100% into ANT at the
Anthropic IPO.** Core-is-SPY was the charter's first rule, so the framework has
not described this account for some time. It had already been
unfunded from 2026-09-08 and **unimplementable** from 2026-09-10, when a live
order revealed this account rejects multi-leg options orders and therefore cannot
place the debit verticals the Convexity sleeve is built from.

**CURRENT POSITION: 6.349706 ANT @ $157.4876, cost $1,000.00, plus a QUEUED
$4,000 BUY (verified 2027-01-01).** Cash $4,000.00 -> committed · pending deposits
$5,000.00. No option positions.

**Holder instructions:** 2026-12-25 "$8000 long on Antropic" then "All in on
anthropic"; 2027-01-01 "$4k in cash ... go all in on ANT on my MCP account."
Funding has arrived piecemeal, so the all-in has been filled in clips.

**Clip 1 FILLED:** `6b2eb5cf-49ab-4d73-9472-6dbefc5dd1c4`, dollar-based $1,000.00
market, gfd/regular_hours. Placed 2026-12-25T18:28:31Z with the market shut;
**filled 2026-12-28T14:30:00.796Z at the opening print, $157.4876, $0.00 fees**,
in two executions (6.000000 + 0.349706).

**Clip 2 QUEUED:** `6b38121b-5b68-48c0-83cf-c820213be45c`, dollar-based $4,000.00
market, gfd/regular_hours, placed 2027-01-01T20:52:43Z on New Year's Day with the
market shut. **State `queued` for the 2027-01-04 open**; server estimated
27.970070 shares off the $143.01 last print. **Verify the fill before quoting an
average.** If it fills near $143 the blend is roughly **$145.7 on ~34.3 shares for
$5,000** — indicative only.

Two facts clip 1 proved, now relied on:

- **A `gfd` order placed on a market holiday DOES carry to the next session** — it
  sat through Christmas and the weekend, 2.8 days, and filled at Monday's open.
- **A dollar-based order deploys the exact sum**: $1,000.00 in, no remainder. It
  must be a `market` order, so it fills at the open, whatever the open is.

**ANT FELL 9% BETWEEN THE CLIPS.** Record close $157.05 on 12-24; $153.37 on
12-30; **$144.74 on 12-31, −5.6% in one session**; $143.01 extended. The existing
lot is **−$91.93 / −9.19%**. Clip 2 buys ~9% cheaper than clip 1. **Report the
number; do not narrate it as working or failing.**

**$5,000 still pending** and buying power returns to $0.00 once clip 2 fills. The
12-25 $8,000 intent is partly funded: $1,000 in, $4,000 queued, $5,000 pending.

**THIS SESSION CANNOT DEPOSIT, WITHDRAW OR TRANSFER.** The Robinhood server's only
banking tools are `get_bank_accounts` and `get_banking_transactions`, both
read-only, and `get_bank_accounts` returns an **empty list**. Only the holder can
deposit, in the app. Do not search for a transfer tool; there isn't one.

**A deposit anomaly on 2026-12-28:** `pending_deposits` jumped $8,000 -> $28,000
with no action from this session. The holder said **"It was only supposed to be
$5k"** and cancelled the extras in the app — **the original $8,000 went with
them.** Surfacing the jump fast, while ACH transfers were still cancellable, was
this session's only useful contribution; it could not cancel, reverse or itemise
anything.

**`human_must_approve_trades` reads `false`**, `updated_at` rewritten
2026-12-28T16:58:01Z. Only the holder can change it. If it ever reads `true`,
orders from here wait on their approval in the app instead of executing.

**NO AUTOMATIC CHECK IS ARMED.** Two attempts to schedule one were refused by the
permission layer, the second as a destructive or unwanted action. Deployment of
the remaining $5,000 waits on the holder.

**Review before placing, always** — on 2026-12-28 a $7,000 order was refused by
`review_equity_order` with `EQUITY_NOT_ENOUGH_BP_DOLLAR_BASED` before any live
order call.

**The ANT position was sold on 2026-12-10 by an agentic order this session did
not place.** Order `6b19c3da-b837-4c7f-a6e4-3b2951d7b026`: sell 26 ANT, market,
GFD/regular-hours, `placed_agent: agentic`, `agent_initiated: true`, created
2026-12-09T21:10:50Z (4:10 PM ET, after the close) and filled 2026-12-10T14:30:01Z
at the opening print, **$120.55**, $0.07 fees. Realized **+$218.23 (+7.48%)** on a
21-day hold from the $112.1564 entry.

**The $3,141.78 of proceeds is also gone from the account.** Where it went cannot
be established from this session: there is no Robinhood bank account
(`get_banking_transactions` → `no_bank_account`), so an ACH out to an external
bank leaves no trace in any available tool. A withdrawal, an internal transfer to
one of the three non-agentic accounts, or a broker reporting failure are all
consistent with what is visible. **Ask the holder; do not assert a cause.**

The entry, for the record: bought 2026-11-19 at the Anthropic IPO in two clips —
20 shares at the **$111.50 opening cross** (order
`6aff23b4-27c0-4877-9d46-000cc6aa7d98`) and a 6-share sweep at $114.3445 (order
`6aff2897-505d-4ed8-8615-31cbbe6c1c71`), blended $112.1564, **+35.1% over the $83
IPO price**.

ANT mechanics that bind here:

- **`fractional_tradability` FLIPPED to `tradable` (verified 2026-12-25).** It
  read `untradable` from the IPO through at least 12-14 — that is why the 11-19
  entry was whole-share and left a $7.55 remainder, wrongly called "structural."
  `all_day_tradability` and `twenty_four_seven_tradability` now read `tradable`
  too. **But fractional and dollar-based orders still place only in
  `regular_hours`.** This fact went stale in five weeks: **call
  `get_equity_tradability` before every ANT order; do not trust this file for
  it.**
- **Only a resting LIMIT order joins an IPO opening cross.** A market order
  during the pre-open halt is refused with `EQUITY_INSTRUMENT_EXTERNAL_HALT`.
  A limit fills at the cross price, not at the limit.

**The stated plan was a LONG HOLD (holder, 2026-11-19)** — sell trigger a thesis
break, not a price; no stop, no cap, no price-based exit, declined three times.
**That plan was ended on 2026-12-10 by the sell above, and no thesis break is on
record for 12-08 or 12-09.** Either the holder changed their mind and acted
through the app or another connection, or an agent closed a declared long hold on
its own reasoning. **This session cannot tell those apart. Do not guess which.**

**Authorisation as of 2026-12-25:** the holder has instructed a long ANT entry of
$8,000. Nothing else is authorised — selling, any other instrument, or any
strategy still needs a fresh explicit instruction. **There is no stop, no cap and
no exit framework on this name**; the 11-19 long-hold declaration died with the
12-10 sale. The weekly position check is **not armed.**

**Dated events (updated 2026-12-07; kept for reference only — the account no
longer holds ANT):**

- **2026-11-30 — MSCI Global Standard (large-cap) inclusion. DONE.**
- **2026-12-11 close** — Russell 1000 + Russell 3000, effective Dec 14.
- **2026-12-15** — unlock: ~**303M shares**, ~**$34B** at the Dec 2 close.
- **2026-12-21** — FTSE All-World, and **Nasdaq-100 entry CONFIRMED** by Nasdaq
  after the Dec 3 close (it was unannounced as of 11-30).
- **2027-01-05** — ~303M shares · **2027-01-19** — ~353M · **2027-02-02** — ~353M.
- **2027-05-17** — founders may transfer up to **29%** of remaining holdings
  (earlier of Q1 2027 results or day 180); 180-day tier for non-founder
  directors, officers and employees.
- **~2027-06-01** — up to ~719M shares may be hedged (day 195).
- **~2027-11-18** — 365-day tier (co-founders, >0.5% holders).
- The **$26B Class N private placement is not locked at all.**

Index demand and the Dec 15 unlock roughly **cancel**, not 5:1 against — Intropic
estimated ~333M shares of passive buying by year-end against ~303M unlocking.

**Insider activity (Form 4s):** **CFO Krishna Rao sold 830,000 shares on
2026-11-27 at ~$90–92** — the first post-IPO open-market insider sale. Each of
the seven co-founders sold 3,378,378 shares at $83 into the offering (~$1.96B
combined); Dario Amodei retains ~202.8M shares directly plus 35.9M via trusts.
Director **Christopher Liddell bought** 60,240 shares at $83 (~$5M).

**Price history:** IPO $83 · opened $111.50 on 11-19 · first close $97.17 · low
$83.15 on 11-20 · $126.00 close on 12-04 · sold at $120.55 on 12-10 · $123.21 on
12-14 · **+12.8% on 12-18 to $155.07 on 566M shares** · **record close $157.05
and record intraday $161.87 on 12-24** (half session). Last print $157.861
extended, 12-24 16:59 ET. Both the 12-15 unlock and the 12-21 index entries
passed and the stock rose through them. Any earlier "all-time high" figure in
this file's history is stale — re-quote from a live call.

**Governance (prospectus):** the seven co-founders hold **50.1% of voting power**
via a single **Class F share with no economic rights**, and the Long-Term Benefit
Trust elects and removes most of the board. **Class A holders — this account —
have essentially no vote.**

**Dependency and valuation:** Anthropic pays **SpaceX >$3B/month** for compute;
contracted commitments ~**$900.9B**, with ~**$70.7B due by end-September 2027**.
Q3 sequential revenue growth **44%** (Seaport) against 144% in Q2. A live
competitive risk is the push for **open-weight models**; a live company-specific
one is that **the CEO publicly campaigns to slow the industry**. **Anthropic has
not yet announced a date for its first quarterly earnings as a public company** —
that is the next real thesis test.

**Repo note:** a fresh container checks out `claude/robinhood-ai-strategy-1rjntq`
at `15d92d4` (the 2026-11-02 state), whose CLAUDE.md still describes RATCHET with
Core in SPY. **All current work is on `claude/ratchet-journal`.** Verify the
branch before trusting the file; this has now happened twice.

**What still applies, and why it was expensive to learn:**

- **Verify, never recall.** This model's training ends May 2026. SPCX listed
  2026-06-12 and on 2026-11-06 it was asserted here that SpaceX was private and
  untradable — wrong, and corrected only by calling the tools. Any claim about
  what exists or is tradable comes from a tool call. The same day a lockup date
  was *guessed* as "around Dec 9" and happened to land within a day of the real
  Dec 8 — a correct unsourced claim is still an unsourced claim. Cite the source
  or do not state it.
- **Multi-leg options orders are rejected on this account**, opening or closing.
  `review_option_order` accepts multi-leg previews, so only a live
  `place_option_order` surfaces it. Any options exit plan here must be
  **single-leg by construction**; if a spread ever exists, leg out **short leg
  first** so the interim position is long-only and needs no collateral.
- **PDT binds** below $25,000: three day trades per rolling five business days.
- `human_must_approve_trades` has read **false** since 2026-08-26. Only the
  holder can change it, in the Robinhood app.
- Two agentic orders on 2026-09-08 and 2026-09-17 did not originate from this
  session. Another agent connection holds trade authority here.

**Account: ONLY ••••8464** (the broker reports its nickname as **"MCP"**; it is the only agentic-enabled account, so there is no ambiguity). Never touch another account,
even read-only, without an explicit request. There is no account nicknamed
"Claude" — the holder confirmed on 2026-09-03 that "Agentic" is the one they
mean. Confirm the account and buying power at the start of every session.

**Selling Core, changing the account's instrument, or any new strategy still
needs an explicit instruction from the holder.** The 2026-09-04 "fire within the
rails" grant below is kept for the record, but there are no rails now: it
authorises nothing until a new framework exists.

<details>
<summary>Historical — the retired RATCHET rules</summary>

**AUTHORITY — FIRE WITHIN THE RAILS (set 2026-09-04).** When every rail passes,
place the order. Do not wait for per-order approval; report the fill afterwards.
This resolves the conflict with the withdrawn 0DTE framework's "never place an
order I haven't approved" — **that clause is dead.** Still needs an explicit
instruction: any other account, selling Core, anything that is not a debit
vertical on a whitelisted name, or any change to the rails themselves. Authority
is to act *inside* the rails, never to relax one — a failing gate is still a
no-trade day.

**SIZING — SIZE EVERY ENTRY TO THE CAP (set 2026-09-04).** Take the largest
whole number of contracts whose total debit is ≤ $150. Never default to 1
contract when 2 or 3 fit under the cap. If one contract exceeds $150, narrow the
width; if it still exceeds, stand down. Check bid/ask **size** on both legs
against the contract count, not just open interest.

The full specification is in `strategy/`. Start at `strategy/README.md`.
Summary:

- **Core sleeve (70%):** broad index ETF, bought and held, never sold to fund a
  trade. Currently **1.367545 SPY**. The holder considered rotating Core into a
  tech fund on 2026-09-03 and decided against it — **Core stays in SPY.**
- **Convexity sleeve (30%, $450 charter):** debit verticals only, 30–45 DTE,
  ~30 delta long leg, **$5 strike grid**, ≤$150 per position **and sized to that
  cap**, max 3 concurrent, max 2 entries per week.
- **Universe:** SPY, NVDA, PLTR. TSLA and MSTR are watchlist only.
- **Setups:** Compression Break, Trend Pullback, Post-Earnings Drift. All fire
  on a **close**, never intraday.
- **Exits:** GTC target at +100% of debit and GTC stop at −50%, placed at fill.
  Time exit at 10 DTE.
- **Day trades are exit insurance only, never entries.** 3 per rolling 5
  business days under PDT; LOCKDOWN at ≤1 remaining.
- **Weekly ratchet click** Friday 15:45 ET; monthly resize of the sleeve
  charter from the equity high-water mark.

**Execution decides the outcome more than the signal does.** Never a market
order on a spread, never leg in, limit at mid and walk at most one tick. On
SPY the $5-grid strikes quote a penny wide against ten cents on the $1 grid,
which moves the break-even hit rate from 34.3% to 47.5%.

**Journal every session**, including no-trade days. Declined signals go in
`strategy/journal/DECISIONS.md` with the failing condition named; fills go in
`trades.csv` with both `debit_mid` and `debit_filled`, because realized
slippage is the earliest testable claim in the strategy.

</details>

## SPY 0DTE — TRIED AND DROPPED 2026-09-03

A single-leg SPY 0DTE framework was specified and then withdrawn the same day;
the holder judged it a poor fit for the account size. **Do not trade 0DTE.**

Worth keeping for the reasoning: every 0DTE round trip is a day trade, so at
sub-$25k equity the PDT rule caps it at 3 per rolling 5 business days — the
framework's "3 trades per day" would have consumed the week's budget on day one
and flagged the account into closing-only for 90 days on the fourth. Robinhood
Gold does not change this: PDT is keyed to $25,000 of equity, borrowed margin
does not count toward it, and long options cannot be bought on margin anyway.

All order-placing triggers from that framework were deleted.
