# The MultiBit Game Bundle Format

**Version 1 — PROVISIONAL**

---

## 0. Front matter

### 0.1 Status

**Version 1 of this format is provisional and in active development.** It is published so that a
third party can implement against it, and so that changes to it are visible rather than silent. It
is not frozen. Breaking changes bump `formatVersion` (§5), and every document in a bundle carries
the version it was written against.

What this means in practice: build against it, and expect the version number to do its job. A
change that would invalidate a bundle you can produce today will arrive as a new `formatVersion`,
not as a redefinition of this one.

### 0.2 What this document is

A `.mbgame` bundle is a portable, self-contained description of a **game definition** — its
components, the workflows that transform them, its world, its stories, and every asset byte those
refer to. This document specifies the bundle: its container, its documents, its identity rules, its
versioning, its validation rules, and the canonicalisation procedure used to check that a bundle
survives a round trip.

The reference implementation is the MultiBit game engine. Where this document and that
implementation disagree, that is a defect in this document; please report it.

### 0.3 Licence

| | |
|---|---|
| This document, and everything under `spec/` | **CC BY 4.0** — see [`LICENSE`](../LICENSE) |
| The JSON Schemas under `schema/`, and the example under `examples/` | **CC0 1.0** — see [`LICENSE-SCHEMAS`](../LICENSE-SCHEMAS) |

The schemas are CC0 so that you can vendor them into your own project without licence friction,
which is the entire reason they are published. No patent licence or non-assertion covenant is
granted by either.

### 0.4 Reporting issues

Open an issue on the repository this document ships in. Useful reports name the section, and — for
a disagreement between this document and an implementation — say which one you think is wrong.

---

## 1. Scope and non-goals

**In scope.** The bundle format: what a `.mbgame` file contains, what each field means, what makes
one valid, and what a conforming producer and a conforming importer each have to do.

**Not in scope, deliberately:**

- **Not a player.** Nothing here says how a game is rendered, animated, or made playable.
- **Not the engine.** Runtime semantics — what a workflow *does* when it runs, how inventories
  resolve, how a turn advances — are not specified here.
- **Not save state.** A bundle is a game *definition*. A player's progress, inventory, and history
  are a different thing entirely and appear nowhere in a bundle.
- **Not a transport or an API.** How a bundle gets from one place to another is up to you.

A bundle describes the game an author designed. It does not describe any play of it.

---

## 2. Conformance language

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are to be interpreted
as described in RFC 2119 and RFC 8174, when and only when they appear in all capitals.

### 2.1 The two binding parties

Requirements in this document bind one of two parties, and §10 is organised around the distinction:

- A **producer** writes bundles. A producer is conforming when everything it emits satisfies the
  rules addressed to producers.
- An **importer** reads bundles. An importer is conforming when it rejects everything the rules
  addressed to importers say it must reject.

The distinction matters because the two are asymmetric. **An importer that accepts more than it
must is not thereby non-conforming**, and loosening an importer is never a breaking change:
accepting more bundles cannot invalidate a bundle that already worked. A producer requirement is
the opposite — it is a promise about output, and relaxing one changes what consumers may see.

This is why §10 splits the validation rules by binding party rather than presenting one flat list
of MUSTs, and why §10.3 states plainly which producer rules the reference implementation *also*
enforces on the way in.

---

## 3. The container

### 3.1 The file

A bundle is a **ZIP archive** using the **deflate** compression method, conventionally named
`<game-key>.mbgame`.

The archive MUST contain these six entries at the archive root:

```
manifest.json     bundle and per-file versions, game identity, provenance, checksums, warnings
game.json         game-level settings, theme, art direction, UI chrome, turn model
config.json       tags, components, levels, workflows, specs, attributes, slots, UI elements
world.json        maps, nodes, placements
stories.json      story documents, playback chrome, location bindings
assets.json       the asset registry
```

and MAY contain entries under `assets/`, one per asset (§8). A bundle with no assets has no
`assets/` entries at all; that is valid, and [`examples/minimal/`](../examples/minimal) is one.

An importer MUST reject an archive missing any of the six documents.

### 3.2 Entry names

An entry name MUST NOT:

- contain a `..` path segment;
- begin with `/`;
- begin with `./`.

An entry name MUST be one of the six document names above, or begin with `assets/`. Anything else
MUST be rejected. Directory entries are permitted and carry no meaning.

Every file under `assets/` MUST have a corresponding entry in `assets.json`, and every entry in
`assets.json` MUST have its file (§8). An archive carrying an unclaimed file under `assets/` MUST
be rejected.

### 3.3 Document serialisation — normative

The round-trip check in §11 compares **bytes**. Serialisation settings are therefore part of this
specification and not an implementation detail. Every one of the six documents MUST be written as:

| | |
|---|---|
| Encoding | **UTF-8, no byte-order mark** |
| Line endings | **LF** (`\n`) |
| Indentation | **two spaces**, one level per nesting depth |
| Trailing newline | **exactly one**, at end of file |
| Member order | **declaration order** — the order given in §6 and in the schemas. Members are never sorted alphabetically |
| Null members | **omitted entirely.** A member whose value is null is not written. There is no `"field": null` anywhere in a bundle |
| Empty `ext` | **omitted entirely.** A conforming producer never writes `"ext": {}` (§9) |
| Empty arrays | **written.** `"assets": []` is present; an absent required array is a different thing from an empty one |
| Numbers | Invariant formatting; no exponent notation; no thousands separators. **Decimal scale is preserved as written** — `1.00` stays `1.00` and does not become `1` |
| String escaping | Only what JSON requires. `+`, `&`, `<`, `>`, `'` and non-ASCII characters are written **literally**, not as `\uXXXX` escapes |

An importer MUST NOT require these settings of an input it accepts — a bundle that parses as JSON
is a bundle — but a producer claiming §11 round-trip conformance MUST produce them, because §11
compares bytes.

### 3.4 What is *not* reproducible

`manifest.json` carries `provenance.generatedAt` (§6.1), which changes on every export. The
**archive bytes are therefore not reproducible across two exports of the same game**, even though
entry order and entry timestamps are fixed: a differing timestamp string compresses differently.

This specification makes **no claim** that exporting one game twice yields identical archives. The
claim it does make is §11's, and §11 removes `provenance` before comparing anything.

### 3.5 Intake limits — implementation-defined

An implementation **MAY** refuse a bundle on grounds of size: total request size, uncompressed
size, entry count, or compression ratio. **This specification fixes no values for any of these,**
and an implementation's limits are not a property of the format. A bundle rejected on size by one
deployment may be accepted unchanged by another.

The reference implementation reports such refusals with codes in an **`L-` family** (`L-1` … `L-5`,
covering request size, entry count, total uncompressed bytes, per-entry compression ratio, and
overall compression ratio). These codes are **deployment-defined**, are deliberately outside the
`V-` namespace whose membership §10 fixes, and their numeric thresholds are not published, because
publishing a threshold would make it a contract this document does not intend to create.

Implementers writing their own importer: measure every one of these on **bytes actually read**
through the entry streams. A ZIP central directory's declared sizes are supplied by whoever wrote
the archive, and an attacker writes archives too.

### 3.6 Reader failures — the `R-` family

Failures that occur before a bundle can be validated at all are reported by the reference
implementation with an `R-` code. They are published here so an implementer knows the shape of what
a user will meet first, and so a user interface can act on them instead of echoing a sentence.

| code | meaning | at fault |
|---|---|---|
| `R-1` | a required bundle document is absent | producer |
| `R-2` | a zip entry's path is not allowed (traversal, absolute, `./`) | producer |
| `R-3` | a zip entry is not part of a bundle: an unknown name, or a file under `assets/` that `assets.json` does not claim | producer |
| `R-4` | a document is not readable JSON, is not a JSON object, or carries a value the reader cannot interpret — including an enum value that is not a declared member | producer |
| `R-5` | `formatVersion` is missing, is not an integer, or is not recognised | producer |
| `R-6` | the upload is not a readable ZIP archive at all | producer |
| `R-7` | a value in the bundle is too long for a column **on this deployment** | **nobody — see below** |

`R-5` is separate from `R-4` because it is the one reader failure that is not a defect: it is what
"this bundle is from a newer version of MultiBit" looks like, and a user interface should say so
rather than "your file is broken".

**`R-7` does not mean the bundle is invalid.** It is a *deployment-capacity* rejection, not a format
violation. This specification imposes no maximum length on any string, so a bundle can be entirely
conforming and still carry a value wider than some particular importer's storage. The same file may
import unchanged elsewhere. An importer MUST NOT report a capacity limit of its own as a violation
of this specification.

---

## 4. Identity and keys

### 4.1 The key grammar

Every entity in a bundle carries a `key`. A key MUST match:

```
^[A-Za-z0-9_.:-]{1,64}$
```

and MUST be **unique across the entire bundle** — not merely within its document or its array. One
namespace, one key, one entity.

References between entities are made **by key**, never by position, index, or any internal
identifier. A reference MUST name a key the bundle defines (§10.1, V-1).

Component-level keys are conventionally `<component key>.l<level>` — for example
`iron-ore-k4m9zt.l1`. That is a convention of the reference implementation's key minter and not a
rule: an importer resolves references by exact string match and attaches no meaning to a key's
internal structure.

### 4.2 `builtin:` references

An asset reference MAY use the `builtin:` scheme — for example `builtin:rsc-types/story.png` or
`builtin:blank.png` — to name art that the *player* ships in its own distribution rather than art
carried in the bundle. What follows the scheme is a player-relative path with no leading `./` and no
leading `assets/` segment; how a player resolves it to a file of its own is up to the player.

A `builtin:` reference is exempt from V-1 and V-5: there is nothing in the bundle for it to resolve
to. A conforming player maps such a reference to its own art, or ignores it. A producer that has no
built-in art library will never emit one.

`builtin:` values are also exempt from the key grammar in §4.1 and from the ordinal substitution in
§11.

### 4.3 Keys do not survive an import — importing always creates a new game

**An importer mints its own keys.** The keys in a bundle are the mapping input that lets the
importer wire references up correctly; they are not identity that persists into the imported game.
After an import, every entity has a new key.

The consequence is the one most users meet first, so it is stated plainly:

> **Importing a bundle always creates a NEW game. It never updates an existing one.**

Importing the same bundle twice produces two independent games. There is no "re-import over the
top", no merge, and no notion of a bundle being *the same game* as one already present. If you need
that, you need something this format does not provide.

This is also why §11 exists: because keys are re-minted, a round trip cannot be checked by comparing
keys, so §11 replaces them with ordinals first.

---

## 5. Versioning

### 5.1 Two integers at two scopes

There is no semantic versioning here. There are two integers:

- **`formatVersion`**, an integer on `manifest.json`, versions the **bundle layout** — which
  documents exist and what the manifest means. It is currently **1**.
- **`specVersion`**, an integer on each document, versions **that document** independently. Each is
  currently **1**. The story document nested inside `stories.json` carries its own separate
  `specVersion` on its own line (§6.5).

Documents version independently, so the story format can change without touching the config format.

### 5.2 The compatibility rules

1. A reader that **does not recognise `formatVersion`** MUST reject the bundle.
2. A reader that recognises `formatVersion` but sees a **higher `specVersion`** on a document MUST
   **accept** it and skip constructs it does not recognise.
3. A `specVersion` bump is for **additive** change only. Anything that would invalidate an existing
   document bumps `formatVersion` instead, and takes a new `$schema` URN.
4. Because of rule 1, a `formatVersion` bump is expensive by design.

### 5.3 The six URNs

Each document declares its identity in a `$schema` member:

| document | URN | schema file |
|---|---|---|
| `manifest.json` | `urn:multibit:game-bundle:1` | [`game-bundle-1.schema.json`](../schema/game-bundle-1.schema.json) |
| `game.json` | `urn:multibit:game:1` | [`game-1.schema.json`](../schema/game-1.schema.json) |
| `config.json` | `urn:multibit:game-config:1` | [`game-config-1.schema.json`](../schema/game-config-1.schema.json) |
| `world.json` | `urn:multibit:game-world:1` | [`game-world-1.schema.json`](../schema/game-world-1.schema.json) |
| `stories.json` | `urn:multibit:game-stories:1` | [`game-stories-1.schema.json`](../schema/game-stories-1.schema.json) |
| `assets.json` | `urn:multibit:game-assets:1` | [`game-assets-1.schema.json`](../schema/game-assets-1.schema.json) |

### 5.4 `$schema` is a name, not a link — read this before you write a fetcher

A bundle document's `$schema` member holds a **URN**. It is an identity marker. It is **not**
retrievable, and an importer MUST NOT attempt to fetch it.

The JSON Schema files under `schema/` are the other way round: their own `$schema` is
`https://json-schema.org/draft/2020-12/schema`, and their `$id` is the URN of the document they
describe. So `urn:multibit:game-config:1` appears twice in two different roles — as the `$schema` of
a config document, and as the `$id` of the schema for config documents. That is intentional and it
is how a validator is pointed at the right schema.

### 5.5 The schemas are generated

The files under `schema/` are **generated** from the reference implementation's export types and
guarded by a hash manifest ([`schema/manifest.json`](../schema/manifest.json)); a change to a type
that is not reflected in a committed schema fails that implementation's build. They are therefore a
description of what the reference implementation actually emits, not a parallel document that can
drift from it.

They are CC0 (§0.3). Vendor them.

Where this prose and a schema disagree about a *field*, the schema is right — it is generated. Where
they disagree about a *rule*, this prose is right; schemas cannot express most of §10.

---

## 6. The documents

Field tables below describe what the reference implementation emits. Each is generated from the same
types as the corresponding schema.

Conventions used in the tables:

- **req.** — `Y` means the member is always present; `–` means it is omitted when it has no value
  (§3.3).
- A type given as *key* is a string holding another entity's key (§4.1).
- A type given as *asset* is a string holding an `assets.json` key, or a `builtin:` reference (§4.2).
- *enum* types are closed sets; see §7 and the schema for the member list.
- `ext` is an object (§9) and is omitted when empty; it is present on every document root and every
  entity below and is not repeated in each table.

### 6.1 `manifest.json` — `urn:multibit:game-bundle:1`

The only place provenance lives, which is what lets §11 strip exactly one object.

| member | type | req. | notes |
|---|---|---|---|
| `$schema` | string | Y | `urn:multibit:game-bundle:1` |
| `formatVersion` | integer | Y | currently `1`. **The manifest has no `specVersion`** — it carries `formatVersion` instead |
| `game` | object | Y | `{ key, name }` — the game's key and display name, duplicated here so a reader can identify a bundle without opening `game.json` |
| `files` | object | Y | one member per document, keyed by file name, in ascending ordinal order of the file name. Each value is `{ spec, specVersion, sha256 }`. **`manifest.json` does not list itself** |
| `provenance` | object | Y | `{ generatedAt, generator, sourceGameKey }` |
| `warnings` | array | Y | see §12; `[]` when there are none |

`files[*].sha256` is the lowercase hex SHA-256 of that document's bytes exactly as written
(§10.1, V-9).

`provenance.generatedAt` is an ISO-8601 UTC instant, second precision, `Z`-suffixed. It is the one
member that makes two exports of one game differ (§3.4).

`provenance.sourceGameKey` is the source game's **key**, never any internal identifier. A
third-party producer has no such identifier, so a field only one implementation could populate would
be a defect in the format.

### 6.2 `game.json` — `urn:multibit:game:1`

| member | type | req. | notes |
|---|---|---|---|
| `key` | key | Y | the game's key |
| `name` | string | Y | |
| `description` | string | – | |
| `coverAsset` | asset | – | |
| `turn` | object | Y | `{ mode, hoursPerTurn, secondsPerHour }`. `mode` is `"turnBased"` or `"realTime"` |
| `player` | object | – | `{ component }` — a component-**level** key naming the player |
| `theme` | object | Y | `{ cssVars, fontAsset }`, both optional |
| `art` | object | Y | `{ iconStyle, backgroundStyle, voiceStyle }` — authoring direction, so a foreign deployment can regenerate art |
| `ui` | object | Y | chrome; see below |

`ui.anchors` is **eight booleans** — `topLeft`, `topCenter`, `topRight`, `middleLeft`,
`middleRight`, `bottomLeft`, `bottomCenter`, `bottomRight` — each saying whether that HUD region
stacks vertically. There is no middle-centre region.

`ui.menus` is twelve booleans naming which menus the game offers: `buy`, `sell`, `build`, `quests`,
`research`, `achievements`, `collectibles`, `lore`, `inventory`, `crafting`, `stats`, `skills`.

`ui.menuAudio` is `{ asset, volume }`; `ui.charsPerSecond` is a text-reveal rate.
`ui.constructionAsset` is an optional asset key: one picture for the whole game, shown in place of a
component while it is being built. When it is absent, a player shows the component's own art.
`ui.ext` is the one `ext` in the format that is guaranteed to survive a round trip through the
reference implementation (§9).

**Note what is absent.** `game.json` carries no tenancy, ownership, audit, pricing, publication or
status fields, and neither does anything else in a bundle. That is rule V-4 (§10.2), and it is a
privacy requirement, not a tidiness one: a bundle leaves a multi-tenant store.

### 6.3 `config.json` — `urn:multibit:game-config:1`

Three top-level arrays: `tags`, `components`, `ui`.

**`tags[]`** — named quantities: experience, health, a faction's loyalty.

| member | type | req. | notes |
|---|---|---|---|
| `key` | key | Y | |
| `role` | string | – | a well-known role, from a closed vocabulary. An importer MAY bind a role to its own equivalent tag so an imported game keeps working mechanics. At most one tag per bundle may claim a role (V-11) |
| `name` | string | Y | |
| `group` | string | – | |
| `type` | enum `TagType` | Y | |

**`components[]`** — the things a game is made of: materials, gear, skills, locations, characters.

| member | type | req. | notes |
|---|---|---|---|
| `key` | key | Y | |
| `name` | string | – | |
| `description` | string | – | |
| `type` | enum `ResourceType` | Y | |
| `unique` | boolean | Y | |
| `iconAsset`, `thumbAsset` | asset | – | |
| `audio` | object | – | `{ asset, volume }` |
| `chapter` | string | – | |
| `tips` | any | – | opaque authoring JSON, carried verbatim |
| `scene` | any | – | opaque scene/layout JSON, carried verbatim. Deliberately untyped: the member set is open |
| `inventorySpace` | integer | – | |
| `attributes` | array | Y | component-scoped attributes (see below) |
| `levels` | array | Y | |

**`components[].levels[]`** — a component at one level of progression.

| member | type | req. | notes |
|---|---|---|---|
| `key` | key | Y | |
| `level` | integer | Y | |
| `name`, `description` | string | – | |
| `requiresUnlock` | boolean | Y | |
| `cap` | integer | Y | |
| `iconAsset`, `backgroundAsset` | asset | – | |
| `audio` | object | – | |
| `art` | object | Y | `{ iconPrompt, backgroundPrompt, iconSource, backgroundSource }`. The two `*Source` members are `ResourceImgSource` and are load-bearing at runtime |
| `attributes` | array | Y | |
| `slots` | array | Y | `{ key, tag, count }` inventory slots |
| `workflows` | array | Y | |

**`levels[].workflows[]`** — the verbs. Buying, crafting, travelling, opening.

| member | type | req. | notes |
|---|---|---|---|
| `key` | key | Y | |
| `name` | string | Y | |
| `type` | enum `WorkflowType` | Y | |
| `duration` | object | Y | `{ seconds, turns }` |
| `cooldown` | integer | Y | |
| `systemTrigger` | enum `SysTriggerType` | Y | |
| `requires` | object | – | an attribute gate: `{ attribute, value, operator }` |
| `autoExecute`, `autoComplete` | boolean | Y | |
| `autoAward` | boolean | – | |
| `handles` | key | – | the component this workflow acts on |
| `destination` | key | – | a **node** key, for travel |
| `audio` | object | – | |
| `specs` | array | Y | |

**`workflows[].specs[]`** — a workflow's inputs, outputs, costs and conditions. `role` says which.

| member | type | req. | notes |
|---|---|---|---|
| `key` | key | Y | |
| `role` | enum `SpecType` | Y | |
| `component` | key | – | a component-**level** key |
| `quantity`, `max` | integer | – | `max` above `quantity` makes the amount a range |
| `attribute` | key | – | a tag key or a role |
| `value` | integer | – | |
| `operator` | string | – | |
| `consumed` | boolean | Y | |
| `inventoryScope` | enum `WhichInventory` | Y | |
| `specificInventory` | boolean | Y | |
| `chance` | number | – | percentage; `100` means certain |
| `scaleFrom` | key | – | a component-level key the amount scales from |

**attributes** (on a component or on a level) — `{ key, tag, value, percent, style, max, sourceTag,
affectsTag, inputComponent, outputComponent }`. `tag` is genuinely optional: rows exist that carry
only an output-component rule. `style` is an integer with no named enum.

**`ui[]`** — HUD elements: `{ key, type, component, iconAsset, anchor, scale, label, sort }`, where
`type` is `UiElementType` and `anchor` is `UiLocationType`.

### 6.4 `world.json` — `urn:multibit:game-world:1`

**`maps[]`** — `{ key, name, description, parentMap, backgroundAsset, nodeStyle, fog, nodes }`.
`parentMap` is a map key, so maps nest.

**`maps[].nodes[]`** — places on a map: `{ key, type, name, description, x, y, component,
iconAsset, hideIcon, destination }`. `type` is `NodeType`; `x`/`y` are map coordinates;
`destination` is another node's key.

**`placements[]`** — what starts where. This is the array that puts a component into the world.

| member | type | req. | notes |
|---|---|---|---|
| `key` | key | Y | |
| `component` | key | – | a component-**level** key |
| `parent` | key | – | another placement's key; placements nest (a chest holds items) |
| `quantity` | integer | Y | |
| `inShop` | boolean | Y | |
| `uiGroup` | string | – | |
| `x`, `y` | integer | – | grid coordinates. **`-1` means "not placed"** |
| `scale` | number | – | |
| `node` | key | – | the node this placement sits on |

> **The unplaced sentinel is `-1`, never `0`.** `0` is a real grid cell. A producer that writes `0`
> for "no position" is placing the item in the top-left corner.

### 6.5 `stories.json` — `urn:multibit:game-stories:1`

**`stories[]`** — `{ key, component, doc, playback }`.

`doc` is the authoring document, carried **whole and verbatim** as JSON — never as a stringified
blob. It has its own `$schema` (`urn:multibit:story-doc:1`) and its own `specVersion`, versioned
independently of this format (§5.1). This specification does not describe its interior with one
exception: **the three references inside it that point at bundle entities are rewritten to keys** —
a layer action's target component-level, a text layer's workflow to open, and an asset alias's
URL — so a reader never has to resolve identifiers it cannot see. A reference that resolves to
nothing is written as null and reported as a `reference.dangling` warning (§12), never as a key the
bundle does not define.

`playback` is the chrome around a story: `{ aspectRatio, maxWidth, blockTaps, addBackground,
maxShows, hideSkip, hideTimeline, overlayBackground, layer, sceneAnchored, loop, exclusive }`, where
`loop` is `{ mode, count }` and `mode` is `StoryLoopMode`.

**`bindings[]`** — which story plays where: `{ key, location, story, autoPlay, sort }`. `location`
is a component-**level** key; `story` is the **component** key of the story's component. Both are
required and both must resolve (V-13).

### 6.6 `assets.json` — `urn:multibit:game-assets:1`

One array, `assets[]`. See §8.

| member | type | req. | notes |
|---|---|---|---|
| `key` | key | Y | what everything else in the bundle references |
| `path` | string | Y | the entry path inside the archive; always under `assets/` |
| `filename` | string | Y | a human file name. **Not** the archive path |
| `displayName`, `description` | string | – | |
| `kind` | enum `MediaType` | Y | coarse bucket |
| `mediaType` | string | Y | the real MIME type |
| `bytes` | integer | Y | length of the packaged bytes |
| `sha256` | string | Y | lowercase hex SHA-256 of the packaged bytes |
| `sourceUrl` | string | – | **non-normative**; see §8.3 |
| `prompt` | string | – | |
| `generation` | object | – | `{ instructions, overrides, voice }` — provenance for regenerating art on a foreign deployment |
| `tag` | string | – | |

---

## 7. Enums

### 7.1 Member names are contract

Every enum crossing the bundle boundary is written as a **string**, and **the member names are part
of this specification**. Renaming a member is a breaking change (§13).

This is deliberate, and the reason is worth stating: an integer enum makes a wrong value
indistinguishable from a valid one. A string that is not a declared member is self-evidently wrong,
and rule V-10 (§10.1) makes rejecting it mandatory.

### 7.2 The inventory

| enum | appears as | in |
|---|---|---|
| `TagType` | `tags[].type` | `config.json` |
| `ResourceType` | `components[].type` | `config.json` |
| `ResourceImgSource` | `levels[].art.iconSource`, `.backgroundSource` | `config.json` |
| `WorkflowType` | `workflows[].type` | `config.json` |
| `SysTriggerType` | `workflows[].systemTrigger` | `config.json` |
| `SpecType` | `specs[].role` | `config.json` |
| `WhichInventory` | `specs[].inventoryScope` | `config.json` |
| `UiElementType` | `ui[].type` | `config.json` |
| `UiLocationType` | `ui[].anchor` | `config.json` |
| `NodeType` | `maps[].nodes[].type` | `world.json` |
| `StoryLoopMode` | `stories[].playback.loop.mode` | `stories.json` |
| `MediaType` | `assets[].kind` | `assets.json` |

The turn model's `turn.mode` in `game.json` is a closed two-value set — `"turnBased"` or
`"realTime"` — spelled in lower camel case rather than as an enum member name.

### 7.3 Where the member lists are

**In the schemas**, as `$defs` entries with a string `enum`. They are not duplicated here on
purpose: the schemas are generated from the reference implementation's types and hash-guarded
(§5.5), so they cannot drift, whereas a hand-maintained table in prose can and eventually does.

To read the members of `SpecType`, open
[`game-config-1.schema.json`](../schema/game-config-1.schema.json) and look at `$defs.SpecType.enum`.

### 7.4 One warning about undeclared values

If you are implementing a producer over a store whose enum columns are integers, be aware of the
failure this rule exists to catch: an integer with no declared member, serialised by a
name-emitting converter, comes out as a **bare JSON number** — `"type": 44` where every other value
is `"type": "Craft"`. It is not a quoted numeral, so a check that only inspects strings will not see
it. Reject both shapes.

---

## 8. Assets

### 8.1 The bytes are always in the bundle

Every asset an entity references is **packaged in the archive**. A bundle is self-contained: an
importer never needs the network to read one, and a bundle that has lost its bytes is not a thinner
bundle, it is an invalid one.

### 8.2 Content-addressed paths

An asset's `path` MUST be `assets/{sha256}{ext}` — the lowercase hex SHA-256 of its bytes, plus a
file extension. `filename` stays human-readable and is what a user should see.

Two consequences follow, and both are enforced (§10, V-5 and V-14):

- Two entries with the same `sha256` MUST be the same entry. Byte-identical assets are
  **deduplicated at collection**: one entry, one path, and every reference to either points at the
  survivor. Producers must not emit one file twice under two keys.
- A path is claimed by exactly one `sha256`, and a `sha256` appears at exactly one path.

### 8.3 `sourceUrl` is non-normative

`sourceUrl` records where an asset came from on the producing deployment. It is a **hint** and
nothing more.

- An importer **MUST** verify each asset's `sha256` against the packaged bytes.
- An importer **MUST NOT** fetch `sourceUrl`. The bytes are already present; fetching a URL from an
  untrusted file is a request forgery waiting to happen.
- An importer **MAY** use `sourceUrl` only to skip an upload it can prove is redundant — for
  example when it already stores an object whose `sha256` matches.

Any deduplication or reference counting an importer does MUST be on the **hash**, never on the URL
string.

`assets.json` is the only document in a bundle permitted to contain an absolute URL, and `sourceUrl`
is the only member of it permitted to hold one (§10.2, V-3).

---

## 9. `ext` — the extension point

Every document root and every entity carries an optional `ext` object.

- `ext` is **free-form**. Producers SHOULD namespace their members to avoid collisions.
- `ext` is the **only** place in the format with open members. `additionalProperties` is `false`
  everywhere else, and an importer MUST reject an undeclared member outside `ext`.
- `ext` MUST be a JSON **object** wherever it appears (§10.1, V-8).
- **`ext` is omitted entirely when empty.** A conforming producer writes no `"ext": {}` (§3.3).

**An importer MAY accept and drop `ext` it has nowhere to store**, reporting an `ext.dropped`
warning (§12) rather than failing. That is what the reference implementation does today for most
entities; `game.json`'s `ui.ext` is the one that round-trips.

The practical consequence for a producer: **do not put anything in `ext` that your game needs to
survive a round trip through someone else's importer.** It is a channel for additional information,
not a place to hide required state.

---

## 10. Validation rules

Fourteen rules — six binding importers, eight binding producers — split by the party each
one binds (§2.1). The split is the substance of this
section: it says which rules an importer must enforce and which describe well-formed output.

### 10.1 (a) Importer rejection rules — normative MUST

**An importer MUST reject a bundle that violates any of these.**

| | rule |
|---|---|
| **V-1** | Every reference names a key the bundle defines. `builtin:` values are exempt (§4.2) |
| **V-2** | Every key matches `^[A-Za-z0-9_.:-]{1,64}$` and is unique across the whole bundle |
| **V-5** | Every `assets.json` entry has a packaged file whose SHA-256 and byte count match what it declares; every entry's `path` is under `assets/`; a `path` is not shared by entries with different `sha256`; a `sha256` is not emitted at more than one `path`; and every packaged file under `assets/` has an `assets.json` entry |
| **V-9** | Every `manifest.files[*].sha256` matches the bytes of the document it names, and every listed document was written |
| **V-10** | Every enum-typed value is a **declared member name**. An undeclared value fails; it is never passed through as a number or as a quoted numeral (§7.4) |
| **V-13** | Every `stories.json` binding names both a `location` and a `story`, and both resolve to defined keys |

These six are what stands between an importer and data it cannot honour. They also have an
externally visible consequence: the reference implementation's import endpoint returns these codes
in its error responses, so the strings are already a commitment made in code.

### 10.2 (b) Producer requirements — relaxable in a future `formatVersion`

**A well-formed producer MUST NOT emit any of these.** They are listed separately because they are
statements about output rather than gates an importer is obliged to keep forever, and a future
`formatVersion` may relax any of them.

| | rule |
|---|---|
| **V-3** | No absolute URL (`http://` or `https://`) appears anywhere outside `assets.json`, including inside carried-verbatim blobs such as `doc`, `scene`, `tips` and `cssVars`. Inside `assets.json`, only `sourceUrl` may hold one |
| **V-4** | No tenancy, ownership, audit, pricing, publication or status field appears anywhere. The excluded names are `organizationId`, `createdById`, `createdOn`, `lastModOn`, `definitionLastModOn`, `worldLastModOn`, `testGameStateId`, `price`, `isPublic`, `pubLvl`, `reqReview`, `reviewNotes`, `isTemplate`, `status` and `inventoryGuid`, matched by **name**, so a rename does not smuggle one through. Names inside a carried-verbatim blob are the author's and are not matched |
| **V-6** | No runtime-scoped attribute is present — an attribute bound to a live inventory rather than to the configuration. See §10.4 |
| **V-7** | No `status` member appears on any entity. Status left the format entirely, which is what makes it impossible for a deleted row to be present *as a row*. (The other half — a surviving row referencing a deleted one — is V-1's job, because a reference to a dropped row resolves to no key at all) |
| **V-8** | Every `ext`, wherever it appears, is a JSON **object** (§9). See §10.3 for the code you will actually see if you break this |
| **V-11** | A `role` (§6.3) is claimed by at most one tag in the bundle |
| **V-12** | Sibling entries in one array that tie on the content sort are complete duplicates and are not referenced distinctly. See §10.5 |
| **V-14** | No two `assets.json` entries share a `sha256` (§8.2) |

### 10.3 What the reference implementation actually enforces — read this

> **The reference implementation additionally enforces list (b) on import, and those checks may be
> relaxed later.**

This sentence is load-bearing. Its importer runs the same validator its exporter runs, so a bundle
violating V-3, V-4, V-7, V-11, V-12 or V-14 is **rejected on import today**, notwithstanding that
those rules bind producers.

Without saying so, this document would tell you V-12 is advisory and then reject your bundle for
violating it. Enforcing (b) inbound and *saying so* costs nothing, because loosening an importer
later is non-breaking by definition (§2.1).

**Two of the rules in (b) are exceptions, and neither will ever answer you with its own code.**

**V-6 is not enforced at all.** It is satisfied by construction — the reference exporter filters
runtime-scoped attributes out before a bundle is assembled, and its importer writes them back as
unscoped — so **no V-6 rejection exists and none should be inferred**. It is listed because it is a
real property of a well-formed bundle, not because anything checks it.

**V-8 is enforced, but a bundle that breaks it is refused as `R-4`.** Measured, not inferred:
a document whose `ext` is a string is refused by the reference implementation's deserializer, which
types every `ext` as a JSON object, **before** the validator runs. Feeding it a `game.json` with
`"ext": "not an object"` yields

```
R-4: unknown or invalid value "not an object" at game.json $.ext
```

and no `V-8` at all. V-8 is not dead — it fires on the in-memory path, where an already-parsed
bundle is handed over — but **no third party feeding a file will ever see a V-8 rejection**, and an
implementer building error handling should expect `R-4` here. The rule is listed under its own
number because it is a real requirement on producers; the code you get is `R-4`.

### 10.4 A note on V-6

The distinction V-6 draws is between *configuration* and *runtime*. An attribute attached to a
particular live inventory belongs to a play of the game, not to the game's definition, and a bundle
describes only the definition (§1). If your store does not make that distinction, V-6 costs you
nothing.

### 10.5 V-12 in detail — the tie rule

V-12 is the least self-evident rule here, and it is the one most likely to surprise a third-party
producer, so it gets its own section.

**What it is for.** Arrays in a bundle are ordered by **content**, not by key — because keys are
re-minted on import (§4.3), and an array ordered by key would re-order on every round trip. That
works as long as content order is *total*. Where two siblings tie on content and are nevertheless
distinguishable, the order between them is arbitrary, and a round trip may silently swap them. V-12
refuses that case at the source rather than letting §11 fail mysteriously later.

**The rule.** For each array, siblings that tie are examined:

1. If tied siblings **differ in any other content** — anything beyond their identity fields — that
   is a violation. The order between them is not determined by anything the format records.
2. If tied siblings are **complete duplicates**, that is allowed *unless* something in the bundle
   **references one of them by key**. If it does, the reference distinguishes entries the ordering
   cannot, and that is a violation too.

**The tie keys.** Two siblings tie when **every** field below is equal, comparing strings for exact
equality with a missing value treated as empty, and enums by member name. Where a field names
another entity, the *referent's* listed properties are compared, not the key.

| array | tie key |
|---|---|
| `config.tags` | `group`, `name`, `role`, `type` |
| `config.components` | `type`, `name`, `description`, `unique`, `chapter`, and the name and x/y of the node its first travel workflow leads to |
| `components[].levels` | `level`, `name` |
| `levels[].workflows` | `type`, `name`, the destination node's name, and the type and name of the component it handles |
| `workflows[].specs` | `role`; the referenced level's type, name and level number; `quantity`, `chance`, `max`, `inventoryScope`; the referenced attribute tag's name and role; `operator`, `consumed`, `specificInventory` |
| attributes (both scopes) | the tag's name and role; `value`, `percent`, `style`, `max`; the source tag's name and role; the affects tag's name and role; the input and output components' type and name |
| `levels[].slots` | the tag's name and role; `count` |
| `config.ui` | `anchor`, `sort`, `type`, and the referenced component's type and name |
| `world.maps` | `name` |
| `maps[].nodes` | `name`, `x`, `y` |
| `world.placements` | the referenced level's type, name and level number; the node's name, x and y; the placement's own `x`, `y`, `quantity`, `inShop`; the parent placement's equivalent identity; `scale`, `uiGroup` |
| `stories.stories` | the referenced component's type and name |
| `stories.bindings` | the location level's type, name and level number; `sort`; the story component's type and name; `autoPlay` |
| `assets.assets` | `filename`, `mediaType`, `sha256`, `displayName`, `description`, `kind` |

**This table describes the reference implementation's content sort.** It is published because the
implementation enforces V-12 on import (§10.3), and a rule a bound party cannot evaluate is not a
rule, it is a trap. The *field sets* are normative for anyone wanting to pass that importer today;
the comparison's ordering semantics — direction, how missing values sort — are implementation-defined
and not published, because only equality matters for a tie.

**The producer rule that needs none of this.** If you would rather not track the table:

> Never emit two siblings of one array that are identical except for their keys while referencing
> them distinctly, and never emit two siblings whose only meaningful difference is invisible to a
> reader comparing their displayed content.

Give the two workflows different names. That is almost always the real fix, and it is a better game
besides.

---

## 11. Canonicalisation and the round-trip claim

### 11.1 The claim

> A producer claiming round-trip conformance MUST satisfy: for any bundle `A` that its importer
> accepts,
>
> ```
> canon(A)  ==  canon(export(import(A)))
> ```
>
> byte for byte, for all six documents.

### 11.2 Scope of the claim — read before benchmarking

This is a claim about **canonicalised documents**. It is **not** a claim about archive bytes: §3.4
explains why two exports of one game are not byte-identical, and step 1 below removes the member
responsible before anything is compared.

It is also not a claim that keys survive; they do not (§4.3). Canonicalisation exists precisely
*because* they do not — without it, the round trip could only be checked across two deployments,
which is the case least likely to be run by anybody's tests.

### 11.3 The procedure

`canon` is:

1. **Strip provenance.** From `manifest.json`, remove `provenance`, remove `warnings`, and remove
   `sha256` from every member of `files`. Remove nothing else. In particular do **not** remove
   `assets[].sha256`, `assets[].sourceUrl`, or `ui.ext`.

2. **Do not re-sort anything.** The producer's array order **is** the order. This step is
   load-bearing: a canonicaliser that sorted arrays would hide exactly the ordering defects V-12
   exists to catch, and the comparison would pass while the format was broken.

3. **Replace keys with ordinals.** Collect the set of defined keys: the value of every `key` member
   anywhere in `game.json`, `config.json`, `world.json`, `stories.json` and `assets.json`, plus
   `manifest.game.key`. Values beginning `builtin:` are **not** keys and are excluded.

   Then walk the documents in the order

   ```
   game.json → config.json → world.json → stories.json → assets.json → manifest.json
   ```

   and within each document walk depth-first in member-declaration order (and array order). Every
   **string value** that is exactly equal to a defined key is replaced with `#N`, where `N` is
   assigned from `0` on **first encounter** during this walk and reused for every later occurrence
   of the same key.

   Note this substitutes *values*, wherever they appear — a key's definition and every reference to
   it become the same token, which is what makes the comparison independent of what the keys were.

4. **Serialise each document** using §3.3's rules and **compare bytes**.

### 11.4 Worked sketch

Given a `config.json` beginning:

```json
{
  "$schema": "urn:multibit:game-config:1",
  "specVersion": 1,
  "tags": [],
  "components": [
    { "key": "iron-ore-k4m9zt", "name": "Iron Ore", "type": "Material", "unique": false,
      "attributes": [],
      "levels": [ { "key": "iron-ore-k4m9zt.l1", "level": 1, "name": "Iron Ore", ... } ] }
  ]
}
```

and a `game.json` whose own `key` is `signal-noise-p2q8`, the walk visits `game.json` first, so
`signal-noise-p2q8` becomes `#0`. Then `config.json` yields `iron-ore-k4m9zt` → `#1` and
`iron-ore-k4m9zt.l1` → `#2`. Every later occurrence of `iron-ore-k4m9zt.l1` — in a spec's
`component`, in a placement, in a story binding — is also `#2`, in every file.

Re-import that bundle and re-export it. The keys are all different, and every `#N` is the same.

---

## 12. Warnings

A producer MAY report **warnings** in `manifest.warnings`. A warning means *the bundle is correct,
and something about the source was worth saying out loud*. Anything that would make the bundle
**wrong** is a validation failure instead (§10), never a warning. Holding that line is what keeps an
exporter from quietly becoming a data-quality gate while still refusing to lose anything in silence.

Each warning is `{ code, count, message, detail }`, where `detail` is an array of strings naming the
specific occurrences.

Warnings are informational. An importer MUST NOT reject a bundle because it carries warnings, and
MAY carry them into its own report. A producer MAY define its own codes; the codes the reference
implementation emits are:

| code | meaning |
|---|---|
| `legacy.locationConnections` | pre-navigation map edges were dropped |
| `legacy.componentGridCoords` | pre-layout grid coordinates on a component were dropped |
| `legacy.storyBackup` | a frozen legacy story backup was dropped |
| `reference.dangling` | a source row pointed at a missing or deleted row; the reference was written as null, or the row was dropped |
| `orphan.subtree` | live rows beneath a deleted ancestor were never reached |
| `asset.builtin` | a client-bundled relative art path was emitted under the `builtin:` scheme (§4.2) |
| `asset.registryHashMismatch` | a stored hash disagreed with the bytes actually fetched; the computed hash won |
| `asset.duplicateBytes` | byte-identical assets were collapsed into one entry (§8.2). Lossy: the non-surviving entries' `displayName`, `description`, `kind`, `prompt`, `generation` and `tag` are gone |
| `ext.dropped` | `ext` was accepted and discarded for want of anywhere to store it (§9) |
| `role.ambiguous` | the importing deployment had more than one tag for a role and bound one of them |
| `name.truncated` | a derived game name was longer than the importer's storage and was clamped |

---

## 13. Change process

### 13.1 What bumps `specVersion`

Additive change to one document, only. Adding an optional member; adding a member to an `ext`;
adding a new warning code. Readers of the older version keep working by skipping what they do not
recognise (§5.2 rule 2).

### 13.2 What bumps `formatVersion`

Anything that could invalidate a bundle that is valid today:

- adding, removing or renaming one of the six documents;
- changing the meaning of an existing member, or making an optional member required;
- **renaming or removing an enum member** (§7.1);
- changing the key grammar, the canonicalisation procedure, or a rule in §10.1;
- changing the serialisation rules in §3.3.

A `formatVersion` bump takes a new set of `$schema` URNs and, by §5.2 rule 1, is rejected outright
by every existing reader. It is expensive on purpose.

### 13.3 What is not a breaking change

- **Loosening an importer.** Moving a rule out of §10.1, or ceasing to enforce a §10.2 rule inbound,
  accepts strictly more bundles and cannot invalidate one that already worked (§2.1).
- **Adding a warning code.** Warnings are informational (§12).
- **Changing an implementation's intake limits** (§3.5). They were never part of the format.
- **Changing the wording of a message.** Only the codes are contract.

---

## Appendix A — the minimal example

[`examples/minimal/`](../examples/minimal) is a complete, valid bundle, unpacked into a directory.
It is synthetic: no real game, no assets, no URLs.

```
examples/minimal/
├── manifest.json
├── game.json
├── config.json
├── world.json
├── stories.json
└── assets.json
```

It is worth reading in full — it is under 150 lines — because it shows the shape of the rules above
better than prose does. In particular:

- **`assets.json` is `"assets": []` and there is no `assets/` directory.** A bundle need not carry
  any assets (§3.1).
- **`world.json` has `"maps": []` and `"placements": []`.** A game need not have a world.
- **There is no `ext` anywhere**, because nothing has any (§3.3, §9).
- **There is no `"description": null`.** `game.json` has no `description` member at all — null
  members are omitted, not written (§3.3).
- **`"secondsPerHour": 1.00` keeps its scale**, and does not appear as `1` (§3.3).
- **`manifest.files` lists five documents, not six** — the manifest does not hash itself (§6.1) —
  in ascending file-name order: `assets`, `config`, `game`, `stories`, `world`.
- **`config.json` shows the nesting** that the field tables in §6.3 describe flatly: one component,
  holding one level, holding empty `attributes`, `slots` and `workflows` arrays.
- **The keys** `minimal-000000a1`, `pebble-000000b1` and `pebble-000000b1.l1` show the `.l<level>`
  convention (§4.1) and satisfy the key grammar.

To validate it yourself, check each document against the schema its `$schema` names (§5.3).

---

## Appendix B — glossary

These are the format's public nouns. They are chosen to be readable, and they do not correspond to
the internal names of any implementation.

| term | meaning |
|---|---|
| **bundle** | one `.mbgame` archive: six documents plus asset bytes. A complete game definition |
| **game** | the top-level thing a bundle describes. Turn model, theme, UI chrome, and a pointer at the player |
| **component** | a thing in the game: a material, a piece of gear, a skill, a location, a character. The noun of the format |
| **level** | one step of a component's progression. Almost everything interesting hangs off a level rather than off the component: art, attributes, slots, and workflows |
| **workflow** | a verb. Buy, craft, travel, open. Has a duration, a trigger, and a list of specs |
| **spec** | one clause of a workflow: an input, an output, a cost, or a condition. Its `role` says which |
| **attribute** | a quantity attached to a component or a level — health, damage, experience — usually naming a tag |
| **tag** | a named quantity the game defines. A tag may claim a **role**, a well-known name an importer can bind to its own equivalent |
| **slot** | an inventory position on a level, restricted by tag |
| **map** | a place, holding nodes. Maps nest |
| **node** | a position on a map. A location, a shop, a doorway |
| **placement** | what starts where: a component-level placed on a node, in a shop, or inside another placement. Carries a quantity |
| **story** | an authored sequence, carried whole, with playback chrome beside it |
| **binding** | which story plays at which location |
| **asset** | one file — image, audio, video, font — with its bytes in the archive, addressed by its SHA-256 |
| **key** | a bundle-scoped identifier. Unique inside one bundle; gone after an import |
| **role** | a well-known name a tag may claim, so mechanics survive being imported somewhere else |
| **producer** | anything that writes bundles |
| **importer** | anything that reads them |
