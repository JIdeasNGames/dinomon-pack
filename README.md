# Dinomon Pack

A self-updating Minecraft modpack (NeoForge 1.21.1) built around **Dinomon**: dig up fossils, revive dinosaurs and battle with them.

## Install (Prism Launcher)

1. Download `Dinomon-Prism.zip` from the latest release (or ask for it).
2. In Prism Launcher: **Add Instance → Import → select the zip**.
3. Launch. Before the game starts, the pack checks this repo and downloads anything new.

Every launch updates the pack automatically. There is nothing else to do.

## What's in it

- **Dinomon** and GeckoLib
- FTB Quests with a Dinomon quest chapter, plus FTB Ultimine (vein mining, hold `` ` ``)
- JEI, Jade, Xaero's Minimap and World Map
- Mouse Tweaks, Inventory Essentials, AppleSkin

## How it works

The pack uses the [packwiz](https://packwiz.infra.link/) format. `pack.toml` and `index.toml` list every file with its
hash; `mods/*.pw.toml` point to where each mod is downloaded from. The Dinomon jar itself lives in `dist/`.

## After installing
Fresh Animations (a resource pack that makes vanilla mobs move more naturally) is downloaded for you but Minecraft keeps resource packs off until you turn them on: Options > Resource Packs > move "Fresh Animations" to the right.

Distant Horizons draws far-away terrain and is demanding: if the game stutters, lower its quality in its settings (the button in Video Settings) or turn it off there.
