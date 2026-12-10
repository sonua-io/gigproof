---
name: chord-chart
description: Write a chord chart for a song and show it typeset with the Gigproof tools. Use when someone asks for the chords of a song, wants a chart transposed, a capo position, Nashville numbers, or a song ready for their gig or for the Gigproof app.
---

# Chord chart

1. Write the song in ChordPro: `{title: …}`, `{artist: …}`, `{key: …}`, sections as `{start_of_verse}` / `{start_of_chorus}` (or a comment line such as `{c: Bridge}`), and chords inline before the syllable they fall on, e.g. `[G]Here I [D]stand`.
2. Get the harmony right before anything else. If you are not sure of a chord, say so in one line after the chart instead of guessing silently.
3. Lyrics: for songs still under copyright, do not reproduce the lyrics. Write the chords per line with a short cue of at most a few words, or use lyrics the person gave you or wrote themselves. Public-domain songs and the person's own songs can be written out in full.
4. Call `show_chord_chart` with the ChordPro text. Pass `transpose` or `capo` when the person asked for another key or a capo; the tool computes the shapes, so do not transpose by hand.
5. After the chart, give the two links the tool returns in one short line: one opens the song in the Gigproof app on iPhone or iPad, the other opens the free web editor on sonua.io, where it can be edited and saved as a PDF.

If the tool says it found no chords, the text had no chords in brackets or chord lines: fix the text and call it again.
