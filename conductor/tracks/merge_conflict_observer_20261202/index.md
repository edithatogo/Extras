# Source-only conflict observer adoption

Status: in progress. Issue: https://github.com/edithatogo/repository-standards/issues/274

[Spec](./spec.md) · [Plan](./plan.md) · [Metadata](./metadata.json)

## Observer scope and exact source

This source-only/read-only observer is scoped to `edithatogo/Extras` on
`master`, starting from `b8c2b631983b779d601f69a3d93ca9ade14cb2b8`
(tree `a6731971e52a2b84508556655c2b94fb2ca7772e`). The retained census placed this repository in
the other-open-PR cohort; it is not a fresh claim that every PR is conflict-free.

Both the reusable workflow reference and its `standards_revision` select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The selected reusable workflow
has Git blob `8f05c4e0f48445c1c45da0027a9f3541a2dd49f2` and SHA-256
`6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`. Its actual job timeout is 12 minutes.

The caller grants only `contents: read` and `pull-requests: read`, with no
local checkout, caller steps or inherited secrets. The shared job checks out
fixed central source with credential persistence disabled. It may acquire
bounded public Git objects and construct at most two isolated proposals; it
does not write repository/PR source, merge, execute models or grant acceptance.
PR events, pushes to the actual default branch, eligible workflow wake-ups,
daily checks and manual invocation request reconciliation. The three-name loop
guard and serial concurrency are retained; pending events may be coalesced.

The caller passes actionlint 1.7.12, Zizmor 1.31.1 offline/pedantic, exact
canonical source/caller comparison and whitespace checks. The retained P8
qualification rejects 16 altered-source, permission, secret, execution,
timeout, event/serialization and checkout negative controls. These checks do
not replace the repository's native or protected checks. Published-head and
receiving-default-branch evidence are required before deployment is complete.
Rollback removes the new caller. No user-computer or upstream installation is
implied.

## Prior issue and ownership

The owner requested this fork-only rollout before implementation. Creating the scoped tracking issue in this fork returned HTTP 410 because issues are disabled. No setting was changed. The prior central programme issue above tracks this exact fork and scope; the local PR template requires a relevant prior issue but does not prescribe same-repository storage. This is not an upstream contribution, package request or manifest submission.

The complete current PR #8 file list was checked against all six proposed paths; there is no collision. The Conductor registry is append-only and all old track bytes/statuses are preserved. Existing `.github/CODEOWNERS` and every existing workflow remain unchanged.

## Evidence and remaining gates

The existing Test-CiContracts.ps1 passed on both baseline and proposed source with separately verified portable PowerShell 7.7.0 on Linux. This does not qualify the existing Windows PowerShell/pwsh Pester, Scoop, package/source/readiness/factory or no-admin runtime checks. No package or installed-application discovery was run. Existing CODEOWNERS remains unchanged; any required owner review and native published-head checks remain required. Attach the local task note to the actual task commit, then observe receiving-master execution before calling the installation complete.

Applicable context: `README.md`, `.github/pull_request_template.md`, `.github/CODEOWNERS`, the linked upstream contribution guide, `conductor/workflow.md`, `conductor/tracks.md`, the product/guidelines/tech-stack and general code-style files, existing CI and `Test-CiContracts.ps1`.
