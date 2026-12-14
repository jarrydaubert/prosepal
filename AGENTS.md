# ProsePal agent contract

## Precedence and truth

1. User task/instructions.
2. `AGENTS.md`: repository working rules.
3. [ProsePal iOS in Linear](https://linear.app/jgf-projects/project/prosepal-ios-300804eeeb06): sole delivery authority for unresolved work, priorities, dependencies, acceptance and change intent.
4. [PRODUCT](docs/PRODUCT.md) and [ARCHITECTURE](docs/ARCHITECTURE.md): stable boundaries.
5. Source code and tests: exact implemented behaviour.
6. [RUNBOOK](docs/RUNBOOK.md) and [CONFIGURATION](docs/CONFIGURATION.md): operations.
7. Git history: consult only when historical context is needed.

Source and tests describe implemented behaviour. Linear records intended changes
and their approval. Read only contracts relevant to the task.

## Change discipline

- Every feature, abstraction, dependency, test and process must justify its
  cost through user value, risk reduction or a concrete requirement. Establish
  product value before investing in architecture. Prefer reuse, deletion and
  simplification. A justified no-change decision is valid.
- **Ready.** Confirm current evidence, a bounded outcome, observable acceptance
  and satisfied prerequisites. Get an independent challenge of the evidence,
  assumptions and plan in a separate review context. Resolve material objections
  and obtain explicit maintainer scope approval before editing. A short note in
  the existing issue or authorising discussion is enough.
- **Implementation.** Own the outcome within approved scope. Make routine
  decisions, trace affected paths and state ownership, and fix in-scope
  failures autonomously. Revisit the challenge and approval for material scope
  changes.
- **Done.** Verify the agreed outcome and get independent review of the final
  substantive changes. Resolve material findings and stop for maintainer merge
  approval. After the approved merge, verify the merged revision against
  acceptance, link the PR evidence and reconcile Linear status and affected
  dependencies. An independently verified no-change decision can close the
  issue. Keep release evidence and approval with the gates that require them.

- MUST fetch and start from current `origin/main` unless the task names another base.
- Preserve others' working-tree changes. Keep one coherent change per branch/PR.
- MUST NOT expand scope into adjacent cleanup, redesign, upgrades or renaming.
- Preserve state ownership and dependency direction unless the task or Linear issue
  explicitly changes them or a demonstrated reliability/security need requires it.
- MUST NOT create parallel auth, entitlement, generation, navigation, persistence
  or draft owners. New abstractions need a demonstrated ownership/substitution need.
- Preserve visible behaviour and accessibility identifiers unless explicitly changed.
- Extracted user-facing surfaces need useful compiling previews and meaningful
  behavioural coverage. Preserve existing shrink-only structural ratchets.
- Keep auth, payments, account deletion and generation deterministic and testable.
- Test observable outcomes; source-string checks are not behavioural proof.
- Blocking tests MUST be bounded and deterministic. Do not hide instability with
  sleeps, retries, broad timeouts or weakened assertions. There is no general
  flaky-test tag; narrowly exclude an unavoidable flaky invocation and track its
  fix/restoration in Linear. Skipped tests are not passing evidence.

## Safety and documentation

- MUST NOT log, commit or expose secrets, tokens, receipts, credentials or user writing.
- MUST NOT send privileged/provider credentials into the app or shared schemes.
- MUST verify current official Apple availability/constraints before adopting
  platform/runtime APIs. Record scope-changing findings in Linear and reflect
  approved, durable decisions in the relevant repository contract.
- Unresolved work, decisions and delivery state belong only in Linear. Git records
  implementation history; retain sensitive evidence privately. Do not duplicate
  the backlog in Markdown. If Linear is unavailable, report the blocker rather
  than inventing priorities or maintaining a second backlog.
- Update retained docs only when their stable product/ownership boundary,
  operational command or configuration contract changes. Do not narrate source.
- Keep docs terse; use owning files/symbols, not durable line numbers, test counts,
  verification stamps or progress reports. Git is the documentation archive.

## Validation and handoff

Match review depth and verification to risk. Check consequential expectations
against contracts or invariants independent of the implementation. Exercise
affected paths and failures for changes to writing, privacy, payments, user data
or release controls. Routine docs need a brief review and relevant repo checks.
MUST run every relevant category in [RUNBOOK](docs/RUNBOOK.md#validation).
For documentation/instruction/script changes, run from the repository root:

```bash
git diff --check
./scripts/validate_docs.sh
./scripts/release_preflight.sh native --no-env-file
```

For iOS executable changes, run Swift build/tests and the unsigned simulator
build from RUNBOOK, plus focused UI/device/StoreKit checks when the contract
requires them. Backend changes require the relevant Deno/SQL gates there.
Script/workflow changes require syntax and relevant deterministic checks.

Verify facts before claiming them. Report changed files/contracts, validation
results, every required check not run and why, deliberate non-goals, and any
material limitation. For a PR, report URL, current head, merge state, required
hosted checks and unresolved review threads. MUST NOT call it green/merge-ready
without checking those at the current head.

MUST NOT merge, deploy, promote production configuration, mutate production
data or submit to App Store Connect without explicit approval for that exact action.
