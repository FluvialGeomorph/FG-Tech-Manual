# FluvialGeomorph project role and participation

## FG-Tech-Manual responsibility

Scientific methods, assumptions and the legacy data dictionary in the existing Quarto book; operational procedures belong in FG-User-Manual.

Start with the local purpose/current plan in `dev/goals/project-purpose.md`, then its owning accepted requirements. Preserve explicit implementation and verification gaps.

## Organization and shared-contract routes

- [System overview](../../../FG-architecture/dev/architecture/system-overview.md), [capability owners](../../../FG-architecture/dev/architecture/capability-ownership.md) and [dependency map](../../../FG-architecture/dev/architecture/dependency-map.md).
- [Authority](../../../FG-architecture/dev/architecture/authority-model.md) and [cross-repository procedure](../../../FG-architecture/dev/workflows/cross-repository-change.md): shared scope does not transfer member release/deployment authority.
- [Project-wide participation](../../../FG-architecture/dev/features/project-context-participation.md): native framework adoption, standard-tool preference and specification-book placement.
- [Stepwise migration](../../../FG-architecture/dev/decisions/adr-0009-stepwise-open-source-workflow-migration.md): preserve production ArcGIS/ohwm2 while FG Studio proves reusable replacements.
- [Analyst package distribution](../../../FG-architecture/dev/features/r-package-distribution.md): Windows binaries and conditional source fallback are an adoption contract; Linux Shiny deployment remains unchanged.

Workspace-relative links support local review. Without the sibling checkout, consult the canonical https://github.com/FluvialGeomorph/FG-architecture repository at the corresponding maintained path. Repository instructions are independently scoped; these routes make the shared context explicit.

## Work and verification boundaries

Apply the linked project-wide participation agreement for standard-tool preference, conditional cross-repository review, legacy compatibility and iterative FGDB alignment. Use `dev/workflows/maintain-specification-consistency.md` during work and before completion. Shared requirements stay with that owner; this summary does not create a second contract.

## Specification-book boundary

The native spec-book is developer-only local output at `dev-spec/`, outside public `docs/` and ignored by Git. Do not add it to analyst documentation or a manual's Quarto chapters. Retain the existing non-package publication and execution model.

The build procedure is in `spec-book/README.md`. Markdown remains authoritative; a fresh book does not establish scientific correctness, runtime conformance or approval. Framework tools are development tools, not analyst/application runtime prerequisites.

## Supported software and security maintenance

Follow [community-supported R series, verification and hardening evaluation](../../../FG-architecture/dev/features/supported-r-and-security-maintenance.md). Follow published R-community security support information at series level and account for rollout lag; the latest patch is not an automatic prerequisite. Record exact patches in ordinary test evidence and let R manage package constraints/dependencies. Framework/book checks alone do not qualify an application runtime. Reuse existing normal workflows; no new custom test runner, CI service or automatic production update is implied.
