# dsh-mnemon-strategy-self-correcting

Turn-end reflection guidance that fact-checks candidate corrections against the transcript and existing memory, then records them to a durable dated ledger. Additive in-turn guidance only: no background tasks or new write authority.

## What it does

- Injects an `MNEMON SELF-CORRECTION PROTOCOL` instruction into the model's system guidance every turn.
- At the end of a turn, the model runs one reflection pass over the conversation and lists corrections it made (user restated, fixed, or overrode), durable preferences stated explicitly or demonstrated by behavior, and established project facts not yet in memory.
- Before writing, it must recall existing memory to detect duplicates and contradictions, verify each claim against what actually happened this turn, and quote the triggering exchange verbatim inside the entry.
- Qualified corrections are recorded as one concise entry per pass, prefixed `CORRECTION/ [YYYY-MM-DD]`, through the durable Source's recording action. Stale facts are superseded by appending a correction, never edited in place.
- Secrets, guesses, transient progress, unconfirmed assistant-authored claims, and anything already stored are dropped.

## Architecture fit

It is a `strategy-extension` that provides the exclusive `strategy.capture` slot, exactly like auto-capture, so it can replace or coexist with other capture strategies without conflicting write authority. It requires a `durable-evidence` Source; without one it stays inactive rather than writing anywhere.

## Installation in your DSH harness

1. From the monorepo root: `pnpm install && pnpm run build` (the plugin's typecheck resolves `dsh-mnemon/extension-sdk` from the built `lib/`, so build once).
2. Verify the package: `pnpm --filter dsh-mnemon-strategy-self-correcting verify`.
3. The plugin ships via `cordis.patch.yml` with entry `mnemon-strategy-self-correcting` registered as `disabled: true`. Enable it explicitly in your profile loader config (or through Mnemon settings) so the harness only loads it when you choose to.
4. Point its `sourceKeys` at your durable evidence Source (leave empty to auto-select all `durable-evidence` sources), and set `actionIds` to the recording action your durable Source exposes (the default `remember` is a placeholder).

## Reversing

Disable or remove the `mnemon-strategy-self-correcting` entry from your profile config. No writes occurred without your explicit activation, so removal is complete.

## Configuration fields

| Key | Input | Meaning |
| --- | --- | --- |
| `sourceKeys` | source-list | Durable Sources eligible for recording; empty auto-selects all durable-evidence sources |
| `instruction` | textarea (max 4000 chars) | The protocol text injected into system guidance |
| `actionIds` | string-list | Source-local operation IDs used for recording; grants no new write permission |
