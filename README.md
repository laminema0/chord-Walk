# Chord Walk

**A music theory toy you can play with.** Pick a chord and the boxes around it turn into the chords that can follow it, closest first. Each chord you add grows part of a small printed landscape, so every chord progression paints its own picture.

**Try it:** https://laminema0.github.io/chord-walk/

![Chord Walk](media/preview.png)

▶ **[Watch the 52-second demo, with sound](media/chord-walk-demo.mp4)**

## How it works

1. **Pick a starting chord.** It sets the key and opens one of eight worlds.
2. **The other boxes flip over** in a wave that spreads out from the one you clicked. They now show the chords that can come next. The closest matches sit nearest, and the farthest box is always a surprise with no notes in common.
3. **Every suggestion explains itself.** It shows its Roman numeral and job in the key (**V · Dominant**, **IV · Subdominant**, **vi · Relative minor**, **♭VII · Borrowed** …) and how the move sounds ("Root falls a fifth, the strongest move", "Two notes shared, a smooth step").
4. **Keep going.** The chord you're on is black and the one before it is grey. Tap the grey one to undo. **Play it** plays your whole progression back.

Each chord plays a soft kalimba-like pluck, made live with the Web Audio API. There's a mute button in the corner.

## The picture follows the harmony

Your first chord picks the world. After that, each chord grows the part of that world that matches its job in the key:

| First chord | World | Tonic (I) | IV / ii | V | vi | iii | Outside the key |
|---|---|---|---|---|---|---|---|
| C | Farm valley | farmhouse | wheat field | windmill | orchard | sheep | hot-air balloon |
| G | Mountains | great peak | pine wood | log cabin | alpine lake | eagle | snowfall |
| Am | Moonlit forest | birch grove | ferns | owl | fireflies | mushrooms | deer |
| F | Jungle | giant kapok | giant leaves | waterfall | vines | parrot | giant flower |
| Dm | Open sea | lighthouse | sailboat | whale | island | seagulls | leaping fish |
| Em | Desert | mesa | saguaro | stone arch | oasis | dunes | camel |
| E | Polar ice | iceberg | igloo | northern lights | frozen lake | penguins | snowfall |
| Bb | City | tower | row houses | Ferris wheel | canal | park trees | fireworks |

In minor keys the roles map the same way (i, iv, v/V/VII, III, VI). Playing the same job again grows that part again, up to three times.

Nothing pops in. Trees sprout and fill out, buildings rise out of the ground, water spreads, and animals walk, fly or sail in. Undo makes things sink back down. The light follows the music too. Minor chords bring dusk and then night, with a moon and stars. Two or more major chords raise the sun. A bold jump rolls in a storm.

The look is meant to feel like a small screen print: flat ink colours, a banded sky, paper grain and a thin paper margin.

## The theory, briefly

- **Key and numerals.** The first chord is the tonic (I, or i in a minor key). Every later chord is named by its scale step from there. Upper case means a major chord, lower case a minor one.
- **Closeness.** A suggestion scores higher when it shares more notes with the current chord, when its root falls or rises a fifth, and when it belongs to the key. Those are the moves that sound most natural.
- **The surprise.** The farthest box is always the best-scoring chord that shares no notes with the current one.

## Run it locally

It's a single HTML file with no build step and no dependencies. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Built with

Plain HTML, CSS and JavaScript. Canvas 2D draws the picture, the Web Audio API makes the sound, and the Web Animations API runs the card flips. Fonts are Bricolage Grotesque and Instrument Sans from Google Fonts.

## License

MIT © 2026 Amin Ranjbar
