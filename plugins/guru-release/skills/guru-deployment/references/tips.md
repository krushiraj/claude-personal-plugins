# Guru Deployment Tips & Gotchas

This file contains accumulated knowledge from past deployments. Update as new learnings emerge.

## Cross-Repository Changes

Changes in these directories may affect Guru even when the commit is outside js/guru:
- `js/misc/` - Shared utilities
- `js/shared/` - Common components
- `js/pp/` - Paperpile core

**Detection approach**: When reviewing commits for a release, also check git log for these directories since the last release tag. Correlate timestamps and PR numbers to identify related changes.

## Known Flaky Tests

Some smoke tests fail intermittently and can usually be ignored:

**Graph Endpoint** (often returns 204 instead of 200 for these DOIs against staging):
- `Graph Endpoint > Suggest by DOI - 10.1157/13053457`
- `Graph Endpoint > Suggest by DOI - 10.5284/1000389`
- `Graph Endpoint > References by DOI - 10.1157/13053457`
- `Graph Endpoint > References by DOI - 10.5284/1000389`
- `Graph Endpoint > Citations by DOI - 10.1157/13053457`
- `Graph Endpoint > Citations by DOI - 10.5284/1000389`

**Match Endpoint**:
- `Match Endpoint > Match POST match query title with pubtype ARTICLE` (Hypoxia/mRNA paper — title casing/match drift)
- `Match Endpoint > Match - should get a pub with long title` (already `.skip`ped — server can die on long titles)

**PubMed and author caps** (both also fail against production, seen 2026-12-18):
- `Works Endpoint > Query by PubMed ID` and `Match Endpoint > Match by PubMed ID` for the newest PMIDs: 0 hits / 204, because the live PubMed lookup fails
- `Author Name Capitalization > Preserves internal caps`: LaToya is correct, but `successStep` is `doi_live_crawl`, not `url_crawl`

## Running smoke tests

The "Guru smoke tests" Jenkins job last ran in 2025 and its inline script edits `workspaces.nohoist`, which the Yarn 4 root package.json no longer has. Run them locally instead, from `js/guru`:
```bash
export SMOKE_TEST_DATA_FILE=<scratch dir>/data.json
corepack yarn smoke-test-data
GURU_API_URL=https://stage-search.paperpile.com/ corepack yarn smoke-test   # production: https://search.paperpile.com/
```

## Stage node reload quirks

`/mount/data/guru/graceful-reload.sh` differs per node and only reloads some pm2 apps:
- stage-node-london-1 reloads guru-server-1/2 and guru-website-crawler, not the anystyle servers. They have run since 2026-10-29, so anystyle changes don't reach london-1 until someone runs `pm2 reload guru-anystyle-server-1 guru-anystyle-server-2` as paperpile
- stage-node-virginia-1/2 reload guru-anystyle-server-1 only; guru-anystyle-server-2 (port 5679, used by guru-server-2) and guru-website-crawler are not running there

## Worker Server Priority

**CRITICAL**: `stage-workers-virginia-1` and `stage-workers-virginia-2` MUST have all mandatory env vars in `/mount/data/guru/guru-env` BEFORE deployment. Workers will not start without them, causing deployment failure.

Same applies to production workers.

## version.sh stages everything

`scripts/version.sh` runs `git add .` in `js/guru`, so untracked notes there (`docs/`, `*.patch`, handoff files) end up in the version commit. When the folder has untracked files, do its steps by hand: set `"version"` in `js/guru/package.json`, `git add package.json`, commit `Guru version: vX.Y.Z`, tag `guru-vX.Y.Z`. Push the tag by name (`git push origin sprint guru-vX.Y.Z`), not `--tags`.

## Jenkins Job Notes

- There is no "Guru staging" job: the staging build is the `js pipeline` multibranch job, branch `release/staging/guru` (`/job/js%20pipeline/job/release%252Fstaging%252Fguru/`). Jenkins listens on localhost:8090 on the `build` host, so `ssh build 'curl -s localhost:8090/...'` works without a tunnel
- v1.3.53 (2026-11-25): the pipeline runs were aborted and staging was deployed with "Deploy staging - js-guru" (~34 min)
- Staging build triggers automatically on push to `release/staging/guru`
- If build fails for test timeout or flaky test, use "Deploy staging - js-guru" job
- Always check build console output if deployment doesn't appear after 5 minutes

## PR and Commit Message Conventions

Ticket format: `[ID-XXXX]` in commit message or PR title
- IDs link to internal tracker
- Multiple tickets in one PR are common
- Some commits may not have ticket IDs (dependency updates, etc.)

## Common Issues

### Tag Already Exists
If version.sh fails because tag exists:
```bash
git tag -d v1.3.15
git push origin :refs/tags/v1.3.15
```
Then retry version.sh.

### Rebase Conflicts
If rebase to staging branch has conflicts:
1. Abort: `git rebase --abort`
2. Investigate what diverged
3. May need manual merge - consult team

### Build Server SSH
SSH alias `build` should be configured in `~/.ssh/config`. If not working:
1. Check VPN connection
2. Verify SSH key is loaded: `ssh-add -l`

## Notion Integration

If Notion MCP is configured, check the story board for:
- Preliminary steps mentioned in tickets
- Precautionary notes from PRs
- Dependencies on other services

## Rollback Procedure

If deployment needs rollback:
1. Identify the previous good tag
2. Reset release branch to that tag
3. Push with `--force-with-lease`
4. Trigger manual deploy job

---

## How to Update This File

Add new tips as you encounter issues during deployments. Include:
- What happened
- Why it happened (if known)
- How to prevent or fix it

Keep entries concise and actionable.
