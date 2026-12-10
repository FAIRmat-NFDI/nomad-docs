# AI usage guide

AI assistance is welcome when used with care and according to the best
practices below. AI agents can help keep contributions consistent with the project's
style and design principles, suggest plans, and draft code or documentation
from reliable sources. The same quality and review expectations apply
regardless of how a contribution is written.

## Get useful, reviewable results

Good results need project-specific context, not just a request to implement or describe
a feature. Give a detailed description of the intended users, scope, and outcome.
Point the agent to relevant documentation, source repositories, related
plugins, and representative entries on NOMAD Central. Explain how these
resources relate to the task and mention any examples known to be outdated.
For substantial revisions, agree on a concrete plan and which details to preserve, while specifying to work in manageable sub-tasks with intermittent human reviews.

- **Protect sensitive information.** Leave credentials out of prompts and
    check that personal, confidential, or unpublished material is appropriate
    to share with the agent you are using.
- **Anchor technical work in evidence.** Give the agent relevant code,
    API or configuration definitions, and working examples for the relevant
    version and deployment. Ask it to identify missing evidence and
    assumptions.
- **Ask for a consistency check.** Ask the agent to compare the changes with the
    project's contribution guidelines and related work for terminology, structure, interfaces, and
    formatting. Request a list of inconsistencies and suggested fixes,
    including any outdated conventions in the existing work.
- **Request a change report.** For substantial revisions, ask for a
    concise overview of additions, moves, and deletions, with source and
    destination files or sections. Include the reasons for removals and any
    changes to behavior, technical claims, or caveats. Use this overview to check
    retained information and behavior against the actual diff; the report is not a
    substitute for reading the changes.
- **Delegate checks, but verify their context.** The agent can check links, run
    commands, and test examples. Confirm that the software version, deployment
    configuration, enabled plugins, authentication, and example data match the
    intended scenario. Ask for the commands run, relevant environment,
    results, and anything not verified. Passing a build or a test in a different
    setup does not establish that the intended workflow works.

## Be the first reviewer

You remain responsible for all content you submit. **Before asking others for
review, read every line of every changed file yourself**, including code,
tests, and supporting material. Check for unintended deletions or changes
in meaning, and be able to explain the technical claims and organizational
choices in your own words.

Inspect rendered output when structure or presentation changes, and tell
reviewers about unresolved questions or validation limits. Follow the
relevant repository's contribution and testing guidance for its checks.
AI-assisted review supports, but does not replace,
your judgment or the project's human review process.
