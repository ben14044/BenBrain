---
name: ben14044-branch-naming
description: Apply Ben Matthys's branch naming convention when choosing, suggesting, or creating a Git branch for development work. Use when preparing work that requires a branch or coordinating branches across repositories.
---

## Naming

- For regular feature work, use `feature/ben14044/<issueNumber><BriefIssueDescriptor>`.
- For a hotfix, use `hotfix/ben14044/<issueNumber><BriefIssueDescriptor>`.
- The issue number is digits only: do not include `#`. Immediately follow it with a short PascalCase descriptor, without a separator.
- When work covers multiple issues, choose one issue number for the branch; do not invent or combine numbers.
- When one piece of work spans multiple repositories, use the same branch name in each, even if the issue belongs to another repository.

Examples, using a fictional issue:

```text
feature/ben14044/123ImproveSearch
hotfix/ben14044/123ImproveSearch
```

## Workflow

1. Determine the issue number, whether the work is a hotfix, and a concise descriptor from the task context. Do not infer a hotfix solely because the work fixes a bug.
2. If no issue number is known, ask Ben what branch name to use before making changes. Do not invent an issue number; an explicitly supplied branch name is his answer.
3. If an issue number is known, construct the branch name using the convention above. Respect an explicitly requested branch name or repository-specific requirement.
4. Before creating or switching branches, inspect the current repository and worktree, choose the correct base, and preserve existing changes. Do not rename or switch an existing branch merely to enforce this convention.
5. For work across repositories, reuse the selected name and check each repository's state and base independently.
