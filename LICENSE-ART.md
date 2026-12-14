# License of the HD art pack

> This is the upstream project's `LICENSE-ART.md`. In it, "this project" means the upstream project,
> JackRushante/DBZ-Super-Saiya-Densetsu-Rust. The Traditional Chinese edition added only the link to the
> v0.3.9 release in the first paragraph and the second item of the list below (marked "Added by the
> Traditional Chinese edition"); the rest is upstream's text as written.
>
> This repository holds the files of the Thai edition (DBZSSDTNBK, by the page แปลไทยเกมเก่า), which is
> built on the Traditional Chinese edition (DBZ-SSD-zhTW by Ming Liu, lming888). The Thai edition kept the
> Traditional Chinese edition's file as written above and added only the last section, "Added by the Thai
> edition".

The HD art pack (`hd-pack.zip`, a separate download of the upstream [v0.3.9 release](https://github.com/JackRushante/DBZ-Super-Saiya-Densetsu-Rust/releases/tag/v0.3.9)) is licensed under the
**Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License**
([CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)). The full legal text is at
<https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode>.

In short, you may share and adapt the art, if you:

- **give credit**: name this project, *Dragon Ball Z: Super Saiya Densetsu - SNES Decomp / Classic /
  Remastered, Rewritten in Rust* (<https://github.com/JackRushante/DBZ-Super-Saiya-Densetsu-Rust>), and
  say if you changed the art;
- **do not use it commercially**: no sale, no paid product or service, no monetised distribution;
- **share alike**: what you make from it is released under the same license.

What the license covers and what it does not:

- It covers the work made for this project: the redrawn pictures and the index files of the pack.
- Added by the Traditional Chinese edition: it also covers what that edition made from the pack or shows of
  it, passed on under this same license with the credit above:
  - the comparison picture of its installer (`installer/ui/hd/art_*.bmp`), which shows pictures of the pack
    in a screenshot of the game, cut and labelled but not redrawn;
  - the screenshots in its README (`docs/media/zh-tw-dialogue.png`, `docs/media/zh-tw-battle.png`),
    which show pictures of the pack in the running game, as they are;
  - its installer's side and header pictures (`installer/wizard.bmp`, `installer/header.bmp` and the files of
    the same names in `installer/ui/1x/` and `installer/ui/2x/`) and its program icon
    (`launcher/icon/app_icon.ico`): the Super Saiyan Goku in them is that edition's picture of his opening
    flight, redrawn with an AI image model (Google Gemini) from the pack's picture of normal Goku flying; the
    program only scaled, cut and laid it out. The speed lines behind him are AI-generated, and the title
    lettering is set in LXGW WenKai TC (SIL Open Font License 1.1).
- It does **not** grant any right over *Dragon Ball*, its characters, names or the original game, which
  belong to their owners (see the disclaimer in `README.en.md`). The art is a fan work made to follow the
  original game and the anime, and is shared for non-commercial use only.
- The code of the project is separate and is under the GNU General Public License v3.0 (`LICENSE`).

## Added by the Thai edition

What this repository's releases hold of the art, all under the same license, **CC BY-NC-SA 4.0**
(<https://creativecommons.org/licenses/by-nc-sa/4.0/>), with the credit above, for non-commercial use only:

- `hd-pack.zip` (release `dbzssd-hd-android-1.0TNBK`): the upstream HD art pack v0.3.9, passed on for the
  players of the Thai edition.
- The `art-override` pictures inside the Thai edition's app (`DBZSSDTNBK.apk`): the Traditional Chinese
  edition's adaptations of the pack, made by Ming Liu, passed on as they are. Each one is listed, with what was
  changed, in `art-override/LICENSE-ART.txt` inside the app.
- The Thai edition's own changes to those pictures (2026-11), made by the owner of the Thai patch:
  - `art-override/super-vegeta/gallery-fx-1118.png`: the eyebrows and the eyes recoloured to the Super
    Saiyan colours;
  - `art-override/mode7/1239827fe73e508f/t0_0.png`: the eyebrows recoloured to the Super Saiyan gold, and
    near-invisible stray pixels cleared;
  - `art-override/variants/battle-goku-ssj-019.png`: the eyes of the Super Saiyan Goku close-up straightened;
  - `art-override/bg/title-logo.png` and `art-override/mode7/plane-97e4df8800070192/`: the title logo in
    Thai (ดราก้อนบอล Z), drawn by the owner of the Thai patch in place of the pack's logo and its Mode 7
    plane.

The code of the app is under the GNU General Public License v3.0 (`LICENSE`); its changed source is in
`DBZSSDTNBK-source.patch` in each release. The Thai fonts in the app are under the SIL Open Font License;
their license files are inside the app.
