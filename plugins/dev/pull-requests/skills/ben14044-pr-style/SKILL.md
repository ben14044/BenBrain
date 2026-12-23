---
name: ben14044-pr-style
description: Write or revise pull request titles and descriptions in Ben Matthys's style. Use when drafting, creating, or updating a pull request, including explaining an issue, root cause, solution, and verification.
---

## Principles

- Write plainly and directly, with a practical, conversational technical tone. Prefer familiar language over promotional, generic, or formal prose; do not imitate typos or awkward grammar.
- Match the level of detail to the change. A simple fix may need only a sentence for the problem and another for the solution; a complex change can warrant several short paragraphs.
- Explain the conditions that exposed a problem, what happened, and why when the evidence supports it. Connect the fix to its effect rather than just saying the issue was corrected.
- Use relevant technical names and concrete examples where they help a reviewer understand the change. Describe the user-visible effect as well as implementation details when both matter.
- Prefer Australian English spelling in ordinary prose, unless the repository or task specifies otherwise. Preserve names, identifiers, and quoted text exactly.
- Follow the repository's pull request template, contribution rules, and the user's instructions. Required attribution and posting rules take precedence over style.

## Workflow

1. Inspect the change, available issue context, repository instructions, and pull request template. Use the actual target branch when assessing the change.
2. Write a short, descriptive title that identifies the change or outcome. Follow any repository naming requirements; do not use a branch name as the title merely because it exists.
3. If an issue is known, reference it accurately using the repository's preferred format. Use a closing keyword only if the change actually resolves the issue; otherwise describe the relationship.
4. Explain the problem or root cause in plain language when relevant. State the observed behaviour and its cause when supported by evidence; do not guess at a cause.
5. Describe the solution directly: what changed and its effect. Use short paragraphs for simple changes; use a list for distinct changes or numbered steps for a scenario when that makes them clearer. For a substantial change, a brief per-component or per-file breakdown may help; do not list every file by default.
6. Note related PRs or dependencies, known limitations, intentional behaviour changes, and follow-up work when relevant and confirmed. If checks are blocked by a dependency, explain that only when verified. Add screenshots or before-and-after examples for visual changes when available.
7. Mention tests added or updated when relevant, separately from tests actually run. Complete the template's checklist and verification sections honestly. Report only checks, platforms, and outcomes that are confirmed; leave unverified items unchecked or state that verification was not performed. Never invent issue numbers, links, screenshots, test results, or approval.
8. Re-read the draft for accuracy, redundant detail, and unnecessary filler. Do not copy wording or project-specific details from unrelated historical pull requests.

For a large or noisy change, include a short reviewer note when useful, such as which commits separate the fix from cleanup. Do not invent a review sequence or suggest hiding changes without a reason.

## Structure

Use the repository's template when present. Otherwise, adapt the following sections to the change; omit sections that do not apply rather than filling them with speculation:

- **Issue:** An accurate issue reference or brief problem statement.
- **Root cause:** Why the problem occurred, if known and relevant.
- **Solution description:** What changed and its effect.
- **Testing:** What was verified, and any important gaps.

For a straightforward change, one or two sentences per applicable section can be enough. For a larger change, explain the important parts without repeating the diff.
