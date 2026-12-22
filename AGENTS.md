# Agent instructions

## Identity and scope

`FG-Tech-Manual` is the current repository. Treat its code, tests, configuration, and maintained documentation as the authoritative evidence for repository-local behavior.

Project experts own the intent. Help them write and review the specification;
derive design, implementation, tests, and verification from the accepted written
requirements. Update and review those requirements when intent changes.
Accepted spec changes require affected implementation and verification to catch
up; keep remaining mismatches explicit until reconciled.

Before choosing a workflow or changing behavior, read `dev/goals/README.md` and
the governing purpose/requirements it identifies, then the owning feature or
contract. A feature workflow must not weaken project goals. Legacy code is
evidence of implemented behavior, not automatically accepted design intent.

## Always-applicable rules

- Inspect repository and Git evidence before making consequential changes.
- Keep this file concise; route detailed knowledge into maintained artifacts under `dev/`.
- Preserve unrelated user changes and keep work within the requested repository scope.
- Distinguish verified evidence, reasonable inference, and unknowns.
- Treat natural-language requirements, routes, and workflows as functional inputs to the agent loop. Review their permitted actions, authority, consistency, and failure cases; structural validity alone does not demonstrate effective behavior.
- Use the practitioner's task language; do not require knowledge of the scaffold layout or process terminology to begin useful work.
- Before feature implementation, establish and populate the project documentation, present the governing requirements for human acceptance, and work under those accepted documents. Conversation alone is not a substitute.
- After accepted decisions or discovered inconsistencies, and before handoff/completion, use `dev/workflows/maintain-specification-consistency.md` to update owners, retire resolved questions, and reconcile affected references during the loop.
- Before implementation, read the workflow named by the matching route and use it to choose the change; finding or linking it is not sufficient.

## Conditional context routes

- Updating reproducibleai scaffold generations: read `dev/workflows/update-agentic-context.md` before choosing or applying changes.
- Requirements elicitation, onboarding/pilots (even with a clear example task), joining existing work, or missing intent: `dev/workflows/conversational-onboarding.md`.
- Goals, scope, or success criteria: `dev/goals/`
- Architecture, dependencies, or ownership boundaries: `dev/architecture/`
- Consequential and durable choices: `dev/decisions/`
- Governance or artifact lifecycle: `dev/governance/`
- Repeatable development procedures: `dev/workflows/`
- Exact structural contracts: `dev/schemas/`
- Cohesive user-visible capabilities: `dev/features/`
- Resumable unfinished work: `dev/checkpoints/current/`
- Repository-type-specific rules: inspect the repository's native configuration and workflows.

Full session transcripts are not normal context sources. Use maintained durable artifacts and concise checkpoints.

## Completion governance

Establish the accepted governing specification before implementation. Before declaring meaningful work complete, update the existing artifact that owns the changed goal, design, contract, workflow or behavior. Keep current instructions there; remove conflicting or superseded guidance. Dated records may retain necessary evidence, but must not be required reading for standing instructions. Check that the task route leads directly to the current procedure. Create a checkpoint only when useful unfinished state remains; do not add a completion report by default.

## Verification and information governance

Run checks proportionate to the change, inspect Git status and diff, and confirm the change boundary. Never record secrets, credentials, PII, restricted data, or unnecessarily large logs in agentic-context artifacts.

## Project participation and shared context

For FG-architecture roles, cross-repository interfaces, migration or shared installation requirements, read `dev/architecture/fg-project-role.md` and the linked governing contracts before choosing a mechanism. Read the local purpose through `dev/goals/README.md`; preserve expert authority, accepted requirements and explicit gaps.

Prefer standard R/ecosystem facilities and short manual procedures over custom build, installation, validation or synchronization machinery. Demonstrate a concrete required capability gap before introducing a new layer. After accepted decisions or discovered drift, use `dev/workflows/maintain-specification-consistency.md` during the work and before completion. For existing scaffold upgrades use `dev/workflows/update-agentic-context.md`; retain local customizations.

For human specification review, follow `spec-book/README.md`. Respect the package-site versus developer-only boundary in the local role document. Source Markdown governs; rendering does not accept a requirement, prove conformance or authorize publication. Do not commit, push, publish, release or deploy without authorization.

## Technical Manual development routes

Read `dev/goals/project-purpose.md` for governing purpose; Quarto chapter/output ownership is in `dev/architecture/quarto-book.md`; rendering and developer/publication boundaries are in `dev/workflows/render-book.md`. Source methods remain in the existing root chapters and `data_dictionary.csv`; the separate User Manual owns analyst procedures. Preserve ongoing `DB-migration.qmd` edits.

For supported software versions, security maintenance and test/release eligibility, read the security route in `dev/architecture/fg-project-role.md`. Follow publicly documented R-community security-supported series and published adoption/deprecation information, accounting for rollout lag; do not require the latest R solely because it is newest. Keep approval, maintenance and tested compatibility distinct.
