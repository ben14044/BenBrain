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

## Git plugin

The `git` plugin contains `ben14044-branch-naming`, a skill for Ben's feature and hotfix branch naming convention.

After adding the marketplace, install it with:

```sh
copilot plugin install git@benbrain
```

## Pull requests plugin

The `pull-requests` plugin contains `ben14044-pr-style`, a skill for writing pull request titles and descriptions in Ben's style while following the target repository's template and rules.

After adding the marketplace, install it with:

```sh
copilot plugin install pull-requests@benbrain
```

Update it manually with `copilot plugin update pull-requests@benbrain` if automatic updates are not enabled.

## tk plugin

The `tk` plugin contains `ben14044-tk-build-feature`, a skill for Ben's feature-build workflow.

After adding the marketplace, install it with:

```sh
copilot plugin install tk@benbrain
```

## Repository layout

The marketplace catalog is in `.github/plugin/marketplace.json`. Plugins are under `plugins/dev`, with each skill in its own directory under the plugin's `skills` directory.

This repository does not currently have a license. Its public availability does not grant permission to reuse its contents.
