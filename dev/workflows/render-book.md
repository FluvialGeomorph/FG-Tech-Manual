# Render and review the Technical Manual

Read the workspace `.agents/workstation.md` before invoking Quarto; it may be
bundled with Positron rather than on PATH. Read the [book architecture](../architecture/quarto-book.md)
and inspect the current Git state before writing outputs.

Use ordinary `quarto render --to html` from the repository root for an authorized
technical-book rebuild. Review `docs/` and the source changes before committing
or publishing; a render from the working tree can include unfinished chapter
edits. For a focused preview, use Quarto's normal chapter/output options and keep
preview output outside the public tree. Do not install tools or alter unrelated
chapters as a side effect of a developer-context update.

Confirm the title, chapter/appendix navigation, local references and affected
figures/tables. Use `quarto inspect` to check the configured input/resource list:
developer `spec-book/`, `dev/` and ignored `dev-spec/` output must not enter the
scientific publication. These checks establish rendering boundaries, not
scientific correctness or method acceptance.

Build/check the separate developer specification book using its own native
commands in `spec-book/README.md`. It is not an additional Quarto chapter or an
analyst installation dependency. Remote publication remains separately authorized.
