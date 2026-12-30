# WinkTiles — SFX & Audio Links Checklist

Curated starter sources for the game audio. The Pixabay links below open the asset page; download the MP3 there and host the file in this repository (or your own CDN) before using it as a production URL. Do not hotlink a Pixabay page as if it were an MP3 file.

## 1. Gameplay SFX

- [ ] **Tile Hit (Piano / Note):** [Acoustic piano note — Pixabay](https://pixabay.com/sound-effects/musical-klavier-hx27-271387/)
- [ ] **Game Over / Fail:** [Game Over — Pixabay](https://pixabay.com/sound-effects/musical-game-over-417465/)
- [ ] **Combo / Milestone (optional):** [Success achievement chime — Pixabay](https://pixabay.com/sound-effects/film-special-effects-success-340660/)

## 2. Jumpscare (Special Edition)

- [ ] **Jumpscare Screech / Noise:** [Jumpscare V3 — Pixabay](https://pixabay.com/sound-effects/horror-jumpscare-v3-335600/)

## 3. Background Songs (Optional MP3/OGG override)

- [ ] **Für Elise:** https://amclassical.com/mp3/amclassical_beethoven_fur_elise.mp3
  - Recording/source page: [A-M Classical piano downloads](https://amclassical.com/piano/)
  - License: Creative Commons Attribution (credit the source).
- [ ] **Moonlight:** https://amclassical.com/mp3/amclassical_moonlight_sonata_movement_1.mp3
  - Recording/source page: [A-M Classical piano downloads](https://amclassical.com/piano/)
  - License: Creative Commons Attribution (credit the source).
- [ ] **Cyber Beat:** [Cyberpunk background music — Pixabay](https://pixabay.com/music/beats-cyberpunk-background-276859/)

## Usage and licensing notes

- Pixabay assets are marked free to use under the Pixabay Content License on their respective asset pages. Review the license and any restrictions before shipping the game.
- A-M Classical states that its original recordings are available under a Creative Commons Attribution license. Include appropriate attribution in the game's credits.
- The two A-M Classical URLs above are direct MP3 endpoints. Pixabay entries are asset-page links, not direct MP3 URLs; download and self-host those files for reliable playback.
- Keep audio files in a dedicated directory such as `public/audio/` and reference them with stable paths (for example, `/audio/tile-hit.mp3`).
