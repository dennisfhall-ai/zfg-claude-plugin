<p align="center"><img src="plugins/zfg/assets/zfg-logo.png" alt="Zero False Green" width="420"></p>

# Zero False Green (ZFG) for Claude

**No green without proof.** AI coding assistants often report "done", "all tests pass" or "ready to merge" when the work has not actually been checked. ZFG stops that.

With ZFG installed, Claude may only say work is passing, verified or ready after the project's real checks have just passed on the exact code on disk.

## Install

```text
/plugin marketplace add dennisfhall-ai/zfg-claude-plugin
/plugin install zfg@dfh
```

Works in any git repository. The plugin needs no account, key or extra software: it is made only of instructions for Claude and a link to ZFG's public, read-only verification service.

## What you get

| Piece | What it does |
|---|---|
| **Zero False Green skill** | Teaches Claude the rule: no success claim without current evidence, exact claim wording, never weakening tests to get a pass, and a check of its own claims before it finishes a reply. |
| **/zfg:verify** | Claude runs your project's real checks (tests, lint, typecheck, build), fingerprints the code before and after with git, and records the result in `.zfg/receipts/`. |
| **/zfg:status** | Says whether the last receipt still matches the code: `CURRENT_GREEN`, `STALE`, `CURRENT_RED`, `CURRENT_BLOCKED` or `MISSING`. It also checks ZFG signature ids and merge-gate results. |
| **ZFG Verify (read-only)** | Lets Claude confirm a signed receipt or a merge-gate result from your CI, with no account or key. |

## Verdicts

- **GREEN**: at least one real check ran, every check passed, and no file changed during the run.
- **RED**: a check failed. The receipt names it.
- **BLOCKED**: nothing was proven: no checks found, a check timed out, the config is broken, or files changed mid-run.

Any edit, new file, deleted file or new commit after a run makes the receipt **STALE**.

## Choosing the checks

ZFG detects common setups (`npm`/`pnpm`/`yarn` scripts `test`, `lint`, `typecheck`, `build`; `pytest`; `cargo test`; `go test`). npm's default placeholder test script is ignored, not counted as a pass. To choose exactly what runs, add `.zfg.json` at the project root:

```json
{
  "checks": [
    { "name": "test", "run": "npm test" },
    { "name": "e2e", "run": "npm run e2e", "timeout_ms": 1200000 }
  ]
}
```

## GitHub merge gate (ZFG Team and Business)

Signing happens in your own CI, not in the plugin. Add your ZFG API key as the repository secret `ZFG_API_KEY`, then add this step to a pull-request workflow. The job fails unless the checks pass in CI and ZFG signs a GREEN for that exact commit. Claude can then confirm the result with /zfg:status.

```yaml
- uses: actions/checkout@v4
- uses: actions/setup-node@v4
  with:
    node-version: '20'
- uses: dennisfhall-ai/zfg-claude-plugin/actions/merge-gate@v0.3.0
  with:
    api-key: ${{ secrets.ZFG_API_KEY }}
```

## Repository layout

- `plugins/zfg/`: the Claude plugin. Only Markdown, JSON, a license and PNG images, with no hooks and no scripts, so it meets the Claude plugin directory's rules for every organization.
- `cli/`: the Node.js tools behind the merge gate (`zfg-verify.mjs`, `zfg-status.mjs`, `zfg-gate-check.mjs`), with their tests. They are not part of the plugin. `cli/scripts/zfg-stop-hook.mjs` is the end-of-turn guard from 0.3.0; Claude Code users who want it can add it to their own settings as a Stop hook.
- `actions/merge-gate/`: the GitHub Action.

## What ZFG does not claim

- A local receipt is **self-run evidence recorded by Claude**: your checks passed on this code, on this machine. It is not a signature, independent certification, a security audit, or release approval, and anyone with access to the project folder can change it.
- A ZFG signature proves which ZFG account submitted exactly that receipt and when, and that it has not changed since. It does not prove the checks were good or complete.
- ZFG is only as strong as your checks. If the tests don't cover something, a GREEN says nothing about it.

## Safety note

/zfg:verify has Claude run the commands listed in `.zfg.json` or your package scripts, the same commands `npm test` would run, using Claude's normal tool permissions. Only verify projects you trust, just as you would before running their tests.

## Privacy

The plugin reads no credentials and no environment variables, and it has no code that runs on its own. Receipts are stored in `.zfg/` inside your project and ignored by git.

- **/zfg:verify and local /zfg:status:** nothing leaves your machine. Your source code is never sent.
- **Checking a signed result:** only when you ask Claude to check a signature or a merge-gate result does it call ZFG Verify at `https://zerofalsegreen.com`, sending the signature id and, for the merge gate, the commit SHA. See the [Privacy Policy](https://zerofalsegreen.com/privacy).

## What changed in 0.4.0

The plugin is now made only of skills and a read-only connection to ZFG Verify. The end-of-turn hook and the bundled Node.js scripts were removed from the plugin, and the plugin no longer reads a ZFG API key. The scripts now live outside the plugin, in this repository's `cli` folder, where the GitHub merge gate uses them. Receipts from 0.3.0 and earlier show as STALE; run /zfg:verify once to replace them.

## License

Free to use under the **ZFG Community License 1.0** (see `LICENSE`): install and run ZFG on your own machines and CI, for personal or commercial work, at no cost. Redistribution, modified versions, competing products and hosted resale are not permitted without written permission from DFH Software and Development Company.

Version 0.1.0 was released under the MIT License; copies of 0.1.0 received under MIT keep those rights. Version 0.2.0 and later are covered by the ZFG Community License.

Signed receipts, public verification, merge gates and team features are paid ZFG services (https://zerofalsegreen.com). "Zero False Green", "ZFG" and the ZFG logo are trademarks of DFH Software and Development Company.
