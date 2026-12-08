# 22 for S

A single-page birthday site: blow out the candles, make a wish, open the gift, then open 22 honey jars of letters whose first letters spell a hidden message.

- `index.html`: the whole site, one static file, no build step.
- `song.mp3`: the "Happy Birthday" track for the candle page (originally `the_mountain-happy-birthday-576570.mp3`). Keep its credit with its owner and check that its licence covers how you share this page. If it can't play, the page synthesises the public-domain melody.
- `voice.mp3` (optional): drop one next to `index.html` to unlock the voice note in the finale. Until then, `vercel.json` maps the missing file to `assets/no-voice.txt`, so nothing 404s.
- Preview shortcuts: `?wish` starts at the wish and `?jars` at the letters. localStorage key `sfor22` holds how many jars are open: set it to `21` to jump to the last letter, or clear it to start over.
