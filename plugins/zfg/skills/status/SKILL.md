---
name: status
description: >
  This skill should be used when the user runs /zfg:status or asks "is this still
  verified?", "is the last result current?", "what's the ZFG status?", "has anything
  changed since the tests ran?", or asks to check a ZFG signature id (zfgs_...) or
  whether a commit passed the ZFG merge gate. It checks whether the latest Zero False
  Green receipt still matches the code on disk.
metadata:
  version: "0.4.0"
---

# /zfg:status

This skill only reads. It never changes code or receipts.

## Local receipt

1. From the top of the git repository (`git rev-parse --show-toplevel`), read `.zfg/receipts/latest.json`. If the folder is not a git repository, the state is **NO_REPO**. If there is no receipt, the state is **MISSING**.
2. If the receipt's `schema` is not `dfh.zfg.session-receipt.v1`, it came from an older version of ZFG whose fingerprint cannot be recomputed here: treat it as **STALE** and offer /zfg:verify.
3. Recompute the commit and fingerprint with exactly the commands in step 2 of the /zfg:verify skill, and compare them with `git_head` and `fingerprint` in the receipt.
4. Report the state in one or two plain sentences:
   - **CURRENT_GREEN**: the last checks passed and the code has not changed since.
   - **STALE**: the code changed after the last run; earlier results no longer count. Offer to run /zfg:verify.
   - **CURRENT_RED / CURRENT_BLOCKED**: the last run on this exact code failed or proved nothing; give the reasons recorded.
   - **MISSING**: ZFG has not run here yet. Offer /zfg:verify.

A local receipt is evidence Claude recorded in this project. It is not a signature, and anyone with access to the folder can change it, so it never stands in for a signed result.

## Signed results from the ZFG merge gate

Signed receipts come from the ZFG merge gate, which runs the checks in the team's own CI. This plugin includes the read-only ZFG Verify server for checking them; it needs no account or key.

- When the user gives a signature id (`zfgs_` followed by 32 lowercase hex characters), call the `verify_receipt` tool and report the verdict, project, commit, signing time and whether it was signed in test or live mode.
- When the user asks whether a commit passed the merge gate, call `check_merge_gate` with the signature id and the full 40-character commit SHA (`git rev-parse HEAD` for the current commit), and report pass or fail with the reason given.
- `list_signing_keys` returns ZFG's public keys for anyone who wants to check a signature independently.

A valid signature proves which ZFG account submitted exactly that receipt and when, and that it has not changed since. It does not prove the checks were good or complete, and it is never a security audit or release approval.
