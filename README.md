# Pokémon Red Rogue: play page

The public page for [Pokémon Red Rogue](https://github.com/JSsixtyfour/redrogue): https://jssixtyfour.github.io/redrogue-play/

Players pick their game (Pokémon Red, Blue or Yellow, US/Europe), drop in their own ROM, and
[Rom Patcher JS](https://github.com/marcrobledo/RomPatcher.js) (MIT, `rom-patcher-js/LICENSE`) patches it in the
browser. The same page converts a save from an earlier version. Nothing is uploaded.

## Publishing a version

This repo is static: GitHub Pages deploys the `main` branch root (Settings > Pages > Deploy from a branch,
`main`, `/ (root)`). In the Red Rogue repo:

1. `make public_patch ...` builds and proves the patches and the save converter for a frozen release candidate.
2. `make public_site PACKAGE=builds/public/RedRogue_<version>_<commit> NOTES="..."` copies them here
   (`patches/`, `save/`) and lists the version at the top of `builds.json`.
3. Commit and push this repo.

Never edit `builds.json`, `patches/` or `save/` by hand: the tool checks every file against its package's
hashes and never replaces a published file with different bytes.
