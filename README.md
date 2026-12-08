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
