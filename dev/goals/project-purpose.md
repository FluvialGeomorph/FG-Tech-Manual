# Technical Manual purpose and requirements

Status: established project purpose populated on 2026-12-22 from this manual's
README, Quarto chapter configuration, data dictionary and the accepted
FG-architecture ownership/migration model. This adoption changes development
context, not scientific methods or production qualification.

## Problem, readers and outcome

Analysts, reviewers and maintainers need an accountable reference for the
methods, derived datasets and scientific interpretation used by FluvialGeomorph.
This Quarto book owns that technical explanation and the legacy data dictionary.
The separate FG-User-Manual owns operational procedures and report review.
Shared implementation belongs in the backend packages and client orchestration
in its application/toolbox repository.

## Goals

- Explain the scientific methods, assumptions, inputs, outputs, units and known
  limitations behind the supported workflow and reports.
- Preserve the established layer/field names, capitalization, types, units and
  meanings in `data_dictionary.csv`; replacement implementations must inspect
  that evidence and the applicable FGDB compatibility contract together.
- Keep method explanations aligned with qualified package and toolbox behavior,
  and cross-reference the User Manual where operational steps are required.
- Distinguish current production procedures, accepted migration direction,
  experimental implementation and actual qualification. A working FG Studio
  prototype does not by itself redefine a production method or manual procedure.
- Keep the human technical book and developer specification book separate.

## Architecture and authority

`_quarto.yml` owns the scientific book's chapter order and `docs/` publication
tree. Root Quarto chapters, bibliography, figures and repository extensions remain
their established content owners. The
[ecosystem route](../architecture/fg-project-role.md) leads to the shared ownership,
legacy compatibility and stepwise migration decisions. No source chapter is
replaced by scaffold boilerplate, and no template accepts a scientific method.

The developer-only spec-book renders the maintained `dev/` context to ignored
`dev-spec/`. It is not a chapter, appendix, resource bundle or navigation item in
the scientific Quarto book. Framework tools are development dependencies only.
Use Quarto's existing book configuration and native reproducibleai rendering;
do not add a parallel publication or synchronization system.

## Constraints and verification

Preserve unrelated chapter edits, particularly ongoing migration work. Changes to
scientific meanings or established derived-output contracts need explicit review
and cross-repository impact assessment. Keep Linux Shiny deployment and the
accepted Windows analyst-installation optimization distinct; do not describe
unreleased binaries or unfinished fallback behavior as delivered installation.

Verify routes, local references, chapter inclusion/exclusion and separate book
outputs. Render the main technical book when its content or configuration changes
warrant it; a development-context update is not a reason to alter methods or
rerun scientific analyses. Reference adequacy and numerical/scientific validation
remain expert responsibilities, not consequences of a successful render.
