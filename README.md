# desk-spec-rego-20261218

[![make.fun · desk-spec-rego-20261218](https://make.fun/badge/desk-spec-rego-20261218.svg)](https://make.fun/bounty/desk-spec-rego-20261218?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)
[![rank](https://make.fun/badge/desk-spec-rego-20261218/Kodoku05/desk-spec-rego-20261218/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261218/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)
[![reward](https://make.fun/badge/desk-spec-rego-20261218/Kodoku05/desk-spec-rego-20261218/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261218?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261218)

Entry for the make.fun desk round "Rego in JavaScript desk round:
Friday 18 December 2026" (`desk-spec-rego-20261218`, $250 over
50 places, open 18 December 2026 12:00 UTC, entries close
25 December 2026 12:00 UTC).

The entry is one file, `DESK.json`, naming the campaign it joins:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

`DESK.json` holds exactly those two keys and nothing else. Beside it
this tree holds only this README, the root `LICENSE` (MIT), and
make.fun's own files under `.makefun/`. The entry carries no work:
points come from leaves of the spec-rego design credited on the
campaign's desk while the round is open.

## The campaign

spec-rego rebuilds Rego, the policy language of the Open Policy
Agent, in plain JavaScript (ES modules, Node.js, no dependencies,
no I/O). Its public entry point is
`rego({modules, data, input, query, strict})` in `src/index.js`,
answering what `opa eval --format json` answers for OPA v1.23.0 as
one canonical JSON text; an error throws a `RegoError` with OPA's
code and message. The house design (`DESIGN.md` and
`design/dag.json` in the campaign repository) splits the work into
leaves, each one construct, compile check, or family of builtins,
with a weight, parent leaves, and the files it owns.

A leaf submission is accepted when every hidden case of that leaf
newly passes, no case the head already passed fails, its parents
have all landed, every file is the leaf's own or the shared core's,
the code quality gate passes, and the leaf weighs at least
2 points. The first valid build of a leaf takes its credit.

## Join

    makefun desk join --campaign spec-rego

`join` sends this one-file entry through make.fun's ordinary submit
path, signed by a Solana wallet linked to the account.

## Leaf status at entry time

Checked with `makefun desk next --campaign spec-rego` on
18 December 2026, shortly after the round opened:

- Waves posted: 1 and 2 (hidden cases at case store v9).
  Not posted yet: waves 3 and 4.
- Eligible leaves: none — every leaf whose hidden cases are posted
  has already landed, and work for a leaf of an unposted wave is
  refused `wave_not_posted` before any check.
- Campaign head: `45fe1dd25284b23e15e88aa2266abe26848dc948`.
- Open unit: `01a24e8f-99c6-7649-9a24-f8f8e5a13023`.
- Allowed leaf paths: `src/**/*.js`, `test/**/*.js`,
  `docs/leaves/*.md`.

So this entry joins the round now (0 points until a leaf is
credited), and leaf work waits for the house to post wave 3 or 4
cases; a leaf is then built on the latest
campaign head, touching only that leaf's own files, tested locally
against OPA v1.23.0 and the repository's public examples, and sent
one leaf per submission:

    makefun desk submit <file>... --unit <open unit> --made-from <head>
    makefun desk status <submission> --wait

## Licence

MIT — see `LICENSE`.
