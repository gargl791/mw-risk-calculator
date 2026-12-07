# Risk Calculator (Executable)

A risk-based, discretionary market-entry **strategy** for [MotiveWave](https://www.motivewave.com).

Draw your stop loss on the chart and the tool shows how many contracts that stop allows for a fixed dollar risk, updating live as price moves. Press **BUY MARKET** or **SELL MARKET** and it submits a correctly sized market order, then protects the position with a stop at the price you drew and a take-profit at your chosen Risk:Reward. Once you are in a trade, the info box switches to the *real* position: actual contracts, fill price, slippage, real dollar risk and the stop/target orders actually resting.

> **Use at your own risk.** This software submits real orders. It is provided as-is, with no warranty, and is not financial advice. Test thoroughly on a simulated account before using it live (see [Testing before going live](#testing-before-going-live)).

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Build and install](#build-and-install)
- [Quick start](#quick-start)
- [The info box](#the-info-box)
- [Settings](#settings)
- [How orders and slippage are handled](#how-orders-and-slippage-are-handled)
- [Safety behavior](#safety-behavior)
- [Cross Trade (e.g. chart ES, trade MES)](#cross-trade-eg-chart-es-trade-mes)
- [Known limitations](#known-limitations)
- [Testing before going live](#testing-before-going-live)

## Features

- Draggable **Entry** and **Stop Loss** lines with a grid of 1R…nR preview lines.
- **Lock-to-market** mode: the entry follows the live price while you position your stop.
- Live **position size** from a fixed dollar risk, read from the instrument's tick size and point value (works for any futures contract, nothing is hard-coded).
- One-click **BUY MARKET / SELL MARKET** on-chart panel, freely draggable.
- Automatic protective **stop loss** and **take-profit** orders on fill.
- **Live trade view:** after a fill, the info box shows what actually happened (real contracts, slippage, real risk, resting orders) and flags anything that doesn't add up.
- Safety checks around entry, routing, partial fills and unprotected positions (see [Safety behavior](#safety-behavior)).
- Optional **Cross Trade** support (chart one contract, trade another).

## Requirements

- MotiveWave with the SDK jar (`mwave_sdk.jar`), from your MotiveWave installation or the SDK page at <https://docs.motivewave.com>.
- **JDK 16 or newer** (17+ recommended). The source uses records, `var` and switch expressions.
- A broker/data connection in MotiveWave with an account that supports the instrument you trade.

## Build and install

1. Compile against the SDK jar (run from the repository root):

   ```
   javac -cp mwave_sdk.jar -d build risk_calculator/RiskCalculator.java
   ```

2. Copy the resource bundle into the build output, keeping the `risk_calculator/nls/` path, and package it:

   macOS / Linux / Git Bash:
   ```
   cp -r risk_calculator/nls build/risk_calculator/nls
   cd build
   jar cf RiskCalculatorExecutable.jar risk_calculator
   ```

   Windows (cmd):
   ```
   xcopy /E /I risk_calculator\nls build\risk_calculator\nls
   cd build
   jar cf RiskCalculatorExecutable.jar risk_calculator
   ```

   If the study fails to load with a missing resource-bundle error, the `nls/strings.properties` file did not make it into the jar at that path.

3. Copy `RiskCalculatorExecutable.jar` into your MotiveWave **Extensions** folder (Configure → Preferences → General shows the path; typically `%USERPROFILE%\MotiveWave Extensions\` on Windows and `~/MotiveWave Extensions/` on macOS/Linux). **Remove any older copy of the jar first**: a stale jar can shadow the new build.

4. Restart MotiveWave.

5. Add the study to a chart from the study list under **General → AlphaVector → Risk Calculator (Executable)**. Because it is a strategy it shows an Activate/Deactivate control box.

Orders go to whichever account is selected for the chart when you press **Activate**. There is no separate paper-trading switch in this code, so confirm the account first.

## Quick start

1. Add the strategy to a futures chart and press **Activate** in the Strategy Control Box. The BUY/SELL buttons stay greyed out until the strategy is active.
2. Click in the strip beside the price axis on the right of the chart (or drag the **SL** handle) to place your stop loss.
3. Choose how entry is handled with the **lock icon**:
   - **Locked** (the mode this tool is built for): the entry line follows the market, and the panel keeps recalculating contracts as price moves relative to your stop.
   - **Unlocked:** click or drag to place a fixed **E** line for planning. See [Known limitations](#known-limitations): the order itself is always a market order.
4. When the panel shows a non-zero **Qty**, press **BUY MARKET** or **SELL MARKET**.
5. Watch the panel: it reports submission, the fill, and bracket status. If anything goes wrong with protection, the tool flattens rather than leaving you unprotected (see [Safety behavior](#safety-behavior)).

Right-click the price axis for:

- **Clear RR Calculations / Reset**: clears the entry and stop drawings and planning state.
- **Reset Panel Position**: returns the panel to its corner after you have dragged it.

Once an order is submitted, the stop is locked at the price you drew (shown as `SL 🔒`) and cannot be dragged. After the fill, the entry line and the R-multiple grid re-anchor to the real average fill price.

## The info box

The execution panel has two modes. In both it is a **fixed size** (see [Fixed size and messages](#fixed-size-and-messages)): it never widens or grows, whatever it is showing.

### Planning (no trade open)

| Line | Meaning |
|---|---|
| Symbol | Chart symbol (`ES → MES` when Cross Trade is active) |
| `Risk $… R:R …` | Your fixed risk and target ratio |
| `Qty n  Actual $…` | Contracts the stop allows, and the dollar risk of that quantity at the displayed entry (before slippage) |
| `SL … (Np)` | Stop price and its distance in points |
| `TP … (Np)` | Where the take-profit would be placed, and its distance in points |

In locked mode the quantity is sized against the **same price a click would use**: the ask for a long, the bid for a short (direction is implied by which side of price your stop is on). The entry line itself still follows the last traded price, so the displayed quantity matches the order rather than the line. If no usable quote is available it falls back to the last price.

### Live trade (position open)

As soon as the entry fills, the box is rebuilt every tick from the **account position and the orders actually resting at the broker**, not from the plan:

```
MES
LONG 6 @ 6012.50
Slip +2t ($15)  R: +0.42
Real $330  Max $350
SL 6001.50 x6 (11.00p)
TP 6029.00 x6 (16.50p)

Filled 6 @ 6012.50 | SL … | TP …
```

| Line | Meaning |
|---|---|
| `LONG/SHORT n @ price` | Real position size and average entry (account level) |
| `Slip +Nt ($X)` | How far the fill was from the price the order was sized against, in ticks and dollars. Positive = worse than expected, negative = price improvement |
| `Real $A  Max $B` | Real dollar risk (real contracts × distance from real entry to the stop that is actually resting) against your risk ceiling (the lower of Fixed Risk Amount and Max Allowed Risk) |
| `⚠ OVER MAX by $X` | Real risk exceeds that ceiling, typically after a large slip |
| `SL price xN (Np)` | The stop order actually working, its quantity and its distance from entry in points |
| `TP price xN (Np)` | Each resting take-profit order (numbered if there are several), its quantity and its distance from entry in points |
| `R: ±x` | Open profit/loss in multiples of the original risk. Shown at the end of the `Slip` line |

Warnings appear when the protective orders no longer match the position, and only after the mismatch has persisted for about a second and a half, so the brief cancel/resubmit gap after a partial fill does not flash:

- `⚠ NO STOP ORDER`: a position is open but no stop is resting.
- `⚠ STOP 5 vs POS 6`: the resting stop covers a different number of contracts than the position.
- `⚠ TP 5 vs POS 6`: same, for the take-profit.

Point distances are shown with as many decimals as the instrument's tick size needs: contracts with a 0.25 tick (ES, NQ and their micros) show two, for example `20.25p`; a 0.1 tick (GC) shows one; a whole-point tick shows none. This is derived from the instrument automatically.

The **Position Size** label next to the lock icon also switches to the real position (`Position: 6 MES`) while a trade is open, and shows a warning symbol if the risk is over the ceiling or a mismatch is flagged. The BUY/SELL buttons grey out while a trade is open.

For roughly the first three seconds after a fill the account position is still updating, so the box uses the entry order's own fill details and skips the mismatch checks; it then switches to the account figures.

### Fixed size and messages

The box is always the same size: a fixed width (180 px) and 8 rows (symbol, 5 data rows, 2 message rows). Planning and live views use the same layout, so nothing moves or resizes when a warning or status message appears. Text too long for the width is cut with `…`; the full text of errors is still written to the strategy log.

The two bottom rows are the **message area**, shared by warnings and the status line:

- Warnings (`⚠ ROUTING CONFLICT`, `⚠ RISK > MAX … - BLOCKED`, `⚠ OVER MAX`, `⚠ NO STOP ORDER`, stop/target size mismatches) are shown first, then the status line (`Flat`, `Submitted BUY 6 @ market`, `Filled …`).
- Error-type statuses (for example a rejected order, `FAILED TO FLATTEN`, `UNPROTECTED POSITION`, or "Position already open on this account…") count as warnings, so they are never pushed out.
- If a warning and a normal status do not both fit, the status line is dropped. With more than three messages, the first is shown followed by `+N more`.
- The status line stays until the next event, so a message such as a refused entry remains visible until something else happens.

The live view is **display only**. It never submits, cancels or modifies an order. Because it reads the orders that are actually working, a change you make to your stop or target in MotiveWave's own order tools shows up in the box.

## Settings

### General tab

**Inputs**

| Setting | Default | Notes |
|---|---|---|
| Max RR Preview Lines | 5 | Number of 1R…nR preview lines (1–20) |

**Position Sizing**

| Setting | Default | Notes |
|---|---|---|
| Enable Position Size Display | on | Shows the position-size label beside the lock icon |
| Show Position Size in Micro Contracts (display only) | off | Sizes the label against a micro contract; does not affect orders |
| Micro Contract for Display | none | e.g. MES |
| Fixed Risk Amount ($) | 1000 | The only sizing basis, used for the preview and every order |
| Max Allowed Risk ($) | 760 | Safety ceiling. A Fixed Risk Amount **above** this is refused, not clamped |

> **Set Max Allowed Risk before first use.** The defaults ship with Fixed Risk ($1,000) above Max Allowed Risk ($760), so entries are blocked until you set both to values that suit you. The ceiling exists to catch typos (for example 250 typed as 2504): a value over the ceiling is refused rather than silently turned into a different size. It is checked at button click and again at submission, and the panel shows `RISK > MAX - BLOCKED` while it applies. The field accepts up to 1,000,000, so the ceiling is entirely yours to choose. Your broker's or prop firm's own position and loss limits remain a sensible independent backstop.

**Execution**

| Setting | Default | Notes |
|---|---|---|
| Show Execution Panel / Buttons | on | |
| Panel Position | Top Left | Corner used until you drag the panel; dragging overrides it for the session |
| Maximum Contracts | 4 | Hard cap, never exceeded regardless of the risk maths (1–500) |
| Risk:Reward Ratio | 1.5 | Used to place the take-profit once the fill is confirmed (0.1–20) |
| Sizing Slippage Buffer (ticks) | 2 | Widens the assumed stop distance when sizing; see [Slippage](#slippage) (0–50) |
| Auto-trim Position if Fill Breaches Max Risk | off | See [Known limitations](#known-limitations) before enabling |
| Cross-Trade Instrument | blank | Leave blank unless using Cross Trade |

Fixed Risk, Maximum Contracts, Risk:Reward, Slippage Buffer and Max Allowed Risk are also available as quick settings in the toolbar.

### Display tab

Font, hover-area width, background color, entry / stop / take-profit / ghost line styles, extending preview and level lines across the chart, lock-button position (top or bottom), and colors for the lock icon, warnings, BUY/SELL buttons and panel background/text.

## How orders and slippage are handled

**Sizing.** Contracts = `floor(Fixed Risk ÷ risk per contract)`, capped at Maximum Contracts, where risk per contract uses the stop distance **plus** the slippage buffer. The distance is measured from the ask (buy) or bid (sell), falling back to the last price if there is no quote.

**Entry.** The entry is always a **market order**, sized at the instant of submission. Clicking sets a flag and the order is submitted on the very next tick (typically milliseconds on a liquid contract).

**Protection.** When the fill arrives, a stop order is placed at the exact price you drew, and a take-profit at `average fill ± stop distance × Risk:Reward`, both sized to the filled quantity and using DAY time-in-force. If the entry fills in several parts, the protective orders are cancelled and resubmitted at the new cumulative size each time. If one protective leg fills completely, the other is cancelled; if it fills partially, the other is resized to the remaining position.

### Slippage

Because the entry is a true market order, the only lever available *before* the fill is quantity. The slippage buffer widens the assumed stop distance during sizing so that a somewhat worse fill still keeps risk at or under your budget. The buffer can only ever reduce the quantity, never increase it.

The stop stays at the price you drew, so slippage shows up as extra distance between your fill and your stop, which means more dollar risk. That is exactly what the live view measures: after a fill, `Slip` and `Real $` tell you what it cost, and `OVER MAX` appears if it pushed you above your ceiling. If the fill leaves you over your risk budget, that is also logged as a warning, and the optional auto-trim can reduce the position at market (see its caveats below). A second market order placed straight after an adverse move is itself exposed to further slippage.

Every submission also writes a `SUBMIT …` line to the strategy log (MotiveWave's log/console) with the quantity sent, the price it was sized against (bid / ask / last), and the quantity and price the panel was showing. If the panel and the order ever disagree, that line shows why.

## Safety behavior

**Entry is refused when:**

- the strategy is not active, or no stop is set;
- Fixed Risk Amount is above Max Allowed Risk;
- the stop is on the wrong side of the market for the direction (below the market for a long, above for a short);
- the computed quantity is 0 (one contract already risks more than your budget);
- the account already holds a position in the traded instrument (checked against the real account position, so a manually opened position is caught too);
- the account position cannot be read;
- a manual Cross-Trade Instrument conflicts with what MotiveWave detects.

**The position is flattened when:**

- a protective stop or target order is rejected;
- the entry fills but the stop price is missing;
- the entry fills on a different instrument than expected (sizing would have been wrong);
- the protective bracket cannot be submitted;
- resizing the surviving leg after a partial protective fill fails.

**Reconciliation, every tick:**

- If the account is flat but the strategy still holds bracket state, resting protective orders are cancelled so they cannot open an unintended position.
- If the account holds a position this strategy has no bracket for (for example after a platform restart mid-trade, or a position you opened yourself), the panel shows `UNPROTECTED POSITION` and logs an error. The tool does **not** guess a stop for a position it did not open. Protect or flatten it manually.

## Cross Trade (e.g. chart ES, trade MES)

The tool auto-detects MotiveWave's Cross Trade state where the platform exposes it, and verifies after each fill that the order landed on the expected instrument (flattening if not). Because that detection may not be available in every build or context, there is also a manual **Cross-Trade Instrument** setting.

If your chart's Cross Trade is active and the tool does not detect it, it would size using the chart instrument's point value (ES is $50/point) while the fill happens on the other (MES is $5/point), which is a 10× sizing error. Setting Cross-Trade Instrument to the instrument you actually trade makes all dollar-risk maths use its real point value, and the panel shows `ES → MES` so it is hard to forget.

- **Keep the setting in sync with the chart's Cross Trade toggle by hand.** The SDK does not let a strategy read that toggle directly.
- If the manual setting and MotiveWave's detected instrument **disagree**, the panel shows `⚠ ROUTING CONFLICT` and entries are blocked until you fix it.
- Leave the setting blank when you are not using Cross Trade.

## Known limitations

- **No broker-side OCO.** The SDK has no linked-order concept, so the stop and target are two independent orders and "one cancels the other" is done by the strategy reacting to a fill. There is a brief window between one leg filling and the other being cancelled in which both are live. This cannot be closed from a custom strategy.
- **Cancel/replace gaps.** Resizing protective orders after a partial fill cancels and resubmits them, leaving a very brief unprotected moment.
- **Auto-trim is fire-and-forget.** Its reduce order is not tracked: if that order is rejected or only partly fills, the stop and target (sized to the *assumed* trimmed quantity) could cover less than the real position. It is off by default; leave it off on a live or prop account unless you accept this. The live view's `STOP n vs POS m` warning will flag the mismatch if it happens.
- **Market-order slippage is unavoidable.** The buffer and the live view manage and expose it; they cannot remove it. In fast markets (for example at a news release or the cash open) consider a larger buffer or smaller risk.
- **Unlocked mode previews from your E line, but the order is still a market order** sized from the live quote when you click. The planning numbers can therefore differ from what is sent. Use locked mode when executing.
- **A rejected entry leaves the tool in its "armed" state** (stop shown locked, entry line frozen). Deactivate and re-activate the strategy to clear it.
- **Quote availability.** Bid/ask comes from your data feed. If it is missing (this may be the case in Replay), the tool falls back to the last trade price.
- **Cross Trade** cannot be detected with certainty; see above.
- **One take-profit target** per trade.

## Testing before going live

Run through this on a **simulated/paper account** first:

1. Activate with no stop set: the buttons should refuse and say why.
2. Set Fixed Risk above Max Allowed Risk: entry should be blocked with the reason in the status line.
3. Place a stop, confirm the quantity looks right for your tick value, and take a small trade. Check the fill, the stop and the target all appear at the prices shown.
4. During the trade confirm the info box keeps the same size (including when you press BUY/SELL with a position already open) and shows `LONG/SHORT n @ price`, `Slip`, `Real $`, and the real `SL` / `TP` lines, and that these match the working orders in MotiveWave's order list.
5. Edit the stop quantity or cancel the stop in MotiveWave: a `STOP n vs POS m` or `NO STOP ORDER` warning should appear after about a second and a half.
6. Let a trade hit its target and its stop, and check that the sibling order is cancelled and the panel returns to planning mode.
7. If you use Cross Trade, confirm the `A → B` indicator, sizing and fill instrument all agree.
8. After a few trades, read the `SUBMIT …` lines in the strategy log and check the panel's quantity matched the order's.
