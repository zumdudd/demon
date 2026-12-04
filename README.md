# ДЕМОН · ПОДМЕНЫШ

Two pixel **pets** that live on your Linux desktop. They sit on your screen, keep you company while you work, and **listen to your music**.

- **ДЕМОН** (*demon*) is the first pet. He studies every song and dances to it. A witness: the song is the main character, he is the one who feels it.
- **ПОДМЕНЫШ** (*changeling*) is the thing that took his place: a dark red copy that moves like Death Grips sounds. No smooth motion, only snaps, holds and cuts. It wears his shape, fakes his dances, and sometimes eats the fake.

## What they do
- **Live on your desktop:** their own small window, on top while you play games, and no messages from them while a game or fullscreen app is up.
- **Hear your music:** live through `cava` on PipeWire. They map each song after one play (sections, drops, mood) and react: hype arcs that detonate on the drop, a cute mask on cute-but-dark songs, a forgery mode for nightcore edits, hunts, rituals.
- **Coming in the next code drop** (running on ШУМ's PC, not in this repo yet):
  - **Drag them** anywhere; they walk home on the next song.
  - **Right-click:** once for the menu, twice to pin, three times for **ЛОВЕЦ ДУШ** (soul catcher): a hook tears the pet apart and its shadow stands over the pieces. Four endings. Body horror.
  - **МОРЕ:** with no music on, ПОДМЕНЫШ keeps moving to a song only it hears.
  - **ИЗГОЙ / КАНТРИ:** outlaw and country costumes for dark country and country songs (by Last.fm tags, or mark a song yourself).
- **Terminal dock (optional):** a strip that watches your prompt. It hooks into your terminal, so skip it unless you want that.

**▶ [The page: PV and all 20 scenes](https://zumdudd.github.io/demon/)** · flashing-light warning on entry, no-flash mode inside. The PV is 87 s, one song, eight genres, every frame from the real code. The track is a demo: the pets are made for live music.

<p align="center">
  <img src="media/gifs/hero-demon.gif" alt="ДЕМОН dancing" height="160">
  &nbsp;&nbsp;
  <img src="media/gifs/hero-podmenysh.gif" alt="ПОДМЕНЫШ snapping on the beat" height="160">
</p>

| | | |
|:-:|:-:|:-:|
| <img src="media/gifs/detonatsiya.gif" height="150"><br>**ДЕТОНАЦИЯ** · blows up on the drop | <img src="media/gifs/zarazhenie.gif" height="150"><br>**ЗАРАЖЕНИЕ** · takes his place | <img src="media/gifs/primanka.gif" height="150"><br>**ПРИМАНКА** · a cute mask on a dark song |
| <img src="media/gifs/poddelka.gif" height="150"><br>**ПОДДЕЛКА** · a sped-up forgery | <img src="media/gifs/past.gif" height="150"><br>**ПАСТЬ** · eats the copy of him | <img src="media/gifs/kadr.gif" height="150"><br>**КАДР** · «ВОТ ОНО.» this is it |

All 20 scenes are in `media/gifs/`. They are rendered by `tools/showcase-render-v2.py`, which runs the pet's own drawing code on a fake clock with a scripted song, so what you see is what it does on the desktop.

## Credits
- **Concept, art direction, every yay / nay:** ШУМ (shum) · [github.com/zumdudd](https://github.com/zumdudd)
- **Code:** written by Claude (Anthropic) from ШУМ's direction, session by session. See `CREDITS.md`.
- **Music** (`media/track/`): ШУМ × Claude, synthesized from scratch in Python (`tools/showcase-track-v3.py`), no samples.

## Runs on
Arch + GNOME (Wayland; the pet window runs under XWayland). First built on Linux Mint (Cinnamon, X11). Python 3 + GTK3 + cairo, PipeWire + `cava`. Built for one PC; expect to adapt paths.
Map of the code: `lib/zarya/INDEX.md` · history: `CHANGELOG.md` · structure: `MODULES.md`.

## License
**Mods welcome.** Use it, change it, make your own version, even sell it. Credit ШУМ and keep your version open.
Code: GNU GPL v3 (`LICENSE`). Characters, art and music: CC BY-SA 4.0 (`LICENSE-ART.md`).
Copies taken before 2026-11-20 keep MIT / CC BY 4.0.
Terms, obligations and enforcement: `LEGAL.md`.
