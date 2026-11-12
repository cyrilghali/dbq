---
name: verify
description: >
  Proves a change to dbq (a bash CLI that runs SQL against Postgres sources named in a TOML
  file) works before it is called done: syntax and shellcheck gates, the ./dbq-test self-check
  against the local Postgres, then driving the CLI like a user through a scratch config
  (listing, prefix resolution, the read-only guard, timeouts, the output cap, history). Use when
  finishing a change in this repo, before a commit or PR, or when asked "does this work",
  "verify this", "which test covers X", or "how do I run dbq".
---

# Verify a dbq change

Run the steps in order and stop at the first failure. Report each check you ran and its result. Report a check you could not run as not run, with the reason. The feature map at the end says which test and which manual check cover each part of `dbq`.

## Which commands ran when this skill was written?

Every command below ran on 2026-10-17 on macOS, with Postgres 18.3 in Docker on `localhost:5432`, and gave the output quoted here. Nothing was built or installed: `dbq` is a single bash script with no build step.

## 0. What must exist first?

- **psql.** `command -v psql` prints a path. Homebrew's `libpq` puts it at `/opt/homebrew/opt/libpq/bin/psql`.
- **Local Postgres.** `pg_isready -h localhost -p 5432` prints `accepting connections`. The suite logs in as `postgres` / `postgrespassword` to a database named `main` (hard-coded at the top of `dbq-test`). Check with:
  ```
  PGPASSWORD=postgrespassword psql -h localhost -U postgres -d main -c 'select 1'
  ```
  If either check fails, stop and tell the user. Do not create roles or databases on your own.
- **Tailscale, for non-local sources only.** `tailscale status --json` must report `BackendState` `Running`. Without it, any source not named `local-*` fails by design, so step 3's remote-style checks cannot run.
- **Never touch the real config or history.** Always set `DBQ_CONFIG` and `XDG_STATE_HOME` to a scratch directory. The real config is `~/.claude/dbq.conf` and the real history is `~/.local/state/dbq/history.jsonl`.

## 1. Do the scripts parse and lint clean?

```
bash -n dbq && bash -n dbq-test && echo syntax-ok     # prints syntax-ok
shellcheck -S error dbq dbq-test; echo $?             # prints 0
shellcheck -S warning dbq dbq-test                    # exits 1 at baseline
```

At `-S warning` the baseline has exactly one warning: SC2174 on the `mkdir -p -m 700` in `record_history`. Any other warning is new and came from your change. The default `shellcheck` level also prints about 30 `SC2015` info notes on the `a && ok || no` pattern in `dbq-test`. They are expected; ignore them.

## 2. Does the self-check pass?

```
./dbq-test; echo "exit=$?"
```

A passing run ends with `41 passed, 0 failed` and `exit=0`, in about 25 seconds. The suite writes its own scratch config and history in a `mktemp` directory and deletes it on exit. It queries only `local-*` sources, plus three parallel `pg_sleep(2)` calls for the concurrency check.

When you add behavior, add a `want …` / `ok …` line in the matching section of `dbq-test`. The sections are argument handling, local queries, json, caps and timeouts, history and secrets. Then make sure the new line fails without your change.

## 3. Does it work when driven like a user?

The suite never runs a non-local source, so the read-only guard, the default 60 s timeout and the tailnet check are only proven here. This harness points "remote" sources at localhost. It sets `TAILNET` to the tailnet you are on now, so `dbq` passes the tailnet check without switching anything.

```
W="$(mktemp -d /tmp/dbq-verify.XXXXXX)"
printf '[[sources]]\nid = "local-main"\ndsn = "postgresql://postgres:postgrespassword@localhost:5432/main"\n\n[[sources]]\nid = "remote-main"\ndsn = "postgresql://postgres:postgrespassword@localhost:5432/main"\n\n[[sources]]\nid = "remote-other"\ndsn = "postgresql://postgres:postgrespassword@localhost:5432/main"\n' >"$W/sources.toml"
TN="$(tailscale status --json | python3 -c 'import json,sys; print((json.load(sys.stdin).get("CurrentTailnet") or {}).get("Name",""))')"
printf 'TEMPLATE="%s"\nPSQL="%s"\nTAILNET="%s"\nKC_SERVICE="dbq-verify"\n' "$W/sources.toml" "$(command -v psql)" "$TN" >"$W/config"
export DBQ_CONFIG="$W/config" XDG_STATE_HOME="$W/state"
```

Never set `TAILNET` to a tailnet other than the current one. If it differs, `dbq` runs `tailscale switch` and moves the whole machine to that tailnet.

| Command | What a working dbq prints |
|---|---|
| `./dbq --sources` | the three ids, one per line, exit 0 |
| `./dbq loc 'select 1 as n'` | a one-row table, exit 0 (a unique prefix resolves) |
| `./dbq remote 'select 1'` | `source 'remote' is ambiguous: remote-main remote-other`, exit 1 |
| `./dbq remote-main 'create temp table t(x int)'` | `cannot execute CREATE TABLE in a read-only transaction`, exit 1 |
| `./dbq remote-main 'show default_transaction_read_only'` | `on` |
| `./dbq remote-m 'show statement_timeout'` | `1min` (the default) |
| `./dbq --timeout 5 remote-main 'show statement_timeout'` | `5s` |
| `./dbq local-main 'select * from no_such_tabel' \| cat` | the psql error, then `dbq: no table "no_such_tabel" in local-main; closest: …`, exit 1 |
| `./dbq --history --limit 3` | the last three queries, newest first, with source, rows, duration and exit |
| `./dbq --history --json --limit 1` | one raw JSON line with the keys `ts source sql rows duration_ms exit truncated wait_ms` |

Then check the files: `$W/state/dbq/history.jsonl` must have mode `-rw-------`. Clean up with `rm -rf "$W"`.

Two more checks need no harness:

- `env -u DBQ_CONFIG HOME="$(mktemp -d)" ./dbq --sources` prints `config file not found: …/.claude/dbq.conf`. This proves the default config path.
- A DSN with a `${DBQ_VERIFY_NOPE}` placeholder exits 1 with `keychain item 'nope' missing`, followed by the `security add-generic-password` command that adds it. Never add keychain items to test the success path.

### Why can't I check a `*-write` source by hand?

The author's machine has a shell hook that asks for approval on any command that contains `dbq` and a word ending in `-write`, even when the source points at localhost. A non-interactive session cannot answer, so the command is denied. Your machine may have the same kind of hook. Do not get around it by building the name at run time. `dbq-test` covers `*-write` name resolution from inside the script file, where the hook does not look. If a change touches the write path, ask the user to approve one manual run.

## Which check proves each feature?

| Feature | Code (`dbq`) | Proven by |
|---|---|---|
| Config file, required keys, `DBQ_CONFIG` override | `# ── config` block, default `~/.claude/dbq.conf` | suite: `missing config errors…`, `DBQ_CONFIG is honoured`; step 3 default-path check |
| Flags before or after the source, number validation | `take_flags`, the `for n in "$TIMEOUT" "$MAX_BYTES"` loop | suite: argument-handling section |
| Source by exact name or unique prefix; `*-write` by full name only; literal match | `WANT="$1"` resolution loop | suite: `ambiguous prefix…`, `source matched literally`, `write source needs its full name`; step 3 rows 2 and 3 |
| Tailnet check and switch for non-local sources | `# ── tailnet` block | step 3 passes it on the current tailnet; switching itself is not tested |
| Keychain placeholders → `PG*` env vars, password never in argv | `# ── connection` block | suite: `password absent from psql argv`; step 3 missing-item check |
| Read-only and timeout through `PGOPTIONS`; `local-*` exempt, `*-write` skips read-only | `opts=(…)` / `PGOPTIONS` | step 3 rows 4 to 7; suite: `statement timeout fires`, `local allows writes` |
| SQL from an argument, stdin, `-f`, or after `--`; psql flags pass through | the `SQL=""; PSQL_ARGS=()` loop | suite: local-queries section |
| `--json` wraps one SELECT in `json_agg` | `if [ "$JSON" = 1 ]` | suite: json section |
| Per-source concurrency cap with `lockf` slots | `run_query` | suite: `concurrency cap: third query waited ~2s` |
| Output cap when piped, truncation notice, `--all` | `# Piped:` block | suite: `output capped…`, `small output truncation still warns`, `--all lifts the cap` |
| "Closest table" and "columns of" hints after a failed piped query | `missing_relation` / `catalog` | step 3 row 8 (the closest-match list itself is not tested) |
| History log and `--history` search | `record_history`, `--history` block | suite: history section; step 3 rows 9 and 10 |

## What does this skill not prove?

- **A non-local `*-write` source skipping read-only.** The suite's `local-main-write` starts with `local-`, so it skips read-only for that reason, not because of `-write`. Only a manual run that the hook approves proves the `-write` branch of the `PGOPTIONS` block.
- **Tailnet switching and the logged-out and stopped messages.** Testing them would move the machine's Tailscale profile.
- **A keychain read that succeeds.** It needs a real keychain item.
- **The README's config path.** The README says `~/.config/dbq/config`, but the code reads `~/.claude/dbq.conf`. If your change touches config, fix whichever one is wrong.
