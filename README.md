# BenBrain

BenBrain is a collection of personal plugins for GitHub Copilot.

## C# plugin

The `csharp` plugin contains `ben14044-csharp-style`, a skill for applying Ben's C# and .NET MAUI formatting preferences. It follows repository rules and is intended to complement other implementation skills.

Install with GitHub Copilot CLI:

```sh
copilot plugin marketplace add ben14044/BenBrain
copilot plugin install csharp@benbrain
```

For automatic updates, enable `autoUpdate` on the `benbrain` entry under `extraKnownMarketplaces` in your Copilot CLI user settings. Global automatic updates must also be enabled. Otherwise, update manually:

```sh
copilot plugin update csharp@benbrain
```

If you already have a personal skill named `ben14044-csharp-style`, it takes precedence over the plugin's skill. Remove or relocate the personal copy if you want to use the plugin version.

## Repository layout

The marketplace catalog is in `.github/plugin/marketplace.json`. The C# plugin is in `plugins/dev/csharp`, with each skill in its own directory under `skills`.

This repository does not currently have a license. Its public availability does not grant permission to reuse its contents.
