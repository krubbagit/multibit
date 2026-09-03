# MultiBit Game Bundle Format

A `.mbgame` bundle is a portable, self-contained description of a game definition — its components,
the workflows that transform them, its world, its stories, and every asset byte those refer to.

This repository is the **specification**. It contains no code.

> **Version 1 is PROVISIONAL and in active development.** It is published so that it can be
> implemented against, and so that changes to it are visible rather than silent. Breaking changes
> bump `formatVersion`. See [§0.1](spec/game-bundle-v1.md#01-status).

## Start here

| | |
|---|---|
| **[spec/game-bundle-v1.md](spec/game-bundle-v1.md)** | The specification |
| **[schema/](schema/)** | Six JSON Schemas (draft 2020-12), one per bundle document, plus a hash manifest |
| **[examples/minimal/](examples/minimal/)** | A complete, valid bundle — synthetic, under 150 lines, unpacked |

Reading order for an implementer: [§3 the container](spec/game-bundle-v1.md#3-the-container) →
[§6 the documents](spec/game-bundle-v1.md#6-the-documents) →
[§10 validation rules](spec/game-bundle-v1.md#10-validation-rules), with
[`examples/minimal/`](examples/minimal/) open beside them.

## What it looks like

```
signal-noise-k4m9zt.mbgame   (zip)
├── manifest.json     versions, game identity, provenance, per-file checksums, warnings
├── game.json         turn model, theme, art direction, UI chrome
├── config.json       tags → components → levels → workflows → specs
├── world.json        maps → nodes, and placements
├── stories.json      story documents and where they play
├── assets.json       the asset registry
└── assets/
    ├── 9f8c….mp3     content-addressed by SHA-256
    └── 4e1a….png
```

## Three things that surprise people

- **Importing always creates a new game.** It never updates an existing one. Keys are re-minted on
  import, so a bundle has no identity that survives being read.
  ([§4.3](spec/game-bundle-v1.md#43-keys-do-not-survive-an-import--importing-always-creates-a-new-game))
- **Asset bytes are always in the bundle.** `sourceUrl` is a non-normative hint, and an importer
  must not fetch it. ([§8](spec/game-bundle-v1.md#8-assets))
- **The validation rules are split by who they bind** — six an importer must enforce, eight a
  producer must not violate — and the reference implementation currently enforces both sets on the
  way in. It says so rather than letting you find out.
  ([§10](spec/game-bundle-v1.md#10-validation-rules))

## Does it work?

**47 of 47** non-deleted games in the reference deployment's estate export cleanly, downloading and
hashing every asset byte — 629 distinct assets. That number is not an assertion in a document; it is
held by a test that runs against real data and fails when it moves.

One game had to be repaired first: it carried an enum value that no longer had a declared member,
and the format's validation rules refused to emit it. Which is what a validator is for.

## Licence

| | |
|---|---|
| The prose specification (`spec/`) | [CC BY 4.0](LICENSE) |
| The schemas (`schema/`) and the example (`examples/`) | [CC0 1.0](LICENSE-SCHEMAS) |

The schemas are CC0 so you can vendor them without licence friction, which is the whole reason they
are published. Neither licence grants any patent rights.

## Contributing

Issues are welcome, particularly:

- a place where the specification and an implementation disagree (say which you think is wrong);
- a rule you cannot evaluate from what is written here;
- an ambiguity you had to guess at.

The last of those is the most valuable. Every "obviously" left in this document is somewhere an
implementer will get it wrong.
