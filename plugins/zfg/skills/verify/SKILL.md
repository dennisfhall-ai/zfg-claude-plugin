---
name: verify
description: >
  This skill should be used when the user runs /zfg:verify or asks to "verify this",
  "run ZFG", "prove it works", "run the checks", or "get a ZFG receipt". It runs the
  project's real checks, confirms the code did not change while they ran, and records
  a Zero False Green evidence receipt in .zfg/receipts/.
metadata:
  version: "0.4.0"
---

# /zfg:verify

Run the project's real checks and record honest evidence of the result. Follow every step in order. Do not edit any project file between step 2 and step 5.

## 1. Find the project and the checks

Work from the top of the git repository:

```bash
git rev-parse --show-toplevel
```

If this fails, stop: the verdict is **BLOCKED**, because there is no exact version of the code to bind evidence to. Say so and do not write a receipt.

Choose the checks:

- **If `.zfg.json` exists at the top of the repository**, it decides. It must be valid JSON with a `checks` list; each entry has a `name`, a `run` command and an optional `timeout_ms` (default 900000, which is 15 minutes). If the file is not valid JSON or has no `checks` list, the verdict is **BLOCKED** with the reason ".zfg.json is not valid JSON with a checks list".
- **Otherwise, detect them:**
  - `package.json` scripts named `test`, `lint`, `typecheck` and `build`, in that order, run with the project's own package runner: `pnpm run <name>` when `pnpm-lock.yaml` exists, `yarn run <name>` when `yarn.lock` exists, otherwise `npm run <name>`. Skip a `test` script whose text says "no test specified": that is npm's placeholder, not a test.
  - `python -m pytest -q` when there is a `pyproject.toml`, `pytest.ini`, `setup.cfg` or `tox.ini`, and a `tests` or `test` folder or a `pytest.ini`.
  - `cargo test` when there is a `Cargo.toml`.
  - `go test ./...` when there is a `go.mod`.

If no checks are found, the verdict is **BLOCKED**: "No checks found. Add a .zfg.json listing the commands that prove this project works." Offer to create `.zfg.json` with commands that already exist in the project.

## 2. Fingerprint the code before the run

Run this from the top of the repository and keep both lines of output exactly:

```bash
git rev-parse HEAD 2>/dev/null || echo NO_COMMITS
{ git rev-parse HEAD 2>/dev/null || echo NO_COMMITS
  git diff HEAD --binary -- . ':(exclude).zfg' 2>/dev/null || git diff --cached --binary -- . ':(exclude).zfg'
  git ls-files -z --others --exclude-standard -- . ':(exclude).zfg' | xargs -0 sha256sum
} | sha256sum | cut -c1-64
```

The first line is the commit. The second is the fingerprint: it covers the commit, every change to tracked files and the content of every untracked, non-ignored file. The `.zfg` folder is left out, so writing a receipt never changes it. If `sha256sum` is not installed (some macOS versions), use `shasum -a 256` in its place, both times, here and in step 4.

## 3. Run each check

Run each check's command from the top of the repository, one at a time, exactly as written, and note its exit code (for example by ending the command with `; echo "ZFG_EXIT=$?"`). Allow each check its full timeout; a check that does not finish in time has **timed out**. Keep the last few lines of output of any check that fails.

## 4. Fingerprint the code again

Run the same commands as in step 2. If the commit or the fingerprint differs from step 2, files changed during the run.

## 5. Decide the verdict

Apply these rules in order:

1. **BLOCKED** if the config was broken, no checks were found, any file changed during the run (step 4 differs from step 2), or any check timed out. List every reason that applies.
2. **RED** if any check exited with a code other than 0. Name each failing check and its exit code.
3. **GREEN** only if at least one check ran, every configured check produced a result, and every one exited 0.

## 6. Record the receipt

Make sure `.zfg/.gitignore` exists and contains the single line `*`, so receipts are never committed. Then write `.zfg/receipts/latest.json` with exactly what was observed, nothing estimated:

```json
{
  "schema": "dfh.zfg.session-receipt.v1",
  "tool": "zfg-claude-plugin",
  "tool_version": "0.4.0",
  "project": "<name of the repository folder>",
  "git_head": "<commit from step 2, or null>",
  "fingerprint": "<fingerprint from step 2>",
  "check_source": ".zfg.json or auto-detected",
  "checks": [
    { "name": "test", "command": "npm run test", "exit_code": 0, "timed_out": false }
  ],
  "verdict": "GREEN, RED or BLOCKED",
  "reasons": [],
  "finished_at": "<current UTC time in ISO 8601>",
  "scope_note": "Local self-run evidence recorded by Claude. Not independent certification and not ZFG release authority."
}
```

Also save a copy as `.zfg/receipts/<finished_at with : and . replaced by ->-<verdict>.json`.

## 7. Report

Report the verdict in plain language:

- **GREEN**: list the checks that passed and say they passed on this exact version of the code.
- **RED**: name each failing check and quote the few output lines that show why. Offer to fix it.
- **BLOCKED**: say plainly that nothing was proven and why, and offer the fix, such as creating `.zfg.json`.

If a fix is needed afterwards, make it, then run /zfg:verify again; the earlier receipt no longer counts.

## Never

- Never change, skip, or delete a test, check or assertion to get a GREEN.
- Never write a receipt by any other route than this procedure, and never record a value you did not observe.
- Never use a placeholder such as `echo ok` as a check.
