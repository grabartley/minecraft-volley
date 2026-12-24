# ADR 0047: A rule over every arrow is an audit

- **Status:** Accepted
- **Date:** 2026-12-24

## Context

Some rules only make sense over the whole set of arrows or blocks: no two arrows share a recipe centre, every arrow has its own sprite, every block ends. A test of one arrow cannot prove them. A test that loops over the registry stops at the first offender, and passes if the registry is empty.

## Decision

Each such rule is an **audit**: a pure class in `arrow/` or `block/` that takes plain facts and names every offender. Its unit test plants a violation of each rule. A gametest runs it over the live registry. The recipe, block, text and effect gametests also check that the audit had real data to read. The gametest is named after the audit, such as `ArrowTextAuditGameTest`. The tag and sound audits run inside `ArrowFiringGameTest` and `ModSoundsGameTest`.

| Audit | Covers |
|---|---|
| `ArrowTagAudit` | Every arrow can be fired by vanilla weapons |
| `ArrowSoundAudit` | Impact sounds, REL-19 |
| `ArrowEffectAudit` | Effects against vanilla's tipped arrows and each other, REL-13 |
| `ArrowRecipeAudit` | Recipe centres, REL-14 |
| `BlockAudit` | How each block ends, and that it has no item, recipe or drops, REL-15 |
| `ArrowTextureAudit` | Sprites and flight textures, REL-18 |
| `ArrowTextAudit` | Names and descriptions, REL-20 |

## Consequences

An audit can only check what is written down. An arrow that applies a status effect declares it with `ArrowDefinition.applying`, and a block declares how it ends in `ModBlocks`.

Accepted drawback: the gametests catch a block that declares no ending, and a `StatusArrowEntity` that does not declare its effect. An effect applied any other way and left undeclared is not caught, so review has to catch it. The tag, sound and texture audits have no check that they saw anything.
