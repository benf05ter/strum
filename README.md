# Back Porch Band

A bluegrass backing band for practice, in one HTML file. Pick a tune, a key and a tempo, then choose how the band plays it.

Open `index.html` in a browser, or turn on GitHub Pages for this repo (Settings → Pages → deploy from `main`, root folder) to use it from your phone.

## What it does

- **Four players**: guitar, upright bass, mandolin and banjo, synthesized in the browser (no audio files, works offline).
- **Rhythm styles**: classic boom-chuck, driving breakdown, Monroe chop, Carter Family, old-time stringband, train shuffle, bluegrass blues, Texas swing, slow ballad, and four waltz styles for 3/4 tunes.
- **Mix your own**: each player has its own pattern menu (banjo rolls, mandolin chop or tremolo, walking bass and so on), plus swing and looseness sliders.
- **Bluegrass details**: bass runs into chord changes and a G-run at the end of each part, both switchable.
- **Any key, any speed**: transpose to all 12 keys, show chords as letters or Nashville numbers.
- **Practice tools**: loop any range of bars, speed up automatically each time through, count-in, metronome click.
- **Song library**: 28 traditional tunes, plus an editor for writing your own charts (saved in your browser).

## Chart format

One chord per bar, separated by spaces. Start a part with `[A]`. Two chords in a bar: `G-D`. Repeat the last bar: `%`.

```
[A]
G G C G
G G D G
```

## Layout

Everything lives in `index.html`: styles at the top, then the page, then the script (music basics, patterns and styles, song list, audio engine, scheduler, interface).
