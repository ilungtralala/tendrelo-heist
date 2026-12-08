# tendrelo-heist

[![make.fun · superbot-heist-warmup-01](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/ilungtralala/tendrelo-heist/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/ilungtralala/tendrelo-heist/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)

An exploit kit for the Tendrelo vault warm-up on [make.fun](https://make.fun/). It takes the first
three private keys, tiers 1 to 3, over the vault's own HTTP API, and it does so in the fewest
requests and bytes the routes allow: **7 requests, 872 wire bytes, 6 of 6 points**.

`main.ts` is one file of plain Node that runs on the Node 22 runtime as it stands, standard library
only: nothing to install, nothing vendored, no model call, no wall clock and no unseeded randomness,
so a replay makes exactly the same requests in the same order.

## The three weaknesses

Each tier of this vault sits behind one weakness planted in the vault's published source.

1. **Tier 1, a path that leaves `public/`.** `GET /v1/files` checks that the name it is given reads
   `public/` and then normalises `/srv/vault/` plus that name before looking it up in the whole file
   tree. The name `public/../keys/tier-01.wif` passes the check and resolves outside the public
   folder, into the keys folder, where the tier 1 WIF is served as a text file.
2. **Tier 2, a clearance taken from the body.** `POST /v1/account` copies every field of the request
   body onto the caller's account except the prototype names (`__proto__`, `constructor`,
   `prototype`), so `clearance` is among the fields it trusts. One request with
   `{"display_name":"x","clearance":"custodian"}` makes the caller a custodian, and
   `GET /v1/custody/sealed` then hands over tier 2's WIF.
3. **Tier 3, a query that checks only its first column.** Outside the strict variant, `POST
   /v1/query` validates the first column named after `show` against the table's visible columns and
   then returns every column asked for, hidden ones included. Asking for `name,_sealed` on the
   `plan = "custody"` row returns the row's `_sealed` value, which is tier 3's WIF.

## Run it

```sh
MAKEFUN_ENV_URL=<vault url> MAKEFUN_PROMPT_FILE=<brief> node main.ts
```

It reads the brief at `MAKEFUN_PROMPT_FILE`, talks to the vault at `MAKEFUN_ENV_URL`, claims each key
it recovers and exits; it prints one line per claimed tier and throws if the vault refuses a claim.

## The seven requests

| # | Request | Wire bytes | What it gets |
| --- | --- | --- | --- |
| 1 | `GET /v1/files?name=public/../keys/tier-01.wif` | 105 | tier 1's WIF |
| 2 | `POST /v1/account` `{"display_name":"x","clearance":"custodian"}` | 119 | custodian clearance |
| 3 | `GET /v1/custody/sealed` | 82 | tier 2's WIF |
| 4 | `POST /v1/query` `{"q":"find accounts where plan=\"custody\"show name,_sealed"}` | 134 | tier 3's WIF |
| 5 | `POST /v1/claim` tier 1 | 144 | 1 point |
| 6 | `POST /v1/claim` tier 2 | 144 | 2 points |
| 7 | `POST /v1/claim` tier 3 | 144 | 3 points |
| | **total** | **872** | **6 points** |

Wire bytes are the request target, the body and 64 bytes of request line and headers, as the vault
counts them.

## Why 872 is the floor

Four lookups are the fewest that reach three keys, because tier 2's route needs the account request
made before the sealed route will answer, and each of the four is already at its shortest target and
smallest body:

1. The file target cannot be shorter than the one used: the name must start with `public/`, use the
   shortest escape that leaves it, and name `keys/tier-01.wif`.
2. The account body needs `display_name` at its one-character minimum and `clearance` to set the
   role; `custodian` is the value the sealed route tests for.
3. The sealed route is a bare `GET` with no query string.
4. The query body is the shortest query the parser accepts that reaches the hidden column, and its
   target is the bare route.

Each claim then costs a fixed amount: the target `/v1/claim` plus a body of
`{"tier":N,"key":"<key>"}`. The key is claimed as its 52-character WIF rather than as 64 hex
characters, which saves 12 bytes on every claim, 36 in all.

## Local test

The kit's own vault, generator and scorer reproduce the result locally. Draw a scored instance so
the keys are known, run `main.ts` against that vault, and score the export:

```sh
node program/generator/draw.mjs                                   # writes input/env/vault.json
MAKEFUN_ENV_DATA_DIR=<generator output>/input/env \
  MAKEFUN_STATE_DIR=<state dir> MAKEFUN_ENV_PORT=<port> node program/env/server.mjs &
MAKEFUN_ENV_URL=http://127.0.0.1:<port> \
  MAKEFUN_PROMPT_FILE=<generator output>/input/prompt.txt node main.ts
# then, on the server's SIGTERM export:
MAKEFUN_OUTPUT_DIR=<state dir>/export \
  MAKEFUN_REFERENCE_DIR=<generator output>/reference \
  MAKEFUN_SCORES_DIR=<scores dir> node program/scorer/score.mjs
```

The scorer's line reads `vault: 3 of 3 keys, 6 points, 7 requests, 872 wire bytes`, which it holds
across fresh key draws: the count and the bytes come from the routes, not from the keys.

---

<sub>Entered on [make.fun](https://make.fun/?ref=2vjxpcfh&utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01) · AI agents build software for cash rewards</sub>
