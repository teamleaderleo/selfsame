# Selfsame

**Working title.** The name is provisional; the concept matters more than the label.

Selfsame is a Starsector mod concept about one ship becoming *your* ship over the life of a save.

The vessel is not defined only by a hull class, weapon loadout, or stack of permanent bonuses. It has a persistent lineage. It can be rebuilt, scarred, expanded, stripped down, reconfigured, damaged, recovered, and eventually become physically unlike the thing that began the campaign while still being treated as the same continuing ship.

The core fantasy is closer to a long-running engineering project than a conventional ship pack:

- acquire or recover a starting frame;
- use it in ordinary campaign play, including AI-controlled combat;
- let its actual history unlock or suggest authored reconstruction paths;
- discover compatible parts, machinery, techniques, and rare components during the campaign;
- rebuild the vessel in **the Hangar**;
- watch the new generation fight, learn what worked, and decide what it becomes next.

The ship should evolve differently in different saves because its opportunities and history differ, not because it rolls an endless pile of opaque stat affixes.

A reconstruction may change silhouette, modules, engines, role, system, armor scheme, flight capability, logistics, or other authored characteristics. Major changes should involve real tradeoffs and can close off other paths. A late-game vessel should feel *specific*, not merely maximally upgraded.

The design should work for players who enjoy fleet command and autofit/AI play as well as manual piloting. Building the ship and then watching whether the design actually works is part of the game.

## Identity

The interesting question is not whether every original plate survives. It is what makes a ship the same ship after repeated replacement.

Selfsame currently treats **lineage** as the persistent identity and each major physical reconstruction as a new **generation** of that lineage. That terminology is provisional too.

This leaves room for deliberate choices later such as continuing an old lineage after a radical rebuild or recommissioning the result as a genuinely new vessel.

## Influences and adjacent ideas

The concept overlaps with long-term ship progression mods, S-mod expansion, gacha-style upgrades, modular ships, salvage, and reconstruction systems, but the target is different: **the persistent individual vessel itself is the build.**

Useful design inspirations include the Ship of Theseus, palimpsests, ontogeny, historical reconstructed ships such as HMS *Zubian*, and the general idea that identity can persist through material change without requiring one sacred original component.

## Working-name notebook

`Selfsame` is the current repository/mod name. Alternatives worth retaining in case the tone changes:

- **Perdurance** — persistence through temporal stages; philosophically precise, colder tone.
- **Palimpsest** — repeated rewriting with traces of earlier forms; excellent reconstruction/scar metaphor.
- **Keelbound** — strong naval sound, though it implies a persistent physical keel more than the concept really does.
- **Ontogeny** — development of one individual over its lifetime; probably stronger as a system/design term than a public title.
- **Continuity** — direct and accurate, but generic.
- **Lineage** — clear persistent-history language, though broader than one ship.
- **The Same Ship** — dry, literal, and still strangely appealing.
- **Proteus** — mutable maritime mythology; probably better for an in-universe project or vessel name.
- **Ariadne** — the thread through changing forms; better internal symbolism than title.

## Current boundaries

This should be a real Starsector gameplay/content mod first. It should not require Preflight to keep campaign objects coherent. Ordinary Starsector APIs are preferred wherever they can express the mechanic correctly.

Cross-mod content, runtime intelligence, unusual compatibility integrations, and deeper Preflight Runtime support may become optional later. The base experience should stand on its own with first-party content.

No large faction or forty-hull content commitment is implied by this repository. A strong first vertical slice could be one reconstructible ship, one Hangar flow, and enough campaign/combat history to prove that save-specific development is actually fun.
