# Twitter API experiment: preserve a documentation-only historical record

Review date: 2026-12-10 (UTC)

<!-- factory-inactive-repo-design:v1 -->

## What the repository does

The [README](https://github.com/TomYang1993/twitter-API-test/blob/441ecd6476d9b27df95cc199005d7134dabc800e/README.md) describes a school experiment with Ruby gems for tweeting from a terminal. It explicitly frames the repository as a personal research record and says no application or file link will be posted. The default branch contains only that README, not an executable client.

## Current state and inactivity

- Latest default-branch commit and last development commit: [441ecd6, “Merge pull request #2 from TomYang1993/update”](https://github.com/TomYang1993/twitter-API-test/commit/441ecd6476d9b27df95cc199005d7134dabc800e), 2016-07-02 16:14:17 UTC. The diff adds the personal-research and no-app-link qualifications to the README.
- Inactivity: **3,813 full days**. `master` is the only branch. This non-workflow documentation history counts as development activity; no workflow-generated design commits were found to exclude.
- GitHub identifies this as an original repository. Its apparent maturity is a deliberately limited record, not an unfinished codebase inferred from absent files. Current relevance to the owner is unknown.

## Outstanding work, CI, and dependency signals

- Open issues: 0. Open PRs: 0. No published GitHub releases were returned.
- The two visible prior PRs are both merged: [#1](https://github.com/TomYang1993/twitter-API-test/pull/1), created and merged on 2016-07-02, and [#2](https://github.com/TomYang1993/twitter-API-test/pull/2), created and merged on 2016-07-02. Neither is unresolved or a workflow review; there is no recent issue/PR/release activity to prioritize.
- Default-branch Actions runs: 0; head check runs: 0; commit statuses: 0. No CI configuration, source client, dependency manifest, lockfile, separate roadmap, or dependency-maintenance configuration was found.
- There is no dependency set to assess from this tree. Current API access, pricing, authentication, and the original Ruby gem are **unverified**. No credential access, API posting, external social publication, package installation, build, or test run occurred. This is not a security audit.

## Recommended direction

**Maintain as-is.** Preserve the stated research-only boundary. A small historical-context clarification is useful only if the owner wants it. Missing executable code does not justify inventing an application, publishing private artifacts, or adding current posting instructions.

Alternative: a separately scoped, explicitly approved new project if there is a current use case. Do not turn this historical record into a live posting client by default. Archive is not warranted from inactivity alone.

## Proposed next steps and design

### Now: decide whether any clarification is useful (15–30 minutes)

1. Confirm that this repository remains a historical record.
2. If desired, propose one sentence explaining that no runnable client or reproducible environment is included; retain the existing personal-research qualification.
3. Leave old PR history intact and avoid implying that historical terminal-posting instructions describe today's API.

Acceptance: a reader can distinguish an experiment record from supported software. No application, dependency, credential, or external posting artifact is added.

### Next: only if the owner requests a new experiment (half a day for requirements and API research)

1. Define a current learning question and whether an offline-only example is sufficient.
2. Verify official API documentation, permissions, costs, and platform rules before selecting a gem or promising live functionality.
3. Design a default no-network, no-post mode with synthetic inputs. Any live publication must receive separate, specific authorization and must not use repository-stored credentials.

Acceptance: a separate proposal makes intended behavior, current API evidence, credential boundaries, and publication consent explicit. Risks include accidental public posts, outdated API assumptions, and violating the historical scope.

### Optional

Keep this repository unchanged even if a new learning project is created elsewhere. Consider archive only if the owner explicitly wants an immutable record; this PR neither changes settings nor recommends archive merely because of age.

## Owner decisions and evidence

- Keep the README exactly as it is, or add a short historical-context clarification?
- Is there any new learning goal, distinct from this old research record?
- If so, can it be satisfied without a live posting client?

Evidence: [complete default tree](https://github.com/TomYang1993/twitter-API-test/tree/441ecd6476d9b27df95cc199005d7134dabc800e), [issue feed](https://github.com/TomYang1993/twitter-API-test/issues), [PR feed](https://github.com/TomYang1993/twitter-API-test/pulls), [Actions](https://github.com/TomYang1993/twitter-API-test/actions), and the pinned commit/README above. Counts reflect the review snapshot before this PR.

This proposal is design/documentation only with no implementation changes. Source and diff inspection, not build/test execution, establish its scope.
