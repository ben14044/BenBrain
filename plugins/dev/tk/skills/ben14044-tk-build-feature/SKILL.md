---
name: ben14044-tk-build-feature
description: Use Ben Matthys's preferred tk build-feature workflow when preparing or requesting feature builds, including selecting app targets and naming builds from the feature branch.
---

## Preferences

- For a feature build, default to both Mobile and Studio unless Ben requests different targets.
- Set `-n` to the final component of the relevant feature branch. For example, `feature/ben14044/123ImproveSearch` uses `123ImproveSearch`:

  ```powershell
  tk build-feature -n 123ImproveSearch -p Mobile Studio
  ```

- Pass the shared name without `-Mobile` or `-Studio`; the command appends the target-specific suffix. The resulting app names must each fit the command's 60-character limit.
- Honour an explicitly requested name, targets, or platforms. If the intended feature branch or name is unclear, ask instead of guessing.
- Use `--android`, `--ios`, or `--windows` when specific platforms are requested. For Mobile, selecting any platform skips the unselected platforms; with no platform flags, all three are selected. Studio builds Windows regardless of these flags.

## Workflow

1. Run a feature build only when requested. It queues remote builds and uses checked-out branch names from the relevant local repositories, not uncommitted changes.
2. Inspect the relevant repository branches and worktree state. For Mobile and Studio builds, ignore `appmodule-design`: it is not included in the build. Check the other repositories in the build chain, and warn and ask if unrelated branches would be included or intended commits and branches are unavailable remotely. Do not commit or push without permission.
3. Use the feature branch's final path component as `-n`, and select the requested targets or the Mobile and Studio default. Do not add platform flags unless requested: the command's defaults apply when none are specified.
4. Run `tk build-feature` and report the actual outcome. Distinguish a queued or started build from a completed and successful build; do not claim artifacts or success without checking.
5. If credentials are needed, let Ben provide them securely; never request or expose tokens in the conversation.

Use `tk build-feature --help` to check current options when needed. Do not run a real feature build merely to inspect the command.
