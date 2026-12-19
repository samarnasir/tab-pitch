# Tab Pitch

A live pitch tracker that runs in the browser. Point it at a browser tab, your whole computer's sound, an MP3 or MP4, or your mic, and it shows the note, how many cents off it is, and a scrolling pitch line against a piano keyboard.

Open it here: https://samarnasir.github.io/tab-pitch/

## What it does

Turn on a track and your mic together to sing along. Your line (amber) is drawn over the track's (blue), and a bar under the readouts says whether you're on the track's note and whether your line follows its shape. With a song file, the page reads the whole file first, so the graph shows the notes coming up before you get to them.

Record scores everything between Record and Stop: how much of the time you were on the same notes, your tuning, whether you stayed in the song's key, how well you followed the melody's rises and falls, and how far behind you were. It can also save a 1280x720 video of the graph, with sound, to download as MP4.

Newbie mode (the switch at the top) is for people new to singing. It gives live tips while you sing, like sing higher, sing lower or hold the note steadier, puts up a small cheer when you hold a note well or stay on the track's note, writes the meter readings in plain words, and adds a "Words to know" glossary with pictures for terms like octave, key and cents.

Pop out opens a small tuner window that stays above other apps. Full screen shows the whole keyboard from G1 to B6 with every key named.

## Browser support

Made for desktop Chrome or Edge. Capturing tab or system audio, the pop-out window and MP4 recording need them. Files and the mic also work in other browsers, and video falls back to WebM where MP4 recording isn't available.

On phones and tablets, open the song as a file (MP3 or MP4) and sing into the mic. Mobile browsers can't share other apps' sound, so the tab option is hidden there. Tap "Add to home screen" at the top to install it like an app: it opens full screen from its own icon, works offline once loaded, and keeps the screen on while listening. On iPhone and iPad the button shows the Share menu steps, since Safari has no install prompt.

When sharing tab audio, pick Entire screen and tick "Share system audio" to hear every app, or pick one tab. Wear headphones when singing along, or the mic hears the song too.

## How it works

Everything is in `index.html`, with no build step and no libraries. Pitch comes from the YIN method (de Cheveigné and Kawahara, 2002), with an extra check that stops it reading one or two octaves low on breathy voices. Nothing you play or sing leaves your computer.

To run it locally, serve the folder over HTTP, for example:

```
python -m http.server 5173
```

then open http://localhost:5173.
