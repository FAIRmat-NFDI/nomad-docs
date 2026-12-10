# Agent guidance for NOMAD documentation

These instructions apply to authoring, editing, and reviewing this repository,
including documentation tooling. The goal is accurate, understandable, and
maintainable documentation that helps readers accomplish their work.

## Inspect before changing

- Read [the writing guide](docs/writing_guide.md) before authoring or reviewing
  documentation. Use [the README](README.md) for contribution and local setup
  guidance, and inspect the actual configuration for automated checks.
- Read the affected page, relevant neighboring and supporting pages, examples,
  and [navigation](mkdocs.yml). Understand the reader's audience, goal, starting
  state, and expected result before proposing a structure.
- For reviews, read the PR description and notes for reviewers as well as the
  diff and relevant previous content. Distinguish intentional retirement or
  reorganization from accidental information loss.

## Apply Diátaxis pragmatically

Diátaxis guides organization around reader needs; it is not a content-purity
test. Classify a page by its primary purpose, not just its subject or directory:

- **Tutorials:** learn through a controlled experience with a concrete result.
- **How-to guides:** accomplish a real task with practical directions.
- **Explanation:** understand concepts, relationships, choices, and rationale.
- **Reference:** look up accurate descriptions of interfaces and other facts.

Keep the reader's task and understanding coherent. Concise explanation,
examples, caveats, or reference facts may stay in a how-to when they directly
support its targeted scope. A compact logging-field list, for example, does not
automatically need a separate reference page.

Split or move material when it serves independently useful tasks or audiences,
substantially interrupts the main purpose, or needs a reusable authoritative
home. Do not split solely because a page is long, require four pages for every
topic, or impose a fixed set of sections regardless of need. Explain the reader
benefit of a proposed structural change.

## Seek informed consistency

- Follow the writing guide's explicit conventions for terminology, headings,
  links, navigation macros, admonitions, code, and media. Avoid restating those
  detailed conventions here; the guide remains their maintained source.
- Compare with relevant existing documentation, especially recently maintained
  material. Do not assume every existing page is an authoritative model: some
  retain outdated patterns, while others differ for a sound contextual reason.
- Investigate differences before copying or removing them. Use implementation
  evidence, the guide, and documented decisions to distinguish legacy debt
  from an intentional exception. Surface unresolved conflicts rather than
  silently inventing a rule or normalizing the repository wholesale.
- Preserve meaningful local differences when they help readers. Explain
  material departures from conventions in the change or review; do not treat
  personal stylistic preferences as repository requirements.

## Verify accuracy and scope

- Check behavioral claims, commands, examples, API fields, and GUI labels
  against the relevant implementation or deployment for the documented version.
  Preserve exact technical identifiers even when user-facing terminology differs.
- Distinguish GUI capabilities from API capabilities, and NOMAD Central behavior
  from generic Oasis behavior, configuration-dependent behavior, and optional
  plugin functionality. Do not generalize one deployment's settings or one
  ecosystem repository's workflow to all others.
- Make prerequisites and deployment or version limitations clear where needed.
  Keep essential instructions in the procedure; use supporting links for deeper
  context rather than forcing readers to reconstruct the task across pages.
- Prefer reproducible examples with available source files. State what was
  verified and against which version or configuration when relevant. Matching
  another page or passing CI does not establish factual correctness.

## Keep changes focused and complete

- A coherent change may include a primary page and its necessary supporting
  explanation/reference, examples, assets, navigation, redirects, and incoming
  links. Include these dependencies without unrelated cleanup.
- When moving or deleting content, account for unique useful information and
  state what was moved, replaced, or deliberately retired. Check affected links
  and useful anchors; add redirects or update callers as appropriate. Do not
  retain obsolete content or compatibility anchors without a reader benefit.
- For substantial documentation revisions, include a concise content-change
  report in the handoff: additions, moves, and deletions with source/destination
  pages or headings, reasons for removals, and changed technical claims or
  caveats. Check it against the actual diff. Scale it to the change; routine
  corrections do not need an audit, and a separate report file is not required.
- Follow the writing guide for navigation coverage, `not_in_nav`, and asset
  placement. Keep authoring-only material outside the published `docs/` tree.
- Choose visuals for clarity and maintainability, not for format purity. Prefer
  text, tables, or code-native diagrams when sufficient; retain suitable SVGs
  or screenshots when they communicate better. Preserve relationship semantics
  and check legibility at documentation width and in relevant themes.

## Use the existing checks

Inspect [the CI workflow](.github/workflows/test-build-lint-preview.yml) for the
actual checks and invocations. Their configuration is maintained in:

- [Markdownlint configuration](.github/workflows/configs/nomad.markdownlint.jsonc)
  for automated Markdown style checks.
- [Linkspector configuration](.github/workflows/configs/.linkspector.yml) for
  external-link checks and intentional exclusions.
- [MkDocs configuration](mkdocs.yml) for navigation, redirects, and build-time
  validation of internal links and anchors.
- [Python project configuration](pyproject.toml) for dependencies and Ruff
  formatting, and [tests](tests/) for documentation helpers, assets, and serving.

Choose validation proportional to the change. Use a strict MkDocs build for
changes affecting the published site and focused tests for changed tooling.
Inspect rendered pages for navigation, layout, code rendering, or media changes;
check light and dark themes where relevant. The docs-serving test needs the
built site installed in NOMAD's static-docs location, as prepared by CI; do not
assume running pytest alone reproduces that setup or add redundant builds.
Report checks run, failures, and anything not verified. Do not weaken checks or
add exclusions merely to make a change pass.

## Code Review Rules

- Prioritize factual errors, unusable instructions, missing prerequisites,
  broken navigation, and consequential information loss. Evaluate the actual
  changes and their intended scope, not only the PR summary.
- Give actionable findings with exact file/line evidence and reader impact.
  Cite the relevant guideline or implementation when calling something a
  requirement; distinguish evidence, inference, and uncertainty.
- Separate defects, explicit convention violations, structural recommendations,
  and optional nits. Do not make a Diátaxis preference a blocking finding without
  a concrete usability problem, or demand consistency with an outdated example.
- Respect explained exceptions and intentional removals. When their suitability
  remains uncertain, ask a focused question rather than report an accident.
- Automated formatting checks and editorial judgment are complementary. Do not
  invent CI enforcement for writing-guide rules or treat a green build as a
  substitute for checking accuracy and readability.

## Working boundaries

Preserve unrelated work and keep findings or edits within the requested scope.
Do not commit, push, create issues or PRs, or publish review comments unless
explicitly asked. Keep this file as general repository guidance, not a personal
task queue or a snapshot of an individual refactoring branch.
