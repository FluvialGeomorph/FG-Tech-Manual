# Technical book architecture

`_quarto.yml` owns the existing scientific Quarto book, its ordered chapters and
appendices, and public `docs/` output. Root chapters, bibliography, figures and
local extensions retain their existing ownership. `data_dictionary.csv` is the
legacy field/method evidence used with backend producers and FGDB contracts.

The development scaffold records purpose, routes and maintenance boundaries.
`spec-book/` provides its native human reading presentation; ignored `dev-spec/`
is separate local output. Neither directory belongs in the scientific book's
chapter/appendix list or resources. Use `quarto inspect` to verify the configured
input/resource boundary after relevant changes. Do not add a second chapter list
or change scientific source merely to adopt development tooling.

The [project role](fg-project-role.md) identifies shared owners and the
[purpose](../goals/project-purpose.md) governs this adoption. Scientific content
corrections remain subject to their own evidence and review. Rendering does not
accept an interpretation or qualify a replacement workflow.
