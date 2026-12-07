# AI usage guide

AI assistance is welcome when used with care and according to the best
practices below. It can help keep documentation consistent with our style and
design principles, suggest page outlines, and draft technical content from
reliable sources. The same quality and review expectations apply however a
contribution is written.

## Get useful, reviewable results

Good results need project-specific context, not just a request to write about
a feature. Give a brief describing the reader, intended outcome, scope, and
details to preserve. For substantial revisions, agree on an outline and work
in manageable sections.

- **Check the context the tool has loaded.** Repository-aware tools may load
    `AGENTS.md` automatically; it already directs agents to the
    [writing guide](writing_guide.md). Confirm the applicable guidance is being
    used rather than repeating it in every prompt. Provide task-specific
    navigation, related pages, and known exceptions; supply the text when a
    tool cannot access the repository.
- **Anchor technical drafts in evidence.** Supply relevant implementation,
    API or configuration definitions, and working examples for the documented
    version and deployment. Ask the tool to identify missing evidence and
    assumptions rather than fill gaps with plausible commands or behavior.
- **Request a focused consistency pass.** Ask the tool to compare the draft
    with the writing guide and relevant existing pages for terminology,
    organization, links, and style. Ask it to distinguish useful local
    differences from inconsistencies, rather than copying outdated patterns or
    rewriting everything for uniformity.
- **Request a content-change report.** For substantial revisions, ask for a
    concise overview of additions, moves, and deletions, with source and
    destination pages or headings. Include the reasons for removals and any
    changes to technical claims or caveats. Use this overview to check
    information retention against the actual diff; the report is not a
    substitute for reading the changes.
- **Delegate checks, but verify their context.** AI can check links, run
    commands, and test examples. Confirm that the software version, deployment
    configuration, enabled plugins, authentication, and example data match the
    documented scenario. Ask for the commands run, relevant environment,
    results, and anything not verified. Passing a build or a test in a different
    setup does not establish that the documented workflow works.

## Be the first reviewer

You remain responsible for all content you submit. **Before asking others for
review, read every line of every changed file yourself**, including code
examples and supporting material. Check for unintended deletions or changes
in meaning, and be able to explain the technical claims and organizational
choices in your own words.

Inspect rendered pages when structure or presentation changes, and tell
reviewers about unresolved questions or validation limits. See
[NOMAD documentation > README > Automated tests](https://github.com/FAIRmat-NFDI/nomad-docs/blob/develop/README.md#automated-tests){:target="_blank" rel="noopener"}
for the repository's checks. AI-assisted review supports, but does not replace,
your judgment or the project's human review process.

Leave credentials out of prompts and check that personal, confidential, or
unpublished material is appropriate to share with the tool you are using.
