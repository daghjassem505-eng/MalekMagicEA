# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

> **Status — repository is empty / bootstrap phase.**
> As of the last update to this file, `MalekMagicEA` contains **no source code,
> commits, or build configuration** — only this document. The sections below are
> a *scaffold* describing the intended project and the conventions to apply as
> code is added. Treat anything not yet backed by a real file as an assumption,
> and update this file the moment the actual structure exists.

## What this project is

The repository name `MalekMagicEA` and the `EA` suffix strongly suggest a
**MetaTrader Expert Advisor** — an automated trading program ("EA" = Expert
Advisor) written in **MQL4** or **MQL5** for the MetaTrader 4/5 platforms.

This is an **inference from the name only** and has not been confirmed by any
file in the repo. Before building out documentation or code, confirm the actual
intent with the maintainer:

- Is this an MQL4 or MQL5 Expert Advisor? (Different file extensions and APIs.)
- Or is it a different kind of project (e.g. a Python/JS trading bot, a research
  repo, etc.)?

Once confirmed, replace this section with the real description.

## Current structure

```
.
├── .git/
└── CLAUDE.md        <- you are here
```

There is nothing else to document yet.

## Conventions to apply when code is added

These are sensible defaults for a MetaTrader EA project. Adjust to match reality
once code exists.

### If this is an MQL4 / MQL5 project

- **File layout** mirrors the MetaTrader `MQL4/` or `MQL5/` data folder:
  - `Experts/` — the EA entry point(s) (`*.mq4` / `*.mq5`).
  - `Include/` — shared headers (`*.mqh`): indicators, money management, trade
    helpers.
  - `Indicators/` — custom indicators, if any.
  - `Scripts/` — one-shot utility scripts.
  - `Files/` — runtime data files read/written by the EA.
- **Entry points (MQL standard event handlers):**
  - `OnInit()` — setup, input validation, indicator handles.
  - `OnTick()` — core trading logic, runs on every price tick.
  - `OnDeinit()` — cleanup, release handles.
  - `OnTimer()` / `OnTrade()` / `OnChartEvent()` — only if used.
- **Inputs** are declared with `input` (MQL5) / `extern` (MQL4) at the top of the
  EA so they appear in the Strategy Tester and the EA properties dialog. Keep
  them grouped and commented.
- **Magic number:** every order/position should be tagged with a unique
  `MagicNumber` input so this EA only manages its own trades.
- **Risk & money management** logic should live in a dedicated include
  (`Include/MoneyManagement.mqh`) rather than inline in `OnTick()`.

### Build, test, and run

MQL code is **compiled inside MetaEditor** (the IDE bundled with MetaTrader);
there is typically no CLI build in the repo. Document the real process here once
known. Expected workflow:

1. Open the `.mq5` / `.mq4` file in **MetaEditor** and press **F7** to compile to
   an `.ex5` / `.ex4` binary.
2. Test in the **MetaTrader Strategy Tester** (backtesting / optimization)
   against historical data before any live use.
3. **Never** attach an unverified EA to a live trading account.

> Compiled binaries (`*.ex4`, `*.ex5`) are build artifacts — prefer keeping them
> out of version control via `.gitignore` and committing only source.

### Git workflow

- Active development branch for this work: `claude/claude-md-docs-wc02on`.
- Make focused commits with clear, descriptive messages.
- Do **not** open a pull request unless explicitly requested.
- Trading strategies are sensitive: never commit broker credentials, account
  numbers, API keys, or license tokens. Add them to `.gitignore` and use the
  platform's secure storage.

### Safety notes for AI assistants

- This is **financial / trading software**. Bugs can cause real monetary loss.
  Be conservative: validate inputs, guard against division-by-zero on lot sizing,
  check `OrderSend` / trade return codes, and never assume an order succeeded.
- Do not invent broker-specific behavior — confirm symbol properties
  (`SYMBOL_VOLUME_MIN`, `SYMBOL_TRADE_TICK_SIZE`, etc.) at runtime.
- When unsure about strategy intent, ask rather than guess.

## Maintaining this file

Regenerate / expand this document as soon as real code lands:

1. Replace **What this project is** with the confirmed description.
2. Replace **Current structure** with the actual tree.
3. Fill **Build, test, and run** with the verified commands/steps.
4. Remove the bootstrap banner at the top once the repo has real content.
