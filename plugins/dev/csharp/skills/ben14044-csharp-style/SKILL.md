---
name: ben14044-csharp-style
description: Apply Ben Matthys's personal C# and .NET MAUI formatting preferences when writing, modifying, refactoring, or formatting C# code. Use alongside applicable repository rules and implementation skills.
---

Trigger phrases:
- "write or update C# code"
- "implement a .NET MAUI feature"
- "refactor this method"
- "match my code formatting"
- "format code in my style"

Non-Trigger phrases:
- "explain this code without changing it"
- "research an issue"
- "design a screen"

## Critical Rules

### Personal Preference, Not a Replacement for Repository Rules

- Apply these preferences to new or modified C# code. Follow explicit task instructions and applicable repository rules when they differ.
- Use applicable implementation skills as well; this skill concerns presentation, not architecture or behavior.
- Keep formatting scoped to the requested work. Do not reformat unrelated code or generated files.
- Formatting-only work must preserve behavior, evaluation order, condition grouping, and platform directives.

### EditorConfig and CI Formatting

- Before editing, inspect all applicable `.editorconfig` files, including inherited and nested settings, and apply them to every added or modified C# file. Repository rules take precedence over personal preferences.
- Check complete file headers against `file_header_template` and its diagnostic severity, including existing headers in modified files and headers in new test files.
- Run the repository's existing formatting and analyzer checks scoped to the changed files, including its CI-equivalent style check when available. Fix reported violations without reformatting unrelated files; report any checks that cannot run.

### Methods and Braces

- Prefer block-bodied methods, including short helpers that return a single expression. Keep concise lambdas where appropriate; do not mechanically expand lambdas or expression-bodied properties.
- Keep method and constructor declarations, including their parameter lists, on one line. This applies to production code and tests even when the declaration is long; do not wrap declarations to meet a preferred line length.
- Use braces for all control-flow blocks and put opening braces on their own lines.
- Keep file-scoped namespaces where supported by the repository.

### Object Initializers

- Expand dense initializers for controls, request objects, and action items onto separate lines, with one property per line.
- Expand collection initializers when entries are long or contain their own initializers.
- Short, easily scanned initializers can remain on one line. Do not expand everything mechanically.
- Preserve surrounding trailing-comma conventions.

### Calls and Conditions

- Keep straightforward calls and constructor expressions on one line, including `using` and `await using` declarations or statements. A `FileStream` constructor with several simple arguments should stay on one line; argument count and a roughly 120-character guideline are not reasons on their own to wrap it.
- Wrap genuinely complex calls, such as nested bindings, lambdas, or substantial configuration arguments, when that improves readability. Do not treat all calls with several arguments as complex.
- For wrapped Boolean conditions, place continuation operators at the beginning of the continued line. Preserve precedence and short-circuit evaluation.
- Keep short ternaries inline, or break after the condition while keeping both result expressions together on the next line: `? trueResult : falseResult;`. Do not split short result expressions across separate `?` and `:` lines. Reserve that layout for genuinely complex results.
- Prefer clear indentation over densely packed expressions; do not extract helpers or locals solely to alter formatting.

### Bindings, Lambdas, and Async Code

- For nested binding calls, keep the target property easy to spot, then indent the binding factory's lambda, mode, source, and converter arguments clearly. Use named arguments to clarify long configuration calls where supported.
- Preserve the current compiled-binding and source-generation patterns. Formatting is not a reason to migrate APIs or change binding modes.
- Keep simple value-returning and forwarding lambdas concise. Use block lambdas for multiple statements, branching, or error handling.
- Keep related event subscriptions together. Do not rename handlers or reorder setup and cleanup merely for visual consistency.
- Preserve `async`, `await`, cancellation, exception boundaries, and resource-disposal scopes exactly during formatting. Historical examples are evidence of layout, not permission to reintroduce blocking calls, obsolete APIs, or discarded tasks.

### Logical Spacing

- Leave a blank line after a guard clause before the main operation.
- Separate logical stages such as validation, dialog construction, user confirmation, persistence, and UI refresh.
- Keep closely related setup together, such as a control's initializer and its binding or event subscription.
- Use blank lines between distinct control-construction groups, not between every statement.

### Documentation and Existing Choices

- Format XML summaries using separate opening-tag, description, and closing-tag lines. Keep their wording concise and accurate.
- Do not add unnecessary comments or documentation merely to match a visual pattern.
- Preserve sensible existing choices of `var` versus explicit types, names, member order, and abstractions. Ben's history uses both type styles.
- Respect the target repository's encoding, line endings, indentation, and using-directive rules.

### Tests and Embedded Data

- Separate setup, the operation under test, and assertions with blank lines, without adding redundant phase comments.
- Prefer a local result followed by assertions when it makes a nontrivial operation easier to follow. Do not rewrite every simple assertion or introduce helper abstractions just for uniformity.
- Keep short theory data rows together; wrap genuinely complex rows when useful. Test method declarations always stay on one line, like production declarations.
- In new test data, prefer raw or verbatim strings when they avoid noisy escaping. In formatting-only changes, leave existing literal contents and fixture indentation unchanged.
- Keep test names and behavior intact; applicable test conventions still take precedence.

## Examples

These are original formatting examples, not application implementations.

```csharp
private static string GetDisplayName(string path)
{
    return Path.GetFileName(path);
}
```

```csharp
var entries = replaceExisting || currentEntries is null
    ? new List<string>() : new List<string>(currentEntries);

await using var output = new FileStream(path, FileMode.CreateNew, FileAccess.Write, FileShare.None, 4096, useAsync: true);
```

```csharp
if (attachment is null)
{
    return;
}

var label = new Label
{
    Text = attachment.Name,
    LineBreakMode = LineBreakMode.TailTruncation,
    VerticalOptions = LayoutOptions.Center
};
label.SetBinding(Label.TextColorProperty, nameof(TextColor));

var details = new VerticalStackLayout
{
    Spacing = 8,
    Children = { label }
};
```

```csharp
return isEnabled
    && attachment is not null
    && acceptedNames.Contains(attachment.Name);
```

## Workflow

1. Read the applicable repository instructions, `.editorconfig`, and nearby code.
2. Apply these preferences while implementing the requested change, rather than doing broad cleanup afterward.
3. Review the diff for dense initializers, compact method bodies, and missing logical spacing. Keep declarations and straightforward calls on one line, and keep short ternary results together.
4. For formatting-only changes, inspect a whitespace-insensitive diff and verify any expression-body conversions preserve semantics.
5. Run the existing scoped formatting, analyzer, and other relevant checks for code changes. Do not use a solution-wide formatter to enforce these preferences.

## Provenance and Maintenance

- These preferences reflect Ben's reviewed formatting choices and explicit feedback.
- Repeated patterns and explicit preferences carry more weight than isolated historical examples. Do not infer rigid rules from inconsistent historical spacing, copied scaffolding, or shared-author commits.
