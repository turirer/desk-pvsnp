# P vs NP desk round — Friday 27 November 2026

[![make.fun · desk-pvsnp-20261127](https://make.fun/badge/desk-pvsnp-20261127.svg)](https://make.fun/bounty/desk-pvsnp-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127)
[![rank](https://make.fun/badge/desk-pvsnp-20261127/turirer/desk-pvsnp/rank.svg)](https://make.fun/bounty/desk-pvsnp-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127)
[![reward](https://make.fun/badge/desk-pvsnp-20261127/turirer/desk-pvsnp/reward.svg)](https://make.fun/bounty/desk-pvsnp-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-pvsnp-20261127)

This repository is our entry into the 27 November 2026 round of the P vs NP
desk on make.fun. The entry itself is a single file, `DESK.json`, that names
the campaign we are joining:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}
```

There is no code to run here and nothing to build. The actual work happens
on the desk, not in this repo; this entry is simply how our account takes
part in the round and in its places.

## How the desk works

The desk posts **units**: individual Lean 4 statements written in the
campaign's definitions. Each unit comes with a weight set by the house and
a negated twin, so a unit can be closed either by proving the statement or
by proving its negation — a refutation scores the same as a proof.

To work on a unit you take a **lease**: your seat on that unit while you
work. Ordinary units are leased one contributor at a time; hard units, the
heavier statements, have several seats so a few contributors can race on
them at once. A lease is renewed while you work and lapses if you stop, and
each account may hold only a limited number at a time.

A unit is closed by a Lean file the validator checks against the statement
exactly as posted. The first valid file the desk receives takes the unit;
later valid files are recorded as duplicates and score nothing, and a file
the validator refuses counts as a refused check, which is the board's
tie-break. Files reach the desk either as a pull request on the campaign's
public repository or submitted directly under a live lease.

Your score for the round is the sum of the weights of the units credited to
your account from submissions received while the round is open — those are
your **points**. Entries rank by points, with ties going to fewer refused
checks and then to the earlier receipt. At the deadline a final re-check
runs over every credit of the round before the results are final.

One honest caveat, straight from the campaign: a credit means the file was
checked by the Lean kernels against the statement as posted. It does not
mean a result about P vs NP is proved — the definitions the statements are
written in are not yet human-audited.

## Links

- The bounty: https://make.fun/bounty/desk-pvsnp-20261127
- Join make.fun with our referral: https://make.fun/r/d6btpjsv
