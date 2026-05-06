# spectastic marketplace

A Claude Code plugin marketplace for spec-driven development tooling — skills, UIs, and adjacent utilities that make working with constitution / spec / plan / tasks / implement workflows tighter.

## Add this marketplace

```
/plugin marketplace add spectastic/marketplace
```

After adding, plugins below can be installed by name.

## Plugins

### [`spectastic-debugger`](https://github.com/spectastic/spectastic-debugger-skill)

Staff-engineer triage skill for SpecKit-style spec-driven development. Classifies defects by layer (constitution / spec / plan / cross-spec / implementation) and proposes the fix at the highest layer that needed to change. Produces a structured Triage Report.

```
/plugin install spectastic-debugger
```

Pinned to [`v0.1.1`](https://github.com/spectastic/spectastic-debugger-skill/releases/tag/v0.1.1).

## Updating a plugin's pin

This marketplace pins each plugin to a specific tag and SHA for reproducibility. To bump a plugin to a new release:

1. Cut the new tag in the plugin's own repo.
2. Update the `ref` and `sha` fields for that plugin in `.claude-plugin/marketplace.json`.
3. Commit and push to this marketplace repo.
4. Users can pick up the new pin with `/plugin marketplace update spectastic`.

## Adding a new plugin

1. Append a new entry to `plugins[]` in `.claude-plugin/marketplace.json`.
2. Required fields: `name`, `description`, `author`, `category`, `source` (with `source` type, `url`, `ref`, `sha`), `homepage`.
3. Source type `url` for plugins where `.claude-plugin/plugin.json` sits at the repo root; `git-subdir` if the plugin lives in a subdirectory.
4. Commit and push.
