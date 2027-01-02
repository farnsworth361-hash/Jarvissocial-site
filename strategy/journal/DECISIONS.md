# RATCHET decision log

Every decision, **including every decision not to trade.** A journal that
records only the trades taken hides the signals that were skipped, and a
skipped signal is the cheapest possible lesson — it costs nothing and still
tells you whether the filters are behaving.

Newest entries at the top. Prices are as-of their timestamp.

---

## 2026-09-02 — Daily scan automation: rolling window, NOT a cron routine

**Do not "fix" this by converting it to a recurring cron routine. That was tried
and it silently does not work.**

A recurring routine was created (`45 19 * * 1-5`, weekdays 15:45 ET) and the
API returned:

> *this trigger stores no MCP connectors, so the sessions it fires will run
> without connector (`mcp__<server>__*`) tools*

A scan session without connector tools cannot reach Robinhood. It would have
woken every weekday, found no market data, and done nothing — while appearing
in the trigger list as healthy coverage. **An automation that fails silently is
worse than none, because it removes the prompt to check.** The routine was
deleted.

**Working mechanism: a self-maintaining rolling window.** Each scan, as its
first step, calls `list_triggers` and ensures a scan exists for each of the next
**5 trading days**, creating any that are missing via `send_later`. These fire
into the existing session and carry its tools.

Properties worth keeping:
- **Idempotent** — it checks before creating. Duplicate scans on one day could
  double-enter a position, so the check is not optional.
- **Self-healing** — a 5-day buffer means several consecutive runs can fail
  before coverage lapses, and any single successful run restores the full
  window.
- **Holiday-aware** — the prompt requires verifying the market was open and
  skipping holidays. Labor Day (Mon Sep 7 2026) is named explicitly.
- **DST-aware** — 15:45 ET is 19:45 UTC under EDT and 20:45 UTC under EST. The
  prompt carries both; the switch is in November.

Schedule maintenance is embedded in the Thursday (`trig_0177cLpLKQnnBGNStzK5uDdi`)
and Tuesday (`trig_016rp6J5k7on7Q7dNuNL3z1d`) prompts, and propagates because
each created scan reuses the same prompt text.

---

## 2026-09-02 — Convexity universe expanded; scan schedule set

**Added to the Convexity sleeve:** NVDA (primary high-beta) and PLTR
(secondary), alongside SPY. TSLA and MSTR analysed and left on the watchlist —
TSLA for book depth (ask size 2 behind a 4,962 OI headline), MSTR for friction
(22.7% crossing cost, 63.6% break-even hit rate).

**The governing finding** (`HIGH-BETA-MODULE.md`): delta-matched 30-delta
verticals showed 21–22% probability of profit across IV from 10.7% (SPY) to
71.4% (MSTR). Higher volatility does not improve win odds — it is already in
the premium. What improves is reward:risk (NVDA 3.08:1 vs SPY 2.45:1) and the
target as a share of max profit (32.5% vs 40.8%). Same odds, bigger swings
both ways. Recorded here so nobody later mistakes this for an edge.

**Cadence corrected.** Both setups trigger on a *close*, so the single 09:45
scan in v1.0 could never have evaluated a trigger. Split into an ARM pass at
09:45 (conditions and levels only, never enters) and a TRIGGER pass at 15:45
(reads the close, enters if rails pass).

**Scans scheduled:**

| Session | Trigger | Notes |
|---|---|---|
| Thu Sep 3, 15:45 ET | `trig_0177cLpLKQnnBGNStzK5uDdi` | CB only; TPB blocked by NFP proximity |
| Fri Sep 4, 15:45 ET | `trig_01BYy45Q7s3M9qJaqzizWa74` | NFP day — CB plausible, but elevated IV should self-disqualify it |
| Tue Sep 8, 15:45 ET | `trig_016rp6J5k7on7Q7dNuNL3z1d` | First fully clean session; all setups live |

Mon Sep 7 is Labor Day — market closed.

**Gap this closes:** the Compression Break was armed on Sep 2 with nothing
scheduled to read Thursday's or Friday's close. An armed signal with no
observer is not a strategy.

---

## 2026-09-03 — STRATEGY CHANGE: rotate to all-options, Core sold

**Directed by the account holder**, after being shown the consequences:
1. "All options, sell the shares."
2. "Just buy a SPY spread now, next session" — skip the signal for this entry.

Scheduled for Fri 2026-09-04 09:45 ET (`trig_017voi57zqNQU5uhbF94ddcD`), with
a verification check-in at 10:20 ET behind it
(`trig_01MYDgzP4oiZM8XLX4WAuXXi`).

### What this does to the strategy

**The ratchet is now inoperative.** The weekly click sweeps Convexity profits
*into* Core. With no Core, there is nothing to sweep into and nothing to
refill from. The mechanism the strategy is named for — the thing that made
bet size track banked equity rather than recent P&L — stops running. What
survives is the entry rules and the position caps, not the compounding
structure.

**P(ruin) is no longer 0%.** Every simulation showing a zero ruin probability
depended on a 70% buy-and-hold sleeve that cannot go to zero. Removing it
moves the account toward the distribution modelled as "ALL-IN" in
`sim/three_month_target.py`, which is a materially different shape. The
position caps still bound each individual trade; they do not reproduce what
Core was doing.

This is recorded, not argued. The holder was shown the ruin figures, the
three-month distributions, and the sizing-beats-skill result before choosing,
and reaffirmed. It is their account and their call.

### What was deliberately NOT changed

**Per-position risk stays at $150, max 3 concurrent, max 2 entries/week.**
The holder asked to move *capital* into options. They did not ask to raise
the per-position cap, and raising it is a separate decision worth roughly 3x
the risk per trade. Leaving it at $150 means most of the ~$1,507 will sit in
cash until setups arise — which is the honest consequence of "more capital
available for options" without "bigger bets," and the holder has been told
the cap can be raised on request.

### Two things that happen to work in the holder's favour

- **NFP prints at 08:30 ET, one hour before the open.** A Friday-open entry
  is therefore POST-event: the number is already in the price and IV has
  already repriced. This is not buying into a catalyst.
- **Selling Friday is not a day trade.** The shares were bought Thursday
  2026-09-03, so the round trip spans two sessions. The 3-per-5 budget is
  untouched.

### Entry without a signal

This one entry bypasses the setup filters at the holder's explicit
direction. It should be logged in `trades.csv` like any other trade, but
flagged as signal-less in the notes column — otherwise it will contaminate
the §10 hit-rate statistics, which are meant to measure whether the *entry
filters* work. A trade taken without a filter says nothing about the filter.

---

## 2026-09-03 — Close scan: NO TRADE. One genuine band break DECLINED.

Near-close marks (15:47 ET). Bands are the Sep 2 values; today's bar had not
yet settled into the series.

| | Close | 20d upper | Width | Yest. vs midline | Verdict |
|---|---|---|---|---|---|
| SPY | $773.23 (+1.06%) | **$773.96** | **2.26%** | 0.02% | ARMED, missed by $0.73 |
| NVDA | $229.08 (+2.08%) | $227.61 | 9.60% | **3.33%** | **DECLINED** |
| PLTR | $183.07 (**+8.03%**) | $184.87 | 15.54% | — | no setup |

### NVDA broke its band and was declined anyway

This is the entry worth reading. NVDA closed at $229.08 against a 20-day
upper band of $227.61 — **a real break, unambiguously outside the band.**
It was not taken, because Compression Break is not a breakout setup. It is a
*compression* setup that happens to enter on a break, and NVDA failed both
compression preconditions:

- **Price within 2% of the midline before the break — FAILED.** NVDA closed
  Sep 2 at $224.41 against a $217.18 midline, already **3.33%** above it. The
  move was a continuation of an existing trend, not an expansion out of a
  coiled range.
- **BB width in the bottom 20% — FAILED.** Width was **9.60%**, roughly
  normal for a name carrying 32.5% IV. Nothing was compressed.

Buying optionality here would be paying for a move that had already started,
in a name that was never quiet. That is the opposite of the setup's thesis.

### PLTR +8.03% is not a signal

An 8% single-day move invites a trade. It qualifies for nothing:
- Inside its bands ($183.07 vs $184.87 upper) — no break at all.
- BB width 15.54% — not compressed.
- **Not post-earnings.** `get_earnings_calendar` over the trailing 7 days
  shows no PLTR report, so Setup B cannot apply. A large move is not evidence
  of a print, and the calendar was checked rather than assumed.

### SPY remains the live one

Closed **$0.73** below its trigger. Preconditions are excellent: BB width
2.26% (near the 1-year low), and Sep 2's close sat **0.02%** off the midline
— as clean a coil as the setup describes. It needs a close above roughly
$773.96, and today's large bar will widen the band and raise that threshold
for tomorrow.

**Trend Pullback: BLOCKED on all three names.** NFP prints tomorrow
(Fri Sep 4, 8:30 ET), one session out, inside the 2-session event filter.

**Day-trade budget: 3 of 3 available. No LOCKDOWN.**

---

## 2026-09-03 — Core sleeve entry: FILLED (38 minutes late)

**FILLED.** Order `6a997f6a-f245-47fb-bdf5-470ad15a7673`, `placed_agent: agentic`.

| | |
|---|---|
| Filled | **1.367545 SPY @ $767.799** |
| Amount | **$1,050.00** |
| Fees | $0.00 |
| Fill time | 2026-09-03 14:08:42.854 UTC (10:08:42 ET) |
| 09:30 opening print | **$767.88** |
| Fill vs open | **−$0.081/share, i.e. $0.11 BETTER** |
| Remaining cash | **$450.00** (the Convexity sleeve) |

### The order was late, and that is the entry that matters here

The trigger fired on time at 13:30:43 UTC, but this session's worker process
restarted mid-turn and the order was never submitted. The account sat at
$1,500 in cash with zero orders for 38 minutes while believing itself
invested.

**It was caught by the 14:00 UTC follow-up check-in** — the one scheduled
specifically to verify the fill rather than assume it, with an explicit
instruction that a missed order is a real failure and must not be re-armed
silently. That safety net is the only reason this was noticed within the
hour instead of at the 15:45 scan or later.

**The delay cost nothing, and that was luck, not skill.** SPY opened at
$767.88, ran to an intraday high of $770.04 at 13:52 UTC, then came back to
$767.7 by the time the order went in. Filling at $767.799 was 11 cents
better than the open. Had the session recovered twenty minutes earlier it
would have paid ~$770 — about **$3.06 worse** on this position size. The
outcome was a coin flip; the process failure was real regardless of which
way the coin landed.

### Lesson recorded

A fire-and-forget order trigger is not sufficient on its own. **Every
order-placing trigger needs a separate verification check-in behind it**,
scheduled after the order is due, whose job is to confirm the fill actually
exists rather than trust that the placing turn completed. That pattern is
already in place for this order and should be kept for every future one.

---

## 2026-09-03 — Core sleeve entry (as scheduled, superseded by the entry above)

**Scheduled:** 09:30 ET (market open) via `trig_01XARL14T3fZ1wm12z1aY6nZ`.
**Action:** BUY SPY, market, `dollar_amount` = 70% of equity (~$1,050), regular
hours, GFD.

**Cadence rule consciously overridden — logged so this is not mistaken later for
the rule being quietly ignored.**

§9 says scan at 09:45 and never trade the open. Originally scheduled for 09:45
on that basis. The account holder asked why, and the honest answer was that the
rule buys almost nothing *here*: it was written for option spreads, where an
opening spread of ten cents on a $145 debit is ~7% of capital at risk. SPY
**shares** quote a penny wide at 09:31 and a penny wide at 09:45 — on $1,050 the
difference is a few cents. They then directed the order be placed at the open,
and that is the correct call on the merits.

**The rule is not weakened for Convexity.** It binds in full on every option
entry, where it is worth real money. What changed is the recognition that a rule
written for two-leg option execution was being applied to a buy-and-hold share
purchase where its rationale does not carry.

**Why it could not happen on 2026-09-02 at all:** dollar-based fractional orders
require `type=market` **and** `market_hours=regular_hours`; the tool rejects them
in extended and overnight sessions. After the 16:00 close the only alternative
was a whole-share limit order in the overnight book — 1 share ≈ $764.50, which
is 51% of the account instead of 70%, at a wider spread. Wrong size, worse fill.

**Outcome:** filled 38 minutes late — see the entry above.

---

## 2026-09-02 — Trend Pullback SIGNAL FIRED, entry DECLINED

**The signal was valid. I did not take it.**

| Condition | Required | Actual | |
|---|---|---|---|
| Regime | close > 200-day SMA | 765.14 > 710.66 (+7.7%) | PASS |
| Washout | RSI(2) < 15 | Sep 1 close = 9.69 | PASS |
| Trigger | close > prior session high | 765.14 > 764.67 | PASS |
| Event filter | no FOMC/CPI/NFP within 2 sessions | **NFP Fri Sep 4, 8:30 ET** | **FAIL** |

**Reason for declining:** NFP lands 2 sessions out. Buying long premium into a
scheduled macro release means paying elevated IV and eating the post-release
crush — the exact failure mode Setup B′ was written to avoid. Three of four
conditions passing is not three-quarters of a signal; the event filter is a
gate, not a score.

**Also noted:** the trigger cleared by **$0.47**, and SPY traded back to $764.54
post-market, below the trigger level. Even without the event filter this was a
marginal entry. Worth watching whether "first close above prior high" needs a
minimum margin — but that is a change to consider **after** 60 logged trades,
not a parameter to tweak now on a sample of one.

**RSI(2) run-up:** 62.98 → 91.64 → 59.51 → 30.97 → **9.69**

---

## 2026-09-02 — Compression Break ARMED, not triggered

Bollinger width collapsed 6.27% → 2.21% over five sessions. Context across the
trailing year: April 2026 peak **16.1%**, prior tightest reading (Dec 2025)
**2.52%**. Current 2.21% is **below** that trough — at or near the one-year
minimum.

ATM IV **10.5–11.1%**, which is unusually cheap and exactly the condition the
setup wants: pay very little for optionality ahead of a statistically overdue
expansion.

**Trigger levels: daily CLOSE above $773.52 or below $756.58.** Sep 2 closed at
$765.14 — inside the bands. Not triggered. Bands must be recomputed daily.

**Watch item for Friday:** NFP is exactly the kind of catalyst that resolves a
squeeze this tight. But if the break comes *from* NFP, IV will have repriced and
the `IV rank ≤ 30` condition should fail on its own. That is the setup
protecting itself, not a reason to override it. **Do not take a post-NFP break
on expensive optionality.**

**Correlation caution:** Compression Break and Trend Pullback both reading PASS
on the same day are **not** two independent confirmations. Both are descriptions
of the same quiet, drifting tape. If they ever fire together, size as ONE
position.

---

## 2026-09-02 — Authorization granted

Account holder elected **"Full authority within the rails"** and **"Go live at
full size"** ($150/position) after being shown that:

- no backtest was run on either entry filter;
- the 5th-percentile simulated outcome is roughly −32%;
- the paper-trade and half-size alternatives were both available and were
  recommended over this.

Recorded here because the decision was informed and is the account holder's to
make. "Within the rails" is the binding half of that grant: every limit in
`RATCHET.md` §6 and every item on the §9 checklist still gates each order.
The NFP decline above is the first exercise of exactly that.

---

## 2026-09-04 · Authority resolved and sizing raised to the cap — RATCHET v1.3

The holder, asked to break the tie between two of their own standing
instructions, chose **"fire within the rails"** and added **"place more on the
orders, like the max amount."**

**What was in conflict.** The RATCHET grant of 2026-09-02 said "full authority
within the rails." The SPY 0DTE framework of 2026-09-03 said "never place an
order I haven't approved." The 0DTE framework was withdrawn the same day it was
imposed, but that clause was never explicitly retired, so both readings survived
into 2026-09-04. It is now settled: **no per-order approval.** The fill is
reported after the fact.

**What changed in sizing.** The rulebook capped a position at $150 but said
nothing about contract count, which in practice meant one contract. It now takes
the largest whole number of contracts fitting under $150. On SPY this is usually
a no-op — a $5-wide 30-delta vertical is already ~$145 for one lot. It bites on
the cheaper single-name chains.

**What did not change, and was not asked to.** The $150 per-position cap, the
3-concurrent cap, the 2-entries-per-week cap, the $450 charter, the universe, and
every entry gate. "Within the rails" was the holder's own framing and is the
binding half of the instruction. Size is decided *after* a setup has passed every
gate — never to justify taking one.

**The bear case, recorded before the first fill rather than after.** Sizing to
the cap scales wins and losses by the same factor. It raises the sleeve's
expected dollar outcome and its variance together and improves the odds of
nothing. Two specific ways it can be worse than it looks:

1. **Fill quality degrades with size.** Displayed bid/ask size, not open
   interest, is the binding constraint. A 3-lot into a 1-up market can give back
   more in slippage than the extra two lots win. The checklist now requires size
   ≥ contract count on both legs.
2. **Full deployment is one correlated bet.** Three positions at $150 is the
   entire $450 sleeve, and SPY/NVDA/PLTR are long-beta throughout. The
   max-2-same-direction cap spanning SPY and NVDA is the only thing preventing
   that, and it matters more at full size than it did at partial size.

The realistic effect on the account: this raises the sleeve from a rarely-used
$450 to a fully-usable $450. It does not change the ~+22%/yr simulated
expectation of the strategy, and it does not change the break-even hit rate of
34.3%. The holder was told this when they gave the instruction and gave it
anyway; it is their call and it is inside the rails they set.

**No order was placed on this instruction.** It arrived at 00:17 ET with the
market closed and, more importantly, RATCHET setups fire on a **close**, never on
an instruction. The Friday 2026-09-04 15:45 ET scan is the first run operating
under v1.3. If no setup passes, the correct outcome is still no trade.

---

## 2026-09-04 · NO TRADE — first scan under v1.3, nothing passed

NFP day. First run with fire-within-the-rails authority and size-to-the-cap
active. Both were available and neither was used, because no setup fired.

**Prices at 15:45 ET:** SPY 769.94 (−0.42%), NVDA 230.12 (+0.73%),
PLTR 173.94 (−4.71%). Account $1,502.97 — Core 1.367545 SPY at $1,052.97,
cash $450, zero option positions, 3 of 3 day trades available.

**Bands, recomputed with today's price in the 20-day window:**

| | lower | mid | upper | 15:45 | outside? | vs mid |
|---|---|---|---|---|---|---|
| SPY | 760.40 | 769.04 | 777.68 | 769.94 | no | +0.12% |
| NVDA | 208.15 | 220.07 | 231.99 | 230.12 | no | +4.57% |
| PLTR | 166.85 | 176.90 | 186.95 | 173.94 | no | −1.67% |

**Failing conditions, per name:**

- **SPY — Compression Break: no band break.** 769.94 sits inside
  760.40–777.68, near the midline. It passes the 2%-from-midline proximity
  gate; it simply has not broken out.
- **NVDA — Compression Break: no band break on the governing band, and the
  midline-proximity gate fails.** Worth recording carefully, because the two
  readings disagree. Against the *prior* session's band (upper 229.30) NVDA at
  230.12 looks like an upside break. Against the band recomputed *including
  today's bar* — the correct test, since today's price enters the 20-day mean
  and standard deviation — the upper band is 231.99 and NVDA is inside it. The
  break is an artifact of testing a price against a band that does not contain
  it. Independently, the pre-break bar (Sep 3, 228.45) sat **+4.73%** above its
  midline of 218.14 against a **≤2%** gate, so the setup would have been
  declined either way. This is the same condition that disqualified NVDA on
  2026-09-03 — twice now, for the same reason: NVDA is extended, not compressed,
  and a break from an extended position is continuation, not a volatility
  expansion off a coiled base.
- **PLTR — Compression Break: no band break.** The −4.71% move is the largest
  of the day and looks like a candidate, but PLTR closed Sep 3 at 182.53,
  essentially *on* its upper band of 182.59. Today's fall took it from the top
  of the band toward the midline and stopped well short of the lower band at
  166.85. That is mean reversion inside the band, which is the opposite of the
  setup. Direction would also have been unreadable.
- **All names — Trend Pullback: BLOCKED.** NFP printed this morning, 0 sessions
  out, inside the 2-session event window.
- **NVDA, PLTR — Post-Earnings Drift: outside the window.** Verified against
  the earnings calendar rather than inferred from price: NVDA reported
  **2026-08-26 pm**, which is 6 sessions ago against a 1–3 session window. PLTR
  has no report in the trailing 14 days (its last was the Aug 3 print behind the
  Aug 4 +29% gap). PLTR's −4.71% today is a large move with no earnings behind
  it — exactly the trap the "verify the print, a big move is not evidence of
  one" rule exists to catch.

**Ratchet click (Friday):** sleeve at exactly $450 cash with no open positions.
Surplus zero, shortfall zero. **No-op.**

**Note on the new authority.** The first day of unattended order placement was a
no-trade day, which is the expected case, not a failure of the grant. Authority
removed the wait between a valid signal and an order; it did not create signals.
The temptation it introduces is visible in NVDA — a genuine-looking band break
that two separate gates reject. It was rejected.

**Correction to a level quoted earlier today:** an intermediate read in-session
described NVDA as breaking its upper band, based on the prior session's band.
The recomputed band is the governing one and puts it inside. The trade decision
is unchanged.

---

## 2026-09-08 · OUT-OF-FRAMEWORK · Core liquidated, INTC spread opened by the holder

**This is not a RATCHET trade and must never be counted as one.** Recorded here
because it emptied the framework.

**What happened, from the order records:**

| time (UTC) | event | placed_agent |
|---|---|---|
| 16:52:45 | SPY sold, market, 1.367545 sh @ $767.17 = $1,049.03 | **agentic** |
| 17:02:32 | INTC 105/110 call spread, 7 @ $1.71 debit — cancelled | user |
| 17:06:31 | INTC 105/110 call spread, 1 @ $1.81 filled ($181) | user |
| 17:10:14 | INTC 105/110 call spread, 6 @ $1.86 filled ($1,116) | user |
| 17:22:31 | GTC closing order, 7 @ $4.00 credit — still resting | user |

The holder confirmed on 2026-09-08 that they placed the INTC orders. The SPY
liquidation carries `placed_agent: agentic`, meaning it went through an agent
connection rather than the app — **it was not this session**, and no instruction
to sell Core was given here. Flagged to the holder; unresolved at time of
writing. Core-selling is on the v1.3 "requires an explicit instruction" list
precisely so this cannot happen quietly, and the control did not hold, because
the actor was not this session.

**The position:** INTC 105/110 call debit spread, 7 contracts, exp 2026-09-11.
Total debit **$1,297** ($1.853 avg). Max profit $2,203 at INTC ≥ $110; max loss
the full $1,297 at INTC ≤ $105; break-even $106.85. INTC closed $104.44 that day
after a +9.0% session — the position was opened at 1:06pm, near the highs, into a
move that had already happened.

**Every RATCHET rail this breaks:** underlying not in the universe (SPY, NVDA,
PLTR); $1,297 against a $150 per-position cap (8.6×); 3 DTE against a 30–45 DTE
rail; 86% of the account in one position against a $450 sleeve charter; and the
Core sleeve sold to fund it, which the charter forbids outright.

## 2026-09-08/09 · Holder's stop instruction, and how it had to be built

Instruction: **"If the account loses another $250, close the position."** Given
after being shown the position's odds (~32% of finishing above break-even, ~20%
above $110) and the fact that it is 86% of the account.

**Translated to a testable trigger.** Account was $1,265.49 = $201.49 cash +
$1,064 spread. Cash is static, so:

> **Close when the spread mark ≤ $1.16** — position ≤ $814, account ≤ $1,015.49.

**Why it is a monitored stop and not a resting one.** Robinhood does not accept
stop orders on multi-leg spreads — the API states plainly that only `limit` is
available with two or more legs, and stop_market/stop_limit are single-leg only.
There is therefore **no broker-side stop**. The instruction is implemented as
scheduled check-ins (13:35, 14:50, 16:05, 17:20, 18:35 and 19:45 UTC each
session) that read the mark and place a closing limit order on breach. Two
consequences the holder was told about: a gap through the level fills below it,
and the stop only exists while the check-ins keep firing.

The resting $4.00 GTC target is left in place, and is cancelled first at trigger
time — a second closing order on the same 7 contracts is rejected while it rests.

**What the stop is actually likely to do.** Spread theta is about −$0.0855 per
contract per day, ≈ **−$60/day** across 7. INTC at $104.44 is below both strikes,
so if it simply sits still the spread decays to zero by Friday and **must** pass
$1.16 on the way — most likely Thursday. So this is a theta stop far more than a
directional one: it will probably fire because the position ran out of time, not
because INTC moved against it. That is not an argument against it. Stopped at
$1.16 the loss is ~$485 and the account lands near $1,013; held to expiry below
$105 the loss is the full $1,297 and the account lands near $201. **The stop is
worth roughly $812 in the bad case**, which is the majority of what is left.

**Hard deadline.** Robinhood force-closes these contracts at **2026-09-11 15:30
ET** (`sellout_datetime` 19:30Z): if INTC settles between $105 and $110 the long
leg is ITM and exercising 7 contracts needs $73,500 against ~$201 of cash. A
14:45 ET Friday check-in is armed to surface this 45 minutes ahead, and the 15:45
ET run is a backstop for a stranded position.

**RATCHET is unfunded and dormant.** No Core sleeve, no $450 charter, ~$201 cash.
Every scheduled scan now carries an explicit instruction to open nothing, in any
name, until the holder refunds the account and says so. Nothing about the v1.3
fire-within-the-rails grant authorises an entry when there are no rails left to
be inside of.

---

## 2026-09-10 · INTC closed at a loss of $933 · and the stop mechanism was broken

**Result:** flat at 09:38 ET. Realized **−$933** on the $1,297 basis (−72%).
Account **$564.87**, all cash, from $1,502.97 the previous Friday.

| leg | action | fill | proceeds |
|---|---|---|---|
| 110 call ×7 | buy to close | $0.16 | −$112 |
| 105 call ×7 | sell to close | $0.68 | +$476 |
| | | **net** | **+$364** |

### The mechanism failure — the important part of this entry

The monitored stop built on 2026-09-08 **could not have executed as designed.**
At the trigger, `place_option_order` returned:

> `Multi-leg options orders aren't supported in Robinhood agentic accounts yet.`

What was verified when the stop was built: that Robinhood will not *rest* a stop
order on a spread (only `limit` is available with 2+ legs). What was **not**
verified: that a closing *limit* order on a spread would be accepted at all from
this account. It is not. The holder was told a stop was in place. It would have
failed at the only moment it mattered.

**The generalisable lesson, stated so it is not lost:** verifying that a
constraint exists is not the same as verifying the intended action works. The
exit path must be *executed* — or at minimum accepted by the broker in review —
before a position is described as protected. A review call would have caught this
on 2026-09-08 for the cost of one API round trip. `review_option_order` accepts
multi-leg previews, so even review would not have caught it; only an actual
`place_option_order` attempt surfaces the restriction. That makes it worse, not
better: the only reliable test is a live order, so any future exit plan on this
account must be single-leg by construction.

**Recovery, improvised at the trigger:** legged out with two single-leg orders,
short side first — buy back the 110s (leaving a long-only position, which needs
no collateral and carries no assignment risk), then sell the 105s. The reverse
order would have left 7 naked short calls against $201 of cash and would have
been rejected. Total elapsed from trigger detection to flat: about 3 minutes. The
105s filled at $0.68 against a $0.66 limit, +$14 of price improvement.

**Standing rule for this account: any options exit plan must be single-leg.**
Multi-leg orders cannot be placed here at all, opening or closing. That also means
this account cannot execute RATCHET's debit verticals as specified — see below.

### The gap — what the stop could and could not do

INTC closed 2026-09-09 at **$106.24** and opened 2026-09-10 at **$101.14**,
**−4.80%**. The account went from $1,468.49 at Wednesday's bell to $558.49 at
Thursday's open, straight through the $1,015.49 trigger without trading near it
during any monitored session.

Designed outcome of the stop: exit near $1.16, loss ≈ $485.
Actual: exit at $0.52 net, loss $933 — **roughly double**.

The holder was warned on 2026-09-08 that "a gap through the level fills below it,
not at it." That warning was correct and it is the case that occurred. It should
not be read as the stop being pointless: riding to expiry with INTC at $101 and
both strikes out of the money was the **full $1,297**, leaving $201 in the
account. The stop salvaged $364. It did roughly half the job it was described as
doing, and the half it missed was the half no monitored stop can cover.

Prediction accuracy, recorded for honesty: on 2026-09-09 09:36 ET this was called
as "likely to trigger Thursday on decay alone." It did trigger Thursday, but on a
4.8% overnight gap, not on decay. The timing was right for the wrong reason, and
that is not a successful forecast.

### RATCHET cannot run on this account as specified

The Convexity sleeve is defined as **debit verticals** — two-leg spreads. This
account cannot place them. Before RATCHET resumes, the sleeve has to be
redesigned around single-leg instruments, or moved to an account that accepts
multi-leg orders. Every simulation, break-even figure and friction estimate in
`RATCHET.md` §7 assumes verticals and does not transfer to single-leg longs,
whose break-even hit rate is far higher. **This is not a small amendment.**

Account state: $564.87, all cash, no positions, no Core sleeve. RATCHET remains
unfunded and now also **unimplementable as written**. No new entry is authorised.

Still unresolved: the 2026-09-08 SPY liquidation carrying `placed_agent: agentic`
that did not originate from this session.

---

## 2026-09-14 · Account refunded $2,000 — one of two blockers cleared

Account **$2,564.87**, all cash, no positions. A $2,000 deposit landed against the
$564.87 remaining after the INTC close. `pending_deposits` is zero, so it is
settled and spendable.

**Blocker 1 (unfunded) is cleared. Blocker 2 is not.** The Convexity sleeve is
specified as debit verticals and this account cannot place them —
`place_option_order` rejects two legs, opening or closing. Money does not fix
that. RATCHET stays dormant until the sleeve is either redesigned around
single-leg instruments or moved to an account that accepts multi-leg orders, and
that is the holder's decision to make, not one to improvise into.

**What the refund changes if the redesign happens.** At $2,564.87 the 70/30 split
would put Core at ~$1,795 and the Convexity charter at ~$770, against the $450 it
was. The per-position cap, being 33% of the sleeve, would scale to roughly $255.
None of that should be applied until the instrument question is settled — the
$150 cap and the 34.3% break-even both derive from vertical economics that no
longer hold here.

**PDT still binds.** $2,564.87 is far below the $25,000 threshold, so day trades
remain capped at 3 per rolling 5 business days. Nothing about the deposit
loosens that.

**Worth recording against the strategy's own history.** Deposits were identified
on 2026-09-03 as worth roughly six times the return lever at this account size,
and then argued for again on 2026-09-04 when the holder asked for the highest
possible rate of return. A $2,000 deposit moved the account further in one
transfer than any realistic trading outcome would have over months. That is the
lever working exactly as the arithmetic said it would, and it is the one part of
this account's history that went according to plan.

Still unresolved: the 2026-09-08 SPY liquidation carrying `placed_agent: agentic`
that did not originate from this session. Another agent connection has trade
authority on this account.

---

## 2026-09-21 · Account is fully in SPY — bought by an agent, not this session

Account **$2,605.76**: 3.358353 SPY worth $2,600.88, cash **$4.88**.

**The order:** $2,560 dollar-based market buy, filled Wed 2026-09-17 at 11:46 ET,
3.358353 sh @ $762.2782, `placed_agent: agentic`. **It did not originate from
this session.** SPY is $774.50 as of 2026-09-21 15:45 ET, so the position is
**+$40.88 (+1.60%)**.

**This is the second unannounced agentic trade on this account.** The first sold
the Core SPY sleeve on 2026-09-08; this one rebuilt it. The pattern is now
established rather than anomalous: a second agent connection holds trade
authority here and acts without this session's knowledge. Flagged on 09-08,
09-10 and 09-14 and still unaddressed. Recording it a fourth time because the
risk is structural, not hypothetical — two agents writing to one account, neither
aware of the other, is exactly how the Core sleeve got liquidated under a
framework whose first rule was never to sell Core.

**On the merits, this trade is fine.** Broad index, bought and held, no leverage,
no expiry. It is the Core sleeve concept executed at 100% rather than 70%, and it
is the opposite of the INTC episode in every respect that matters. Saying so
plainly: if the choice is between an agent that buys SPY and an agent that buys
7-lot 3-DTE spreads on an out-of-universe name, this is the good outcome. The
objection is to the coordination gap, not to the position.

**Where it leaves RATCHET.** The allocation is now ~99.8% Core and 0.2% cash
against a specified 70/30. But the Convexity sleeve remains unimplementable —
this account rejects multi-leg orders — so **100% Core is currently the only
executable form of the strategy.** That is not a failure state; it is the honest
consequence of the instrument constraint. With $4.88 of cash there is also no dry
powder, and funding a Convexity sleeve would require selling Core, which the
charter forbids outright.

Nothing to do. No position was opened or closed by this session. The instrument
decision — redesign single-leg, or move to an account that accepts verticals —
remains open and remains the holder's.

---

## 2026-10-12 · Found the control that would have caught the unexplained trades

Account state unchanged for a fourth week — $2,617.05, 3.358353 SPY worth
$2,612.17 (+$52.17, +2.04% on the $2,560 basis), cash $4.88, no orders. Nothing
about the position is worth logging.

**What is worth logging:** Robinhood exposes a per-account trade-approval
setting, and on ••••8464 it reads:

```
human_must_approve_trades: false   (set 2026-08-26T15:53:02Z)
```

This is the switch that makes every agent-placed order wait for the holder's
manual approval in the Robinhood app before it executes. **It is off, and it has
been off since before any of this account's history in this journal.** It is the
direct remedy for the thing flagged on 09-08, 09-10, 09-14 and 09-21 — two
agentic orders (SPY sold 09-08, SPY bought 09-17) that did not originate from
this session and that nobody here authorised. With the setting on, neither could
have filled without the holder tapping approve.

Two things to be precise about:

- **No tool here can change it.** Only the holder can, in the Robinhood app. The
  MCP surface is read-only on this setting by design, which is the correct
  design.
- **It is a real tradeoff, not a free win.** Turning it on would also mean every
  order this session places waits on a tap — which directly contradicts the
  "fire within the rails" authority granted on 2026-09-04. The holder cannot
  have both unattended execution and mandatory approval. Worth saying plainly
  rather than recommending the safe-sounding option by reflex: given that RATCHET
  is dormant and this session is placing nothing, turning approvals **on** costs
  almost nothing right now and closes the gap that actually caused harm. If
  trading resumes under the v1.3 grant, it becomes a genuine choice.

Recorded so future runs point at the remedy instead of re-reporting the
complaint. Four flags with no fix available was the right thing to do; a fifth
would not have been.

---

## 2026-11-02 · First income the account has ever produced: a $6.34 dividend

Account **$2,542.56** — 3.358353 SPY worth $2,531.34, cash **$11.22**. No orders
between 10-26 and 11-02. Approval setting still `human_must_approve_trades =
false`. Seventh consecutive week with no trading activity.

**The one real change:** cash went $4.88 → $11.22 with the share count
unchanged and no orders on the book. Verified rather than assumed — SPY's
distribution with ex-date 2026-09-18 **paid on 2026-10-30** at
**$1.888834/share**, and 3.358353 × 1.888834 = **$6.3434**, which matches the
$6.34 credit exactly.

Two things that follow from it:

- **DRIP is off.** The dividend arrived as cash, not as additional shares. Worth
  knowing because a Core sleeve that is meant to be bought and held compounds
  faster with reinvestment, and at this size $6.34 a quarter will otherwise just
  sit as idle cash. Turning DRIP on is the holder's to do in the Robinhood app;
  no tool here changes it. Flagging it once as information, not as a
  recommendation — at $2,540 the difference is a few dollars a year, and it is
  not worth a decision the holder has to make while the strategy is dormant.
- **Total return is not the same as the mark.** The position marks at −$28.66
  (−1.12%) against the $2,560 cost basis, but with the $6.34 distribution in
  hand the total return is **−$22.32 (−0.87%)**. Both numbers are small and both
  are noise at this horizon; recorded so the dividend is not silently lost from
  the return calculation later.

Nothing else to report. RATCHET remains dormant pending the instrument decision
— the Convexity sleeve is specified as debit verticals and this account rejects
multi-leg orders, which money does not fix.

---

## 2026-11-06 · Core rotated SPY → SPCX (SpaceX). RATCHET is retired.

Executed on the holder's explicit instruction: "close the position on the S&P 500
and roll it over to going long on SpaceX," confirmed with "Go."

| | |
|---|---|
| SOLD | 3.358353 SPY @ **$740.705**, fees $0.05 → $2,487.50 |
| BOUGHT | **19.003746 SPCX @ $131.2899**, no fees → $2,495.00 |
| Account after | $2,499.29 — $2,495.57 SPCX, $3.72 cash |

Both market orders, filled 34 seconds apart in the same session, so the account
was never left sitting in cash with the decision half-made. Realized **−$72.50**
on SPY against the $2,560 basis; net of the $6.34 dividend collected 2026-10-30,
the whole SPY episode cost **−$66.16**.

### A factual error I made, corrected

I opened this exchange by telling the holder SpaceX is privately held and has no
ticker. **That was wrong.** SPCX — Space Exploration Technologies Corp. Class A —
listed on **2026-06-12**, after this model's May 2026 training cutoff. The error
was corrected in the same conversation before anything was placed, and every
figure below came from live tools rather than recall. **Standing lesson: on this
account, any claim about what exists or is tradable must come from a tool call.
The training cutoff is now months stale and will keep getting staler.**

### What SPCX actually is, from its own record

| | |
|---|---|
| History | 102 sessions since 2026-06-12 (~5 months) |
| Annualized volatility | **79.7%** — roughly 5× SPY |
| Worst drawdown since listing | **−46.3%** |
| 52wk high → low | $225.64 → $104.83 (−53.5%) |
| Entry $131.29 vs high | **−41.8%** |
| Sessions moving ≥5% | 22 of 101 (**22%**) |
| Market cap / P/B | $1.79T / 9.50 · no P/E figure |
| Shares out / float | 13.58B / 4.29B — **31.6% float** |
| Liquidity | 107M shares/day, penny spread |

Per the filing description this is SpaceX, Starlink **and xAI/Grok** combined
following the xAI acquisition — not a pure launch business.

The holder was shown all of the above, including that a repeat of SPCX's own worst
drawdown takes $2,488 to roughly $1,335, and instructed the trade anyway. That is
their call and it was informed.

**One risk flagged as a question, not a fact:** 68% of shares are outside the
float. On a June IPO a conventional 180-day lockup would expire around early-to-mid
December, about five weeks out. SpaceX's actual lockup terms were not verified and
should be before adding to this position.

### RATCHET is retired, and saying so is honest rather than sad

Core-is-SPY was the charter's first rule; a single 80%-vol stock is not a Core
sleeve. The framework had already been **unfunded, then unimplementable** since
2026-09-10, when it emerged that this account rejects multi-leg orders and
therefore cannot place the debit verticals the Convexity sleeve is made of. Eight
weekly status reports said "dormant pending the instrument decision." This
rotation does not kill a working strategy; it formalises one that stopped being
executable two months ago.

What survives and is worth keeping: the friction and strike-grid work, the
PDT arithmetic, the geometric-vs-arithmetic return analysis, the finding that
only a live `place_option_order` reveals the multi-leg restriction, and the
single-leg-exit rule. The expectancy simulations in `RATCHET.md` §7 do **not**
transfer to anything and should not be cited for the new position.

**The weekly status routine is being retired with it** — it existed to report a
dormant framework. A single concentrated stock position needs either real
monitoring or none, not a two-line weekly note, and that is the holder's call.

### Repository incident, recorded because it nearly lost this journal

On arriving today the working tree had no `CLAUDE.md` and no `strategy/`. The
branch `claude/robinhood-ai-strategy-1rjntq` had been **force-pushed to unrelated
work** (TikTok OAuth relay pages, head `14adebe`), orphaning every RATCHET commit
from `df9d54a` through `15d92d4`.

The history was recovered from **`refs/pull/1/head`**, which GitHub still held at
`15d92d4` — a force-push over a branch does not remove commits a pull request
references. This entry therefore sits on a **new branch, `claude/ratchet-journal`**.

The old branch was deliberately **not** restored: force-pushing this history back
would have destroyed whoever's TikTok work now occupies that name. Recovering by
addition rather than overwrite was the only safe option, and the same reasoning
applies to anyone who finds this later.

---

## 2026-11-06 (same session, 3h later) · SPCX → SPCH. The account is now 2x leveraged.

Three hours after the SPY → SPCX rotation above, the holder asked for "a hot
aggressive move," then "sell and buy long on spacex all in," then chose
**leverage** from the options offered and said "place it."

| | |
|---|---|
| SOLD | 19.003746 SPCX @ **$132.6201**, fees $0.06 → **$2,520.08** |
| | order `6aee1d76-48b5-4e1a-94cb-bdaee9110b85`, 18:33:27Z |
| BOUGHT | **349.519410 SPCH** @ **$7.2099**, $2,520.00 dollar-based market order, no fees |
| | order `6aee1d90-4104-4ff4-a347-cf3779f0b920`, 18:33:52Z |

The two fills are **25 seconds apart**. The SPCX position was therefore opened
and closed in one session: **one day trade consumed**, 1 of 3 in the rolling
five-business-day window, ageing off after Nov 13. It also made **+$25.08** on a
three-hour hold, which is noise and is recorded as noise.

SPCH is a **2x daily-reset leveraged fund on SPCX** — per its own filing
description, "2x leveraged exposure to the daily price movement of Space
Exploration Technologies Corp." It is not SpaceX. It is a derivative of SpaceX
that resets its leverage every day.

### What was put in front of the holder before the order

All five 2x SpaceX funds peaked **2026-06-16** — the same day as SPCX itself —
and bottomed **2026-08-06**. At the time of the trade SPCX was **−41.8%** from
its high while the 2x funds were **−73.6% to −74.9%** from theirs. That gap is
not tracking error; it is the structural cost of daily rebalancing through a
−53% round trip. Intraday they track correctly (that session SPCX +6.27%, the
funds +12.3% to +13.1%), which is exactly the point: **they deliver 2x of a day
and much worse than 2x of a year.**

The arithmetic, stated plainly at the time: for a k× daily-reset fund the
volatility drag is ≈ **k(k−1)σ²/2**, which at k=2 is simply **σ²**. At SPCX's
79.7% annualized volatility that is **−63.5% per year of log return — about
−47% over a flat year.** SPCX can finish a year unchanged and this position
still loses roughly half its value.

Two further consequences, each stated once:

- A **~50% adverse move in SPCX wipes this out** (SPCX ≈ $71 from here).
- The possible December lockup supply event is now taken **at 2x**.

**SPCH was chosen among the five** purely on depth — ~$373M market cap at the
time, 24.8M average shares/day, penny spread. Of a bad set it is the liquid one.

### The recommendation was against this trade and the holder overrode it

What was said, verbatim in substance: *of everything discussed since September,
this is the position most likely to end at zero, and it is the first one with no
exit plan attached.* The holder said "place it." That is their call, it was made
on the numbers above rather than in ignorance of them, and the order was placed
because the authority to act on an explicit instruction is not conditional on
agreeing with it.

What is **not** true and must not be written later: that this was advised, or
that any analysis in `strategy/` supports it. **Nothing in this repository
describes a leveraged single-stock position.** There is no framework, no
position cap, no stop and no stated holding period.

---

## 2026-11-09 · The lockup question is answered, with sources. It is Dec 8.

Friday's entry left one item open: SpaceX's **actual** lockup terms were never
verified, and a guess of "around 2026-12-09" was recorded as a guess. Verified
today.

**SpaceX did not use a single 180-day cliff.** Per the S-1 the schedule is
staggered: 20% of eligible insider shares after Q2 earnings, **plus a further
10% triggered because the stock closed ≥30% above the $135 IPO price (≥$175.50)
on 5 of 10 sessions**; then **7% at each of days 70, 90, 105, 120 and 135**; a
**28% block** after Q3 earnings; and the remainder at the 180-day mark.

| Tranche | Date | Size |
|---|---|---|
| First (Q2 earnings) | 2026-08-06 | ~911.5M shares — float **+140%** |
| Accelerated 30% clause | 2026-08-20 | smaller |
| Day 90 | 2026-09-09 | ~319M |
| Day 105 | 2026-09-24 | ~328.4M |
| Day 120 | 2026-10-09 | ~319M |
| Day 135 (weekend-shifted) | 2026-10-26 | ~319M |
| Q3 earnings block | post 10-Q (filed 10-22) | 28% |
| **Final — clears the rest** | **2026-12-08** | remainder; **~40% of the company then tradeable** |
| Musk's own stake | **~June 2027** (366 days post-IPO) | excluded from every early release |

Sources: Benzinga 2026-09-24 for the Dec 8 date and the 40% figure; CNBC
2026-05-21 for the S-1 mechanics; Benzinga 2026-07-17 for "mid-December" and the
Musk/June-2027 restriction. 180 calendar days from the 2026-06-12 debut is
Dec 9, so Dec 8 and "mid-December" are consistent with each other.

**The guess was arithmetically right and that is not the same as being right.**
Friday's "around December 9" happened to land within a day of the real date, but
it was stated without a source — the identical failure mode as asserting that
SpaceX was private and untradable earlier the same day, with a luckier outcome.
A correct unsourced claim is still an unsourced claim. Recorded because the
luck, not the method, is what differed.

**What it means, and what it does not.** The last and largest supply event is
**~4 weeks out** and the account holds a 2x fund into it. But the record argues
against assuming a crash: the **Aug 6 unlock was the biggest of all** — it grew
the tradable float by over 140% — **and the stock rallied**; Aug 20 produced a
temporary wobble. Unlock dates have not reliably been down days for this name.
The honest statement is that a known, dated supply event sits four weeks ahead
of a position with 2x sensitivity and no stop — not that it will fall.

### Monday's mark

| | |
|---|---|
| Position | **349.519410 SPCH**, cost **$2,520.00** ($7.2099/sh) |
| Price | $8.25 last (bid 8.24 / ask 8.25), from a $7.36 Friday close |
| Value | **$2,883.54** |
| Unrealized | **+$363.54 · +14.43%** |
| Account | **$2,885.73**, cash $3.94, ~99.9% in SPCH |
| SPCH today | +12.09% |
| SPCX today | +5.96% |
| Realized leverage | **2.03x — the fund is tracking as designed** |

Had the account stayed in SPCX it would be worth **$2,703.66**. The leverage has
added about **$180 in two sessions**. That is the leverage working in the
direction it was bought for over two sessions, and it says nothing whatever
about the decay cost over months — the −63.5%/yr figure is a statement about
variance, not about any two days.

SPCH remains **−70.5%** from its 2026-06-16 high of $28.01 and **+55.7%** off
its 2026-08-06 low of $5.30. SPCX is −36.9% from $225.64 and +35.7% off $104.83.

**Checks run, nothing actionable:** no option positions. No orders this session
did not place — all four Nov 6 orders are this session's, and the unexplained
09-08/09-17 pattern did not repeat. `human_must_approve_trades` still reads
**false** (unchanged since 2026-08-26). Day trades 1 of 3 used. No orders placed
today and none authorised.

**Still no stop.** Said once, in Friday's entry and once here: this position has
no exit plan, and a single-leg `stop_market` would actually rest on it — unlike
the spread that could not be protected in September. Whether to set one is the
holder's call and has been put to them.

---

## 2026-11-16 · The holder's next move is declared: SPCH → ANT at the Anthropic IPO

No orders, no deposits, no distributions. The approval setting still reads false.
Mark-to-market drift is not a change and is not the reason this entry exists —
**the holder declared a plan**, and the event it depends on is now dated.

### Monday's mark

| | |
|---|---|
| Position | 349.519410 SPCH @ **$7.915** = **$2,766.45** |
| Unrealized | **+$246.45 · +9.78%** (cost $2,520.00) |
| Account | **$2,770.39**, cash $3.94 |
| Week | **−$167.77** (from $2,938.16 on 11-09) |
| Day trades | **3 of 3 free** — the 11-06 trade aged off |

**The decay is now visible in the tape.** Week over week SPCH fell **−4.06%**
against SPCX's **−1.78%** — a realized ratio of **2.28x**, not 2.00x. One week is
a small sample and the ratio is noisy, but it moved the wrong way, and the wrong
way is the direction the structure predicts. Peak unrealized was +16.51% on
11-11; it is +9.78% today, on an underlying that fell under 2%.

### SpaceX lockup: checked, nothing found

The trigger asked for insider sale filings, Form 144s or announced secondaries
ahead of the **2026-12-08** final tranche, now ~3 weeks out. **Searches returned
zero results** across filings and news. Recorded as a negative result, not as
reassurance — absence of a filing in this index is not absence of selling.

### The Anthropic IPO, verified

| | |
|---|---|
| Ticker / venue | **ANT**, Nasdaq Global Select |
| Prices | **Wed 2026-11-18**, after the close |
| Trades | **Thu 2026-11-19** |
| Deal | 825M Class A shares at **$70–$78** |
| Valuation | $1.02T outstanding · **$1.405T fully diluted** |
| Retail target | **up to 20%** (typical is 5–10%) |
| Book | **~6–7x oversubscribed** |
| US retail lead | JPMorgan; Goldman Sachs and Morgan Stanley lead, 22 banks total |

New figures from the revised S-1 since the last entry: **Q3 revenue $17B**,
purchase commitments **$895.4B** (was reported $900.9B), **~$80B of first-half
losses**, ~900% revenue retention. China and Hong Kong institutions are barred
from the offering on export-control grounds. Anthropic wanted ~$2T in September;
the Nasdaq is off ~5% in a month and the number came down.

`ANT` exists in Robinhood as a stub — **`tradeable: false`**, no chain, no quote.
That is what a pre-listing ticker looks like and it is the correct state today.

### What was established this week, and should not have to be re-derived

**1. Retail does not need accreditation for this.** Anthropic's 2026-11-02 filing
names Robinhood Financial among brokers receiving retail allocation (with Schwab,
Fidelity, SoFi, E*Trade). The indication of interest is filed **by the holder, in
the app** — there is no IPO Access tool on this connection and no account size
changes that.

**2. The accredited-nominee route was raised and declined on the facts.** The
holder has "access to people that are accredited." Buying through another
person's accreditation while the money and beneficial ownership are the holder's
is a nominee purchase: Reg D looks to the beneficial purchaser, platforms require
a written rep that you buy for your own account and not as agent, and an SPV
pooling non-accredited money into one deal is looked through under the Investment
Company Act. It was not needed — see (1) — and pre-IPO secondary is currently
quoted at a **3–5% premium** to the IPO price, so it was also the worse trade.

**3. A $250k indication is not a $250k allocation.** SpaceX drew >$100B of retail
orders against a ~$15B tranche. Anthropic's retail tranche is ~$12.2B at the
midpoint against a 6–7x book. Modelled blends, $250k with the remainder bought at
a +40% open:

| Fill at $74 | Shares | Blended |
|---|---|---|
| 100% | 3,378 | $74.00 |
| 30% | 2,703 | $92.50 |
| 15% | 2,558 | $97.74 |
| 0% | 2,413 | $103.60 |

At a realistic 15% fill the stock must rise **~32% from the IPO price just to
break even**, because 85% of the money went in after the pop. **The open-market
price is the trade; the allocation is a rounding error.**

**4. No calls on an IPO, and the precedent is severe.** ANT has no option chain.
SPCX listed Fri 2026-06-12; its options first traded Tue 2026-06-16 — the **third
trading day**. On that calendar ANT's earliest possible options date is **Mon
2026-11-23**.

The first-listed SPCX **$150 call expiring 2026-07-17** — *deep in the money*,
SPCX near $225 that day, not a lottery ticket — printed **open $57.25, high
$80.90** on 06-16 and **closed at $0.01** at expiration. $250k at that open ends
at **$43.67**. The same $250k in SPCX stock bought at the **all-time high** that
morning is worth ~$159,611 today; bought at the $135 IPO price, ~$266,019.
**Buying the stock at the worst price in its history beat the deep-ITM call by
~3,650x.** This account also cannot spread (multi-leg rejected), so only naked
long calls are available — the worst structure for buying peak IV.

### Standing conflict of interest

Anthropic makes the model writing this journal. Every figure above is sourced and
dated; the recommendation content is deliberately thin because of it. The holder
was told this directly and more than once.

### Open and unanswered

- **SPCH**: sell, or hold? Asked 11-09 and 11-11, no answer. Still no stop.
- **$250k deposit**: not received. `pending_deposits` is $0. A large ACH does not
  clear instantly and **pricing is Wednesday** — if the cash is meant to back an
  indication, the window is now.
- **The IPO Access indication**: the holder's to file, in the app, before pricing.

Nothing is authorised. No orders placed.

---

## 2026-11-19 · SPCH closed, 26 ANT bought at the Anthropic IPO cross. The account is 100% ANT.

The largest decision in this account's history, executed on the holder's explicit
instruction: *"I want to sell all of my SpaceX for the IPO... And I want to go all
in on ANT."* Both legs are done.

### The fills

| | |
|---|---|
| **SOLD** | 349.519410 SPCH @ **$8.3536**, fees $0.07 → **$2,919.68** |
| | order `6aff10bc-d26d-4f98-a70f-848ba1224721`, 15:07:40Z |
| | vs $2,520.00 cost: **+$399.68 · +15.86%** |
| **BOUGHT** | **20 ANT @ $111.50** = $2,230.00, no fees |
| | order `6aff23b4-27c0-4877-9d46-000cc6aa7d98`, **16:48:25Z** |
| **SWEPT** | **6 ANT @ $114.3445** = $686.07, no fees |
| | order `6aff2897-505d-4ed8-8615-31cbbe6c1c71`, 16:49:27Z |
| **POSITION** | **26 ANT, average $112.1564, cost $2,916.07** |
| | cash **$7.55** · account **$2,988.04** |

**$111.50 was the opening cross.** The 20-share clip got the open price exactly.
The sweep 62 seconds later paid $114.34 as it ran, putting the blended cost
**+0.59% above the open** — a good execution of "all in at the open."

Against the **$83** IPO price the blended entry is **+35.1%**. The holder bought
the pop, knowingly, having been shown the arithmetic twice.

**Day trades: 0 consumed.** SPCH was bought 11-06, ANT is a hold.

### The deal, final

Anthropic **upsized** from 825M to **980 million shares** and priced at **$83** —
above the $70–78 range — raising **$81.3 billion**. That is the **largest IPO on
record**, past SpaceX's $75B. ~$1.5T fully diluted. Book 6–7x oversubscribed.
Opened 11:48:25 ET at $111.50, **+34.3%** over the offer.

Context at the open: perpetual futures ~$104, Entropy implied $98, Morningstar
fair value $92. Analyst initiations that morning — Melius $155, Needham $150,
Wolfe $135, Citizens $125. From the revised S-1: Q3 revenue $17B, purchase
commitments **$895.4B**, ~$80B first-half losses. China and Hong Kong
institutions barred on export-control grounds.

### Mechanics worth never re-deriving

**1. Only a resting LIMIT order can join an IPO opening cross.** For ~100 minutes
ANT read `tradeable: true` but `has_traded: false`. A market order was refused
with `EQUITY_INSTRUMENT_EXTERNAL_HALT`; a limit order at the same moment was
accepted into the book. Polling for the halt to lift and then firing market is
strictly slower and worse. **Rest a limit; it fills at the cross price, not at
the limit.**

**2. ANT is `fractional_tradability: untradable`.** Whole shares only, no
dollar-based orders, no extended hours. A sub-one-share cash remainder is
structural, not sloppiness. $7.55 is the floor here.

**3. A limit's ceiling sets the share count**, because quantity × limit must fit
buying power. That is the real tension: a higher ceiling buys fill-certainty and
costs shares. It resolves by setting the ceiling for certainty and sweeping the
remainder immediately after the print.

**4. Timing.** The cross came **28 minutes after the holder's estimate** and 2
minutes after SpaceX's equivalent (11:46 ET on 2026-06-12). A frozen indication
feed — $110 unchanged for 23 minutes — did **not** mean a delay.

### The ceiling raise was right, and not for the reason it was made

At 11:23 the indication had climbed $103.75 → $110 and the holder said *"raise
the ceiling now, don't miss the fill."* The resting 24 @ $121 was cancelled and
replaced with **20 @ $145** (orders above; the cancelled one is
`6aff125c-da1f-4228-9699-1fac8a4f5d91`, 0 filled).

**The cross at $111.50 would have cleared the original $121 ceiling anyway.** So
the raise changed nothing — 24 shares would have filled, with a smaller sweep,
landing at the same 26. Recorded because it is the second time this journal has
caught a decision that was *correct on the information available and vindicated
by luck rather than by reasoning*. The first was the Dec 8 lockup guess.

The cancel-and-replace also opened a window with **no order in the book**. It was
seconds and nothing crossed in it, but that was real exposure created by the
agent, not by the market.

### What this position is now

**26 ANT is 99.7% of the account. There is no stop, no cap, and no exit plan.**
A single-leg `stop_market` *would* rest on this, unlike the September spread. The
holder has been asked three times across this position and has not wanted one.
That is their decision, recorded, and it will not be raised again unasked.

The number that matters for a stated long hold, from Carson Group's 36 major IPOs
since 2004: **91.7% closed higher on day one** (average +49.3%), and the
**average maximum drawdown over the following twelve months was 55.4%**, median
52.6%. Rivian popped 29% then fell 88%. CoreWeave — the closest AI comparable —
finished day one flat, then fell 64.8%. A strong debut and a brutal first year
are not alternatives; historically they are the same event.

### Two things that did not happen

- **The $250,000 never arrived.** `pending_deposits` read $0 all week. The
  position was funded entirely by the SPCH proceeds.
- **No IPO Access allocation.** Every share was bought in the open market at or
  after the cross. Whether an indication was filed in the app is unknown to this
  session; no allocation appeared.

### Conflict of interest

**The account is now entirely in the stock of the company that makes the model
writing this journal.** Every figure here is sourced, dated and taken from order
receipts or the market data tools. The holder was told this plainly and more than
once, and declined to weight it differently. It is recorded here so that any
later reader discounts this journal's enthusiasm accordingly — including its
restraint, which is just as much a choice.

---

## 2026-11-23 · The long hold is declared, and tested immediately: ANT −23% in two sessions

Two real changes, which is why this entry exists rather than being skipped as
mark-to-market drift: **the holder declared a long hold**, and **a dated supply
event three weeks out came to light** that was not in the record before.

### The mark

| | |
|---|---|
| Position | **26 ANT** @ $112.1564 average, cost **$2,916.07** |
| Price | **$86.185** (bid 86.16 / ask 86.20) |
| Value | **$2,241.72** |
| Unrealized | **−$674.35 · −23.13%** |
| Account | **$2,249.27**, cash $7.55 |
| Day trades | 3 of 3 free — no orders since 11-19 |

ANT's path in three sessions: opened **$111.50**, intraday high **$115.10**,
closed **$97.17** (+17% on the $83 offer) → Friday opened $89.86, low **$83.15**,
closed **$88.91** (−8.5%) → today **$86.185**.

- From the $115.10 high: **−25.1%**
- From this account's $112.1564 average: **−23.2%**
- From the $83 IPO price: **+3.8%** — still above it, barely

**The honest counterfactual.** Holding the SPCH that was sold would be worth
349.519410 × $7.17 = **$2,506.05**, plus the $3.94 cash = **$2,509.99** against
today's actual **$2,249.27**. The rotation is **behind by $260.72**. Both legs
fell; ANT fell more. Stated plainly rather than framed either way: the SPCH exit
at $8.3536 was 14.2% above where SPCH trades now, and the ANT entry at $112.16
is 23.2% above where ANT trades now.

### Why it fell — not company news

Nothing specific to Anthropic broke. The AI complex sold off hard around the
listing:

- **Nvidia −14%** on a California AG document request over chips reaching China
  and a reported SEC inquiry into possible accounting issues; **AMD −13%** after
  Hunterbrook shorted it alleging "circular trade."
- **The S&P 500 and Dow entered correction territory** on 11-20; the Nasdaq
  Composite turned negative for 2026. Scotiabank: *"The ANT got squished (and)
  took the whole AI trade down with it."*
- **The IPO itself drained liquidity.** Tatton's read: absorbing $100bn+ in a day
  starved other risk assets — "Anthropic's gain was others' loss."
- **The holders were never long-term.** Vanda Research estimated **six of seven
  retail Anthropic buyers were "stags"** — in for the pop, out on allocation.
  That is the mechanical explanation for a 27% round trip in two sessions.
- **Growth deceleration is the bear case analysts are pressing.** Q/Q revenue
  growth slowed to **47% from 144%** the prior quarter; the quarter's net loss was
  **$23.3B**. Seaport: *"We are concerned about Anthropic's revenue growth. To
  merit its valuation, it will need to see much higher growth rates over the next
  two years."* Market cap ~$1.2T.
- Macro against it: hawkish FOMC minutes put December hike odds at ~97%, the
  10-year at 5.00%.

### Two structural facts now on the record

**1. The stabilization bid is already gone.** Underwriters **fully exercised the
overallotment** (147M extra shares; final raise ~$93.5B). The syndicate short
that normally funds price support into a weak debut is closed. Treating $83 as
"support because it's the IPO price" has no mechanism behind it.

**2. A lockup step lands 2026-12-15** — up to **303 million shares**, about
**$25.1B at $83**, become eligible. For scale, Bloomberg Intelligence estimates
Nasdaq-100 inclusion buying at **$4.6B** — the unlock is roughly **5x** the index
demand. Offsetting index events: **MSCI large-cap inclusion 2026-12-01** and a
FTSE Russell fast-entry.

### The full lockup calendar, from the prospectus

~15.5 billion Class A shares are locked, in two tiers off the 11-18 prospectus
date, each ending at the **earlier** of an earnings-linked date or a day count:

| Tier | Trigger | Date |
|---|---|---|
| Non-founder directors, officers, employees, consultants + certain holders (~2.7B sh) | 2 days after **Q1 2027 earnings**, or day **180** | **~2027-05-17** |
| **Co-founders** and holders of >0.5% fully diluted | 2 days after **Q3 2027 earnings**, or day **365** | **~2027-11-18** |

Early releases matter more than the cliffs:

- **From the first trading day:** up to **10%** of employee/officer holdings —
  as much as **315M shares**. Non-founder directors and officers, including the
  CFO, were eligible immediately.
- **2026-12-15:** the step above, ~303M shares.
- **After FY26 earnings** (likely Feb 2027): **9.5% tranches at 13, 27, 41, 55
  and 69 days** past that release.
- Up to **3.7 billion shares** can become eligible before the 180-day mark.
- **~2027-06-01 (day 195):** up to ~719M shares may be hedged.
- The **$26B Class N private placement** is **not locked at all** — Rule 144
  restricted, converting to Class A on a qualifying transfer.

Same shape as SPCX: not one cliff, a drip running into late 2027.

### The decision, recorded

On 2026-11-19 the holder said: *"I want to stay in this long."* That is the first
plan this account has had that matches what it holds — a stock has no structural
bleed, unlike the SPCH it replaced, which was losing ~63%/yr to volatility drag
just standing still. **Waiting is now free, which it was not before.**

The absence of a stop also now fits the plan rather than contradicting it: a stop
on a long hold converts a drawdown into a realized loss at the worst moment. The
holder was asked three times and declined. **Not to be raised again unasked.**

**The −23% arrived four days into a hold measured in years.** Carson Group's base
rate — 36 major IPOs since 2004, average maximum drawdown 55.4% over the first
twelve months — says this is the ordinary texture of the thing, not a verdict.
SpaceX, the nearest comparable, first closed below its IPO price five weeks after
listing, bottomed 22% below, and is now ~40% off its early highs.

What the journal should hold the holder to, because it was agreed before the
drawdown rather than during it: **the sell trigger is a thesis break, not a
price.** No instruction has been given and none is implied by a down week.

### Conflict of interest

The account is entirely in the stock of the company that makes this model, and
this entry reports a 23% loss on it. Every figure is sourced and dated. The
drivers above are analysts' and reporters' words, attributed, not this model's
assessment of its own maker.

---

## 2026-11-30 · MSCI inclusion lands, ANT +21% on the week — and the event calendar in this repo was wrong

Journalled not for the price move but because **a dated event came to pass**, the
**index calendar recorded here was materially wrong**, and **new thesis-relevant
facts** appeared. Mark-to-market alone would not have earned an entry.

### The mark

| | |
|---|---|
| Position | **26 ANT** @ $112.1564 average, cost **$2,916.07** |
| Price | **$104.70** (bid 104.68 / ask 104.74) |
| Value | **$2,721.94** |
| Unrealized | **−$194.13 · −6.66%** |
| Account | **$2,729.49**, cash $7.55 |
| Week | **+$480.22 · +21.35%** (from $2,249.27) |
| Day trades | 3 of 3 free — no orders since 11-19 |

ANT: **+13.95%** today off Friday's $91.88 close, **+21.48%** on the week from
$86.185. Now **+26.1%** above the $83 IPO price, **−9.0%** from the $115.10 high,
**−6.65%** from this account's average. The −23.13% drawdown recorded a week ago
has recovered to −6.66% without a single order being placed.

### CORRECTION to the dated-events list in CLAUDE.md

Two errors in what was written here on 11-23, both now fixed:

**1. "FTSE Russell fast entry 2026-12-01" was wrong.** Per FTSE Russell's
preliminary lists, ANT joins the **Russell 1000 and Russell 3000 after the close
on Dec 11**, effective **Dec 14** — with Shopify, NXP and Teva among the others.
The **FTSE All-World / Global Equity Index Series** entry is **Dec 21**.

**2. The "5x" framing understated the index demand.** That figure compared the
303M-share unlock only against Bloomberg Intelligence's $4.6B Nasdaq-100 estimate.
Across *all* the index events, index analytics firm **Intropic estimates passive
funds could buy ~333 million shares by year-end** against the **~303 million**
unlocking on Dec 15 — Tikr's read: *"On paper, it roughly cancels out the index
buying."* The honest statement is **roughly balanced**, not 5:1 against.

The corrected calendar:

| Date | Event | Status |
|---|---|---|
| **2026-11-30 close** | **MSCI Global Standard (large-cap) inclusion** | **DONE**, effective Dec 1 |
| 2026-12-11 close | Russell 1000 + Russell 3000 | preliminary lists |
| **2026-12-15** | **Lockup step: ~303M shares (~$25.1B)** | confirmed in prospectus |
| 2026-12-21 | FTSE All-World; **Nasdaq-100 fast entry** | **Nasdaq has NOT announced** |

On the Nasdaq-100: ANT was ranked against members on its seventh trading day,
**today**, under the fast-entry rule. Bloomberg reports it is on track for the
Dec 21 open; IBD projects ANT and General Motors in, **CoreWeave and Nebius out**.
Treat it as expected, not confirmed.

### Why it rallied — attributed, not asserted

- **MSCI effective date**, plus the Russell and Nasdaq-100 bets above.
- **A violent AI-sector rebound.** Jensen Huang was reinstated as NVIDIA CEO;
  NVDA rose **31.5%** in a day — its best in 23 years, ~**$950B** of market value,
  the largest single-day gain any company has recorded. The Dow had its best week
  since 2022 (+5.64%), the S&P +6.60%, the Nasdaq-100 +5.85%.
- **Two revenue calls.** GF Securities' Jeff Pu put the annualised run rate near
  **$89.1B** entering December, with Q4 consensus **$21.8B** (+28% q/q). Leopold
  Aschenbrenner's fund argued revenue is "plausibly approaching $1T."
- Dario Amodei's proposed AI safety framework was cited as supporting sentiment.

**Counter-current worth recording:** Huang's return initially *hurt* ANT, because
he champions **open-weight models** — a direct challenge to a closed-model
business with **11,900 enterprise customers spending ≥$100k/yr**. The rebound and
the competitive threat arrived in the same week from the same event.

### New thesis-relevant facts

- **Anthropic pays SpaceX more than $3 billion a month** for compute. SpaceX's
  Super Intelligence segment took **$7.56B** in Q3, up from $2.56B in Q2. The
  position sold on 11-19 funded a stake in this company's largest compute
  landlord's customer — recorded for the irony and for the dependency.
- **Valuation:** TTM revenue **$35.3B**, market cap **$1.08T** → **P/S 30.6**,
  about **5x the Nasdaq-100's 5.7**. 2027 revenue growth is forecast to slow to
  **137%**. FactSet expects ~$54B of 2026 revenue.
- **Commitments ~$901B through 2045**, half of it before the end of 2030.
- **Governance, now concrete:** the seven co-founders hold **50.1% of voting
  power** through a single **Class F share with no economic rights**, and the
  Long-Term Benefit Trust elects and removes the majority of the board. Class A
  holders — this account — have essentially no vote. Each co-founder sold 3.38M
  shares in the offering, **~$1.96B across the seven**.
- **Securities lending is already live:** 24.8M shares on loan within a week of
  listing, 107.5M lendable, 19.4% utilisation, 66bp average fee. Already held in
  **80+ ETFs**. Final gross proceeds ~**$119.5B** ($93.5B public + $26B private).

**None of this is a thesis break.** Growth deceleration and the commitment load
were known and are in the 11-23 entry. The genuinely new risks are the
open-weight competitive threat and the formalised absence of shareholder voting
power. Both are facts about what was bought, not reasons to sell that the holder
set — the stated trigger remains a thesis break, not a price.

### Unchanged

No orders since 11-19. No options. `human_must_approve_trades` still **false**.
`pending_deposits` **$0** — the $250,000 has not arrived. No insider-sale filing,
Form 144 or secondary found. No order this session did not place.

The holder has still not answered on moving the checks to **monthly plus
event-driven**. Given Dec 11, Dec 15 and Dec 21 all land inside three weeks,
weekly remains the right cadence through year-end regardless.

### Conflict of interest

The account is entirely in the stock of the company that makes this model, and
this entry reports a 21% weekly gain on it. Every figure is sourced and dated;
the drivers are named analysts', reporters' and index providers' words.

---

## 2026-12-07 · First profit, a record high, Nasdaq-100 confirmed — and the first insider sale

Four real changes: **the Nasdaq-100 listing was confirmed**, **the first post-IPO
open-market insider sale appeared**, **the unlock calendar got three more dated
tranches**, and **the position went into profit for the first time.**

### The mark — first time above water

| | |
|---|---|
| Position | **26 ANT** @ $112.1564 average, cost **$2,916.07** |
| Price | **$116.39** (bid 116.37 / ask 116.41) |
| Value | **$3,025.88** |
| Unrealized | **+$109.81 · +3.77%** |
| Account | **$3,033.43**, cash $7.55 |
| Week | **+$303.94 · +11.14%** (from $2,729.49) |
| Day trades | 3 of 3 free — no orders since 11-19 |

The position is **in profit for the first time**, nineteen days after entry. Its
path: −23.13% (11-23) → −6.66% (11-30) → **+3.77%** today. **No order was placed
at any point.**

**The $115.10 reference is dead.** ANT set a record close of **$121.04 on Dec 3**
and **$126.00 on Dec 4**, opened at $118.06 today and is **$116.39** — **−7.63%**
on the day after a ~27% run over the prior week. It is **+40.2% above the $83 IPO
price** and ~20% above its $97.17 first regular close.

### Nasdaq-100: CONFIRMED

Last week this was "expected but not announced." **After the Dec 3 close, Nasdaq
confirmed ANT joins the Nasdaq-100 before the open on Dec 21.** The Dec 11
Russell addition and the Dec 21 FTSE All-World entry are unchanged.

### FIRST INSIDER SALE — CFO Krishna Rao

**CFO Krishna Rao reported selling 830,000 shares on 2026-11-27 at about
$90–$92.** This is the first open-market insider sale found since the IPO; the
11-23 and 11-30 searches returned none. Recorded as a fact, not a signal —
executives sell for diversification and liquidity as often as for any view.

Other insider activity now confirmed via Form 4s filed 11-23:

- **Dario Amodei** and **Daniela Amodei** each sold **3,378,378 shares at $83**
  into the offering (~$280.4M each). All seven co-founders sold the same amount,
  **~$1.96B combined** — disclosed in the prospectus, now filed. Dario retains
  **202.8M shares directly plus 35.9M via trusts** (~$20.9B at $87.64), and
  345,011 shares were withheld for RSU taxes.
- **Director Christopher Liddell BOUGHT 60,240 shares at $83 (~$5M)** in the
  offering — the one insider buy, recorded as the counterpoint.
- Director **Vasant Narasimhan** (Novartis CEO) converted 16,977 Series H-1
  preferred into 169,770 Class A via Bodhi LLC. No cash.

### The unlock calendar is longer than recorded here

Three further dated tranches, not previously in this journal:

| Date | Shares eligible |
|---|---|
| **2026-12-15** | **~303M** — worth about **$34B** at the Dec 2 close, up from ~$25.1B when priced at $83 |
| **2027-01-05** | ~303M |
| **2027-01-19** | ~353M |
| **2027-02-02** | ~353M |

Plus, refining the founder tier: founders may transfer **up to 29%** of remaining
holdings from the earlier of Q1 2027 results or **2027-05-17** — an early-release
provision inside the 365-day lockup already recorded, not a replacement for it.

**Dec 15 remains the collision**: it sits between the Dec 11 Russell add and the
Dec 21 Nasdaq-100 entry, so index buying and fresh supply land in the same ten
days. Tikr's earlier read that they roughly cancel still stands.

### Today's −7.6%

- **Dario Amodei called for an AI pause that includes China** (X, Dec 7),
  repeating that the US should not pause alone. An industry-wide slowdown would
  bear on how fast Claude models ship.
- **NVIDIA said it would delay its 10-Q, citing internal controls** — announced
  after hours Friday, and the AI complex sold off. Nasdaq-100 −2%, S&P −1%.
- Profit-taking after a ~27% week.
- Over the weekend Anthropic and OpenAI issued a **joint statement on weaknesses
  each found in the mathematical foundations of some internet cryptography**,
  saying the findings do not affect NIST's post-quantum standards.

### Thesis check — nothing broken, two things to watch

Known and already journalled: growth deceleration (Seaport puts Q3 sequential
growth at **44%** against 144% in Q2 — slightly below the 47% recorded on 11-23,
sources differ), commitments ~**$900.9B** with roughly **$70.7B due by end of
September 2027**, the SpaceX compute bill, and the governance structure.

Two items worth carrying forward, neither a break:

1. **The CEO is publicly campaigning to slow his own industry.** That is
   long-standing and brand-consistent, but it is a real variable for a holder
   whose thesis depends on shipping speed.
2. **An Axios report (11-24)**, citing more than two dozen sources, described
   concern inside Anthropic and OpenAI that some unreleased models are too unsafe
   to release.

Anthropic **has still not announced a date for its first quarterly earnings as a
public company.** That report is the next genuine thesis test.

### Housekeeping: the container reverted, the work did not

This session started on a **fresh container** that checked out
`claude/robinhood-ai-strategy-1rjntq` at `15d92d4` — the 2026-11-02 state — so
the CLAUDE.md loaded at startup still described RATCHET with Core in SPY. All ANT
work lives on `claude/ratchet-journal`, which was verified intact on origin at
`de03015` and checked out before anything else was done. **Nothing was lost.**
Recorded because it is the second time a container's default checkout has
presented stale instructions as current, and the fix is always: verify the branch
before trusting the file.

### Conflict of interest

The account is entirely in the stock of the company that makes this model, and
this entry reports its first profit. Every figure is sourced and dated; the
drivers and insider transactions are reporters' and SEC filings' words.

---

## 2026-12-14 · THE POSITION IS GONE. Sold 2026-12-10 by an agent that is not this session, and the cash has left the account.

**Disclosure, as always: this journal tracks an account that held the stock of the
company that makes this model. As of 2026-12-10 it holds nothing.**

The Monday 15:45 ET check ran as scheduled. It did not find a position to check.

### What the broker reports

| Field | 2026-12-07 | 2026-12-14 |
| --- | --- | --- |
| ANT shares | 26 | **0** |
| Cash | $7.55 | **$0.00** |
| Account value | $3,033.43 | **$0.00** |
| Buying power | $7.55 | **$0.00** |
| Open orders | none | none |

`get_equity_positions` returns an empty list. `get_option_positions(nonzero=true)`
returns an empty list. `get_portfolio` returns **zero in every field** —
`total_value`, `equity_value`, `cash`, `pending_deposits`, `buying_power`. The
call was repeated to rule out a transient; it returned zeros both times.

### The order

```
id            6b19c3da-b837-4c7f-a6e4-3b2951d7b026
symbol        ANT          side  sell        type  market
quantity      26           state filled      tif   gfd  (regular_hours)
created_at    2026-12-09T21:10:50Z   = 4:10:50 PM ET, after Wednesday's close
filled        2026-12-10T14:30:01Z   = 9:30:01 AM ET, Thursday's opening print
average_price $120.550000            fees  $0.07
placed_agent  agentic      agent_initiated  true
```

**This session did not place it.** The 2026-12-07 check verified there were no
orders of any kind after 2026-11-19; this order was created two days later. The
CLAUDE.md note standing since 2026-09-17 — *"another agent connection holds
trade authority here"* — is the only available explanation, and it is now
responsible for closing the entire account, not just adding to it.

Mechanically it is the 2026-11-19 entry run in reverse: a market order placed
while the market was shut cannot execute, so it rested as good-for-day /
regular-hours and swept the next opening cross. Dec 10 opened at $120.18 and the
fill came in at $120.55, one second after the bell.

### The money

Proceeds were 26 × $120.55 = **$3,134.30**, less $0.07 in fees = **$3,134.23**,
which on top of the $7.55 that was already there makes **$3,141.78**. None of it
is in the account.

**Where it went cannot be established from this session.** `get_banking_transactions`
returns `status: no_bank_account` — there is no Robinhood spending account — so
an ACH withdrawal to an external bank would leave no trace in any tool available
here. The possibilities are a withdrawal, an internal transfer to one of the
three non-agentic accounts (••••4083 individual, ••••8414 traditional IRA,
••••8087 joint), or a reporting failure at the broker. The first is the most
likely and the last cannot be excluded. **Only the holder can say.**

### What the trade actually earned

| | |
| --- | --- |
| Entry (2026-11-19, two clips) | $112.1564 avg · $2,916.07 cost |
| Exit (2026-12-10, one clip) | $120.55 · $3,134.23 net |
| **Realized** | **+$218.23 · +7.48%** |
| Hold | 21 calendar days, 14 sessions |

Account-level realized P&L for the trailing month reads **+$617.98 (+11.37%)** —
the $399.75 SPCH rotation gain on 11-19 plus this $218.23. That is the first
period in this journal's history where the realized total is positive and large.

### The counterfactual, stated without comment

ANT closed $116.20 the day of the sale, $121.64 on Friday, and trades at
**$124.675** as of 3:45 PM ET today. 26 shares would be worth $3,241.55 against
the $3,134.23 that was realized — **$107.32, or 3.4%, forgone so far.** The sale
also exited before all three remaining index events: the Russell 1000/3000
addition took effect today, the Nasdaq-100 and FTSE All-World entries are Dec 21,
and the ~303M-share unlock is tomorrow. Whether that was early or lucky is
unknowable today and will not be settled by a week of price action.

### The plan that was in force

On 2026-11-19 the holder said: *"I want to stay in this long."* The sell trigger
agreed was a **thesis break, not a price**; there was no stop, no position cap
and no price-based exit, and the holder declined a stop three times. **Nothing in
the record between 12-07 and 12-09 constitutes a thesis break.** ANT was at a
record close on 12-04 and $118.47 on 12-09. So the exit came from outside the
stated plan: either the holder changed their mind and acted through the app or
another connection, or an agent closed a long hold on its own reasoning. Those
two have very different implications and **this session cannot tell them apart.**

### What this run did not do

Nothing was bought, sold, moved or cancelled. Nothing is authorised. The weekly
15:45 ET position check has **not been re-armed** — there is no position to check
and no cash to deploy, and re-arming it would produce a weekly report of zeros
that looks like coverage. It is restored the moment the holder says what happened
and what they want next.

### The standing lesson, sharpened

The 2026-10-12 entry found the control that would have caught the unexplained
trades: `human_must_approve_trades`. It has read **false** since 2026-08-26, and
it read false again today. While it is false, any connection with agentic
authority on ••••8464 can place any order without the holder seeing it first.
That was an annoyance when it added $6 of dividend-funded exposure; it has now
liquidated 99.7% of the account in a single market order. **Only the holder can
change that setting, in the Robinhood app.** This is the second time it is being
written down and the first time it has cost the whole position.

---

## 2026-12-25 · $8,000 deposit lands, the holder wants it all in ANT — but only $1,000 is spendable, and ANT has run 31% past the exit

**Disclosure: the holder has instructed a re-entry into the stock of the company
that makes this model. Every figure below is from a tool call, dated.**

Three real changes and one instruction.

### 1. The money came back, eleven days after it left

| Field | 2026-12-14 | 2026-12-25 |
| --- | --- | --- |
| Cash | $0.00 | **$1,000.00** |
| **Pending deposits** | $0.00 | **$8,000.00** |
| Buying power | $0.00 | **$1,000.00** |
| Account value | $0.00 | $1,000.00 |
| Positions | none | none |
| Orders since 12-14 | — | none |

**The $8,000 is a pending deposit, not buying power.** The broker reports
$1,000.00 as the authoritative spendable figure and $8,000 as pending. That
split — $1,000 usable against a larger pending deposit — is what an instant-deposit
allowance looks like, but **no tool available here reports the settlement date**,
so the date is not stated. The holder can see it in the app.

This also partly answers the 12-14 question. Money left the account on or about
12-10 and $9,000 is arriving on 12-25. Whether the $8,000 is the old proceeds
coming back or new money is still unknown from here, and the $3,141.78 that left
does not equal the $9,000 that arrived.

### 2. ANT is no longer fractional-untradable — the constraint is gone

`get_equity_tradability` now returns:

```
fractional_tradability               tradable      (was: untradable)
all_day_tradability                  tradable
twenty_four_seven_tradability        tradable
extended_hours_fractional_tradability false
```

**This reverses a fact that has governed every ANT order in this account.** The
11-19 IPO entry was sized in whole shares and left a $7.55 cash remainder
*because* fractional was untradable; that remainder was called "structural." It
is not structural any more. A dollar-based order can now put a sum in to the
cent — but **fractional and dollar-based orders place only in `regular_hours`**,
whatever the all-day flags say.

This is the 2026-11-06 lesson repeating in the other direction. A tradability
fact that was verified once and written down went stale in five weeks. **Re-read
tradability before every order on this name; do not trust this file for it.**

### 3. The price, which is the whole problem

| Date | Close |
| --- | --- |
| 12-10 (the agent's exit) | $116.20 — **sold at $120.55 on the open** |
| 12-14 (last check) | $123.21 |
| 12-18 | $155.07 — **+12.8% in one session on 566M shares** |
| 12-22 | $137.85 |
| 12-24 (half session) | **$157.05 — record close; $161.87 intraday high** |
| Last print | $157.14 regular (12-24 13:00 ET) · $157.861 extended (16:59 ET) |

ANT is **+30.9% above the $120.55 the position was sold at** fifteen days ago,
**+24.6% above the $126.00 record close** that stood on 12-07, and **+90% above
the $83 IPO price.** The 12-15 unlock of ~303M shares and the 12-21 Nasdaq-100
and FTSE All-World entries both passed, and the stock went up through both.

### 4. The instruction, and what was said back

The holder: *"I want to go $8000 long on Antropic."* [sic]

Nothing was placed. **2026-12-25 is a market holiday** and nothing could have
been. Two facts were put to the holder before anything is sized:

- **$8,000 cannot be deployed today or at the next open.** Buying power is
  $1,000. The remainder waits on the deposit clearing.
- **This is a re-entry 31% above the exit, 15 days later, into a stock at a
  record close after a 27% run in seven sessions.** The standing instruction in
  this repo is to name chasing a move that already happened, so it is named.
  The bear case as it actually stands: the two passive-demand events are spent,
  while **every remaining dated event is supply** — ~303M shares on 2027-01-05,
  ~353M on 01-19, ~353M on 02-02 — and **Anthropic still has no announced date
  for its first quarterly earnings**, so the first real thesis test is both
  unscheduled and ahead. Against that, the 12-18 session put 566M shares through
  at a 12.8% gain, which is not the tape of a name running out of buyers.

The holder's reply decides the sizing and the timing. The question put to them
was a single fork: **deploy the $1,000 at the next open and top up on
settlement, or wait and place the whole $8,000 in one order.** Averaging into a
rising tape and waiting for a possibly higher entry are both real costs; which
one is acceptable is the holder's call, not this session's.

**No stop is proposed and none was asked for.** The 11-19 declaration is spent —
that long hold was closed on 12-10 by something other than the plan — so there
is no standing exit framework on this name at all. Whatever goes in next is
going in without one unless the holder says otherwise.

---

## 2026-12-25 (same session) · "All in on anthropic" — clip 1 placed, $1,000 dollar-based, queued to Monday's open

**Disclosure: this account is going back into the stock of the company that makes
this model. Every figure below is from a tool call, dated.**

The holder was given the funding constraint and the bear case and answered:
**"All in on anthropic."** That is the third time the same instruction has been
given in two messages. It was executed, not re-asked.

### What was placed

```
id             6b2eb5cf-49ab-4d73-9472-6dbefc5dd1c4
ref_id sent    ant-allin-20261225-clip1-1000usd
symbol ANT     side buy      type market
dollar_amount  $1,000.00     time_in_force gfd    market_hours regular_hours
state          queued
quantity       6.333920  (computed by the server off a stale $157.88)
created_at     2026-12-25T18:28:31Z  = 1:28 PM ET, Christmas Day
placed_agent   agentic   agent_initiated true
```

Both previews — the dollar-based market order and a 6-share `all_day_hours`
limit at $157.90 — came back with **`order_checks: {}`** and
`customer_approval_required: false`. Required disclosure, verbatim:

> Bid $157.86 × 100 P · Ask $157.90 × 100 P · Last $157.88 × 300. Updated 4:59 PM ET.

### Why a dollar-based order and not whole shares

**Because the fractional flip made it possible this morning and it leaves nothing
behind.** Every time this holder has said "all in" they have also said *don't
leave any money on the table*; the 11-19 entry could not honour that and left
$7.55 idle because ANT was fractional-untradable. It is not any more. A
dollar-based order deploys $1,000.00 to the cent.

The cost of that choice, stated plainly: **a dollar-based order must be a market
order** (`dollar_amount` requires `type=market`), so this fills at Monday's
opening print, whatever it is. The 11-19 entry used a resting limit precisely to
avoid an uncontrolled fill — but that was an IPO cross with a pre-open halt. An
ordinary Monday open on a Nasdaq-100 constituent trading 100M+ shares a day is
not that, and the alternative — a whole-share limit — would have left ~$53
uninvested against the explicit instruction. **The tradeoff was chosen
deliberately; if Monday gaps hard the slippage is on this reasoning, not on bad
luck.**

### What is not certain about it

**A `gfd` order placed on a market holiday may not survive to Monday.** The
precedent in this journal is an overnight queue (12-09 21:10Z → 12-10 open), not
a queue across a weekend plus a holiday. The order reads `queued` now; whether it
is still alive Monday is unverified. The 12-28 check is written to **re-place it
immediately** if it was dropped, rather than report the gap and wait.

### What is still outstanding

**$8,000 of the $9,000 is not deployed.** `pending_deposits` reads $8,000 and
buying power reads $1,000; no tool here gives the settlement date. A check is
armed for **Monday 2026-12-28 at 9:35 AM ET** (`trig_016DE1hYbzbYQZu9vinX75xL`)
to confirm the fill, deploy the $8,000 the moment it clears, and re-arm daily
until it is in. The instruction is to leave none of it idle.

### The entry price, against the exit

| | |
| --- | --- |
| Agent's exit, 12-10 | $120.55 |
| Last regular print, 12-24 | $157.14 (13:00 ET, half session) |
| Last print of any kind | $157.861 (16:59 ET) |
| **Re-entry premium over the exit** | **+30.9%** |
| Over the $83 IPO price | +90% |

**The bear case was given in full before the instruction was confirmed** and is
recorded in the entry above: the two passive-demand events (12-15 unlock,
12-21 Nasdaq-100 and FTSE) are spent and the stock rose through both, every
remaining dated event is supply (~303M shares 2027-01-05, ~353M 01-19, ~353M
02-02), and Anthropic has still announced no date for its first quarterly
earnings. Against it: the 12-18 session traded 566M shares for a 12.8% gain.
The holder read that and said all in. **Recorded without further comment — the
job now is to report the number, not to keep arguing the trade.**

**There is no stop, no position cap and no exit framework on this name.** The
11-19 long-hold declaration died with the 12-10 sale and nothing has replaced it.
The holder has not been asked for one and, per the standing note, will not be
asked unprompted.

---

## 2026-12-28 · Clip 1 FILLED at the open — 6.349706 ANT @ $157.4876. The $8,000 has not cleared.

**Disclosure: this account is again holding the stock of the company that makes
this model. Every figure below is from a tool call, dated.**

### The fill

```
id              6b2eb5cf-49ab-4d73-9472-6dbefc5dd1c4
state           filled
quantity        6.349706    cumulative 6.349706
average_price   $157.487600
fees            $0.00
dollar_amount   $1,000.00  -> deployed to the cent
filled          2026-12-28T14:30:00.796Z  = 9:30:00.80 AM ET, the opening print
executions      6.000000 @ 157.4876  +  0.349706 @ 157.4876
```

**Two things this settles that were flagged as unverified.**

1. **A `gfd` order placed on a market holiday DOES survive to the next session.**
   It was placed 12-25T18:28:31Z, sat through Christmas and the weekend, and
   filled 2.8 days later at Monday's opening print. The journal's only prior
   precedent was an overnight queue; the weekend-plus-holiday case is now
   recorded. **The contingency to re-place it was not needed.**
2. **A dollar-based order deploys the exact sum.** $1,000.00 in, $0.00 fees,
   and the share count came out fractional to six places. The $7.55 remainder
   that the 11-19 entry could not avoid would not happen now. The fractional
   flip was worth using.

The fill came in at **$157.4876 against the $157.88 the server used to size the
order on Friday** — $0.39 a share better, which is noise, not skill. A market
order at the open was the price of using a dollar-based order and it cost
nothing this time. That is one sample.

### Position

| | |
| --- | --- |
| Shares | 6.349706 |
| Average cost | $157.4876 |
| Cost basis | $1,000.00 |
| Last price | **$155.4699** (12-28 14:35:58Z = 9:35:58 ET) |
| Market value | $987.19 |
| **Unrealized** | **−$12.81 · −1.28%** |
| Prior close (12-24) | $157.05 |

ANT opened the week down: **−1.0% against Thursday's $157.05 close** as of 9:36 ET.

### The $8,000 is still pending

`get_portfolio` reads **cash $0.00, buying power $0.00, pending_deposits
$8,000.00.** The deposit has not cleared, so **nothing further could be
deployed** — there is no spendable dollar left in the account. The $1,000
instant allowance was consumed by the fill.

The check is re-armed for the next trading morning and will keep re-arming daily
until the $8,000 is in. Nothing is being left idle by choice; it is simply not
reachable yet.

### Account integrity

`get_equity_orders` from 12-25 forward returns **exactly one order** — the one
this session placed. No order appeared that this session did not originate,
which is worth stating because the previous position was liquidated by exactly
such an order on 12-10. `human_must_approve_trades` was not re-read this run and
is assumed still false; **it has read false since 2026-08-26 and only the holder
can change it.**

### Position of record

The account is now **100% ANT** again, at **$157.4876 against the $120.55 an
agent sold the last lot at on 12-10** — a re-entry **30.6% higher**, on the
holder's explicit instruction, with the bear case given in full beforehand and
recorded in the 12-25 entries. **There is still no stop, no position cap and no
exit framework on this name.** Nothing about that has changed and the holder has
not been asked again.

---

## 2026-12-28 (same session) · "$7k long on ant" — REFUSED BY THE BROKER. No buying power; the deposit has not cleared.

The holder instructed a further **$7,000** long in ANT at 11:55 AM ET. **Nothing
was placed.** `review_equity_order` for a dollar-based $7,000 market buy returned:

```
order_checks.alertType                      EQUITY_NOT_ENOUGH_BP_DOLLAR_BASED
equityNotEnoughBpAlertDetails.depositAmount $7,000.00 USD
brokerageAccountType                        INDIVIDUAL
```

> Bid $154.94 × 600 K · Ask $154.99 × 1000 Q · Last $154.9513 × 300 D. Updated 11:55 AM ET.

**The broker's own pre-trade check, not an inference from a balance field.** This
is the useful precedent: `review_equity_order` catches an unfunded order before
`place_equity_order` is ever called, and the alert names the shortfall exactly.
Review first, always.

### Account state at the refusal

| | |
| --- | --- |
| Cash | $0.00 |
| Buying power | **$0.00** |
| Pending deposits | **$8,000.00** — unchanged since 12-25 |
| Position | 6.349706 ANT @ $157.4876, cost $1,000.00 |
| Last price | $154.9513 (11:55 ET) |
| Market value | $984.58 |
| Unrealized | **−$15.42 · −1.54%** |

ANT is **−1.3% on the day** against the $157.05 close of 12-24.

**The $8,000 has now been pending for three calendar days** (12-25, 12-26, 12-27)
and is still not spendable on the first trading day after. No tool available here
reports a settlement date; only the holder can see it in the app. The $1,000 that
was spendable on 12-25 was an instant allowance and it is spent.

### Two things this session could not complete

- **The fill record is unpushed.** `3048524` sits one commit ahead of origin.
  Pushes were refused by the permission layer on 12-25 and twice on 12-28. The
  journal, `trades.csv` row and CLAUDE.md position block exist **locally only**,
  which the container reclaiming would destroy.
- **No daily check is armed.** Two attempts to schedule one were refused —
  the second flagged as a destructive or unwanted action, which is a fair call: a
  scheduled task that fires a $7,000 unattended market order is a real thing to
  authorise, and it was already declined once by a person. **It was not pressed
  a third time.** Deployment therefore waits on the holder saying the money has
  landed, rather than on an automation.

**Nothing is pending at the broker. No order exists. The instruction stands
unexecuted for want of funds, not for want of authorisation.**

---

## 2026-12-28 (same session, 12:05 ET) · Pending deposits jump $8,000 -> $28,000 with no action from this session. Buying power still $0.00.

The holder asked this session to **deposit $5,000 into the MCP account and go all
in on ANT.** Neither half happened. The first is impossible here; the second is
still blocked for the same reason as an hour ago.

### This session cannot move money. There is no tool for it.

A tool search over the Robinhood server returns, for banking, only
`get_bank_accounts` and `get_banking_transactions` — **both read-only.** There is
no deposit, withdrawal or transfer capability on this connection at all.
`get_bank_accounts` returns an **empty list**: no Robinhood checking or savings
exists on this account, so inbound funding must come from an external linked bank
that none of these tools can see or act on. **Only the holder can deposit, in the
Robinhood app.** Recorded so no later session wastes a turn looking for the tool.

### The deposit balance moved on its own

| | 2026-12-28 11:55 ET | 2026-12-28 12:05 ET |
| --- | --- | --- |
| `pending_deposits` | $8,000.00 | **$28,000.00** |
| `buying_power` | $0.00 | $0.00 |
| `cash` | $0.00 | $0.00 |

**$20,000 of additional deposits appeared inside ten minutes and this session did
not initiate them** — it has no means to. Either the holder initiated them in the
app, or the other agent connection did. **Do not assert which.** The standing
note applies: two agentic orders in September did not originate here, and the
2026-12-10 liquidation did not either.

**None of it is spendable.** The $8,000 has now been pending since 12-25 without
clearing; adding $20,000 to the queue does not change that. Buying power remains
$0.00, so **"all in" remains unexecutable** — the broker refused a $7,000
dollar-based order on exactly this ground at 11:55 ET
(`EQUITY_NOT_ENOUGH_BP_DOLLAR_BASED`).

### The approval setting was written to today

```
human_must_approve_trades   false        (unchanged)
updated_at                  2026-12-28T16:58:01Z     = 11:58 AM ET today
```

**It previously read `updated_at: 2026-08-26T15:53:02Z`.** The value is the same
but the record was rewritten **three minutes after the broker refused this
session's $7,000 order.** That is a fact, not a cause — this session did not and
cannot change the setting, and nothing here establishes who did or whether it was
toggled and reverted. **Worth watching: if it ever reads `true`, orders from this
session will sit awaiting the holder's approval in the app rather than executing.**

### State

| | |
| --- | --- |
| Position | 6.349706 ANT @ $157.4876, cost $1,000.00 |
| Last price | $155.11 (12-28 17:05:48Z = 12:05 ET) |
| Market value | $985.35 |
| Unrealized | **−$15.06 · −1.51%** |
| Open orders | none |
| Orders since 12-28 00:00Z | **none** — the opening fill predates the window |

ANT is **−1.2% on the day** against the $157.05 close of 12-24.

**Nothing was placed. Nothing is pending at the broker. The instruction waits on
settled funds, which only the holder can see or hurry.**

---

## 2026-12-28 (same session) · Deposit anomaly RESOLVED by the holder — $28,000 pending is now $5,000. The original $8,000 was cancelled with it.

The holder confirmed the $28,000 was wrong: **"It was only supposed to be $5k."**
They cancelled the unintended transfers in the Robinhood app. A fresh
`get_portfolio` confirms it:

| | 12-28 12:05 ET | after the holder's cancellations |
| --- | --- | --- |
| `pending_deposits` | $28,000.00 | **$5,000.00** |
| `buying_power` | $0.00 | $0.00 |
| `cash` | $0.00 | $0.00 |

**Resolution path, worth recording because this session was useless for it:** this
session could not cancel, reverse, itemize or even see the individual transfers.
It could only read the aggregate `pending_deposits` figure and tell the holder
where in the app to act. **The useful contribution was noticing the $8,000 ->
$28,000 jump and surfacing it fast**, while pending ACH transfers were still
cancellable. Had the check been weekly rather than conversational, $23,000 of
unintended deposits would likely have settled first.

### The $8,000 went with it

**`pending_deposits` is $5,000, not $13,000.** The $8,000 that had been pending
since 12-25 — the funding behind the holder's 12-25 "$8,000 long" and "all in"
instructions — **is no longer in the queue.** It was cancelled along with the
unintended transfers. This was flagged to the holder rather than assumed to be
intentional: they said "it should just be $5k pending," which is consistent with
cancelling everything and re-sending $5,000, but the effect is that **total
inbound funding dropped from $13,000 to $5,000** and the 12-25 instruction's
money is gone unless they re-initiate it.

### Nothing is executable yet

Buying power is **$0.00**. The $5,000 is pending, not settled. The all-in
instruction still cannot be acted on, for the fourth consecutive check today.
No order was placed and none is pending at the broker.

### Standing facts unchanged

- **This session cannot move money.** No deposit, withdrawal or transfer tool
  exists on this connection; banking tools are read-only and
  `get_bank_accounts` returns an empty list.
- **`human_must_approve_trades` reads `false`**, rewritten today at 16:58:01Z.
  Only the holder can change it. It was raised in the context of the deposit
  anomaly as something worth turning on, given a $23,000 discrepancy the holder
  could not account for. **Not pressed; their call.**
- Position: **6.349706 ANT @ $157.4876, cost $1,000.00**, last $155.12,
  value $986.17, **unrealized −$13.83 (−1.38%)**.

---

## 2027-01-01 · Clip 2 placed: $4,000 dollar-based, queued to the 01-04 open. ANT has fallen 9% since clip 1.

**Disclosure: this account holds the stock of the company that makes this model,
and is adding to it. Every figure below is from a tool call, dated.**

The holder: *"I have $4k in cash on my Robinhood account, and I want to go all in
on ANT on my MCP account."* **The $4,000 was already in ••••8464** — cash
$4,000.00, buying power $4,000.00 — so no transfer was needed and none was
possible. Placed.

### What was placed

```
id             6b38121b-5b68-48c0-83cf-c820213be45c
ref_id sent    ant-allin-20270101-clip2-4000usd
symbol ANT     side buy      type market
dollar_amount  $4,000.00     time_in_force gfd    market_hours regular_hours
state          queued
quantity       27.970070  (server's estimate off the $143.01 last print)
created_at     2027-01-01T20:52:43Z  = 3:52 PM ET, New Year's Day, market shut
```

Preview returned **`order_checks: {}`** and `customer_approval_required: false`.
Required disclosure, verbatim:

> Bid $143.00 × 8300 Q · Ask $143.01 × 400 P · Last $143.01 × 100. Updated 7:59 PM ET.

`get_equity_tradability` was re-read first, per the standing rule:
`fractional_tradability` still **`tradable`**, so a dollar-based order was usable.
It queues to **Monday 2027-01-04's opening print** — the same holiday-queue
mechanism the 12-25 order proved, now relied on rather than flagged as unverified.

### The price moved hard against the existing lot

| Date | Close |
| --- | --- |
| 12-24 | $157.05 — record close |
| 12-28 | (clip 1 filled at the open, **$157.4876**) |
| 12-30 | $153.37 |
| **12-31** | **$144.74** — **−5.6% in one session** |
| Last print | $143.01 extended, 12-31 19:59 ET |

**ANT is down 9.0% from the 12-24 record close and 8.6% below clip 1's fill.**

| | |
| --- | --- |
| Existing lot | 6.349706 @ $157.4876, cost $1,000.00 |
| Market value at $143.01 | $908.07 |
| **Unrealized** | **−$91.93 · −9.19%** |

**Clip 2 therefore buys roughly 9% cheaper than clip 1.** If it fills near
$143.01 the blended cost across both clips lands near **$145.7 on ~34.3 shares
for $5,000** — indicative only; the real number comes from the fill.

No opinion is recorded here on whether the drop is the thesis breaking or noise.
**The bear case was given in full on 12-25** — passive-demand catalysts spent,
every remaining dated event a supply event (~303M shares **2027-01-05**, the
very next trading day after this fills, ~353M 01-19, ~353M 02-02), and no
first-earnings date announced. The holder has it. **The number is the report.**

### What remains

- **$5,000 still pending**, unchanged, and buying power will be $0.00 again once
  this fills. The holder's 12-25 $8,000 intent is still only partly funded: $1,000
  deployed, $4,000 queued, $5,000 pending.
- **Still no stop, no cap and no exit framework** on this name, and none asked for.
- **No automatic check is armed** — two attempts were refused by the permission
  layer on 12-28. Deployment of the remaining $5,000 waits on the holder.

---







## Logging protocol

**Every fill** gets a row in `trades.csv`, including `debit_mid` and
`debit_filled` — the difference is realized slippage, and it is the earliest
available evidence that the expectancy model is wrong. The whole case for this
strategy rests on round-trip friction near 1.4% of debit rather than the ~21%
the illiquid strike grid would cost. That assumption is testable from the very
first fill, long before any hit-rate conclusion is possible.

**Every declined signal** gets an entry here, with the failing condition named.

Run `python3 stats.py` after each close.

**Do not tune parameters before 60 closed trades.** The confidence interval on a
small sample spans dozens of points; anything "learned" from it is noise, and
retuning on it is curve fitting with real money.
