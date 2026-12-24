# WIP - NOT RELEASED: 1.0.12-dev.1

This branch is unfinished work towards 1.0.12. The latest released version is **1.0.11**, on `main` and tagged `v1.0.11`.

The file checks pass, but this version has **not been built or tested in game**.

## New packs

**Fauna of the Stone Age: Pinnipedia 1.0.0**

| Animal | Adult carcass | Pup carcass |
|---|---|---|
| Walrus | Huge | Medium |
| Japanese sea lion | Male large, female medium | Small |
| Bearded seal | Large | Small |
| Saimaa ringed seal | Medium | Small |
| Baikal seal | Medium | Small |

**Fauna of the Stone Age: Antilopinae 0.1.0**

| Animal | Adult carcass | Fawn carcass |
|---|---|---|
| Blackbuck | Medium | Small |

## What changed since 1.0.11

- Added carcasses for the animals above, using Butchering's generic models.
- Added the patches that make these animals butcherable.
- Added carcass names and weight descriptions to `lang/en.json`.
- The Pinnipedia animal patches switch off when the separate "Pinnipedia for Butchering" mod (`pinnipedbutchering`) is installed, so the two don't overlap.
- No C# changes. `modinfo.json` still says 1.0.11, so set the version before building.

## Checks so far

The assets were checked against Butchering 1.14.3 and the 23 FotSA packs current on 24/12/2026. All JSON files parse, and every patch finds its target.

## Still to do

- Build it.
- Test each new animal in game: pick up, put down, hang, skin, bleed and butcher.
- Check that adult walruses drop their tusks and male blackbucks drop their horns when skinned.
- Run a full test with all 23 packs installed.

### Sub-note: upstream issues in Pinnipedia 1.0.0

These are in the Pinnipedia pack itself, not in this mod. They were found by reading the pack's files and have not been confirmed in game. They are not fixed here.

1. **Seal pups drop adult hides.** `entities/animal/mammal/phocidae-baby.json` drops `pelt-raw-{gender}-{type}`, where the walrus and sea lion pups drop `pelt-raw-baby-{type}`. This affects the bearded, Saimaa ringed and Baikal seals.
2. **Female walrus hides can't be cut into normal hides.** `recipes/grid/hide.json` lists `male-odobenusrosmarus` twice (3 and 4 huge hides) for the pelt, raw and salted hides, and never lists `female-odobenusrosmarus`.

## Continuing this work

Anyone is welcome to continue from here. Please keep the existing credits intact.
