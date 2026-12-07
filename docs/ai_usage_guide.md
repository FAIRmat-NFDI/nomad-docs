# AI usage guide

We encourage using AI to help keep the documentation clear, consistent, and
aligned with our style and design principles. Depending on the task, AI can
help identify inconsistencies, suggest a page outline, draft technical content
from supplied sources, or improve wording. Using AI is optional; the same
quality and review expectations apply however a contribution is written.

## Give useful context and direction

Good results usually need substantial project-specific context and clear
direction. A general request to write about a feature is unlikely to capture
the intended reader, current behavior, or the boundaries of a useful page.

- **Describe the reader and goal.** Explain who the page is for, what they
    already know, and what they should be able to do or understand afterward.
    Identify the page's main Diátaxis purpose without forcing useful supporting
    content into separate pages.
- **Provide the documentation context.** Ask the tool to read the repository's
    `AGENTS.md`, the [writing guide](writing_guide.md), the relevant navigation,
    and related pages. Supply the relevant text if the tool cannot access those
    files. Point out existing patterns worth following and known
    inconsistencies it should not copy.
- **Supply technical evidence.** Include relevant implementation, API or
    configuration definitions, working examples, and expected output. Specify
    the software version and any deployment or plugin assumptions. Ask the
    tool to flag missing information rather than invent behavior, commands,
    links, or results.
- **Work in manageable steps.** For a new or substantially revised page,
    consider agreeing on an outline before drafting individual sections. State
    what belongs in scope, what should remain unchanged, and which details or
    caveats must be preserved.
- **Iterate with specific feedback.** Correct technical misunderstandings and
    explain why an organization or wording choice does not work. Ask for a
    focused consistency pass against the writing guide and related pages,
    rather than accepting a broad rewrite just because it sounds polished.

Be mindful of what you share with an AI tool: leave out credentials and check
that personal, confidential, or unpublished material is appropriate to share
with the tool you are using.

## Be the first reviewer

You remain responsible for all content you submit, including anything
generated or modified by AI. **Before asking others for review, read every
line of the proposed documentation changes yourself**, including code examples
and changes outside the main page. Check the diff for unintended deletions or
changes in meaning. You should understand the content and be able to explain
the technical claims and organizational choices in your own words.

Verify claims against the implementation or another authoritative source,
check links, and try the documented commands or examples where practical.
Inspect rendered pages when their structure or presentation changes. Follow
the validation guidance in [NOMAD documentation > README > Automated tests](https://github.com/FAIRmat-NFDI/nomad-docs/blob/develop/README.md#automated-tests){:target="_blank" rel="noopener"},
and tell reviewers about anything you could not verify or still need help resolving.
Fluent prose, plausible code, and passing automated checks do not by themselves
establish that the documentation is correct or useful.

AI can help with this first review, but it does not replace your judgment or
the project's human review process. Use it to prepare a contribution you can
stand behind, not to pass an unchecked draft on to other reviewers.
