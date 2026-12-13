[Türkçe](README.md) | **English**

# Zamanın Radyosu (Radio of Time)

Continuously playing ambient music generated from the current date and time.

**Live:** https://akm-8byte.github.io/zamanin-radyosu/

## How it works

- Music is not stored as audio files; it is generated in real time in the browser.
- A *seed* is derived from the local date and time. Everyone visiting at the same local time hears the same music, while every night is different from the previous one.
- Each hour's seed determines:
  - chords, motifs and tempo,
  - which instrument begins with a solo,
  - the order in which layers enter and leave,
  - where the silences occur.
- The character of the music changes throughout the day:
  - **Night (22–05):** Hijaz-flavored harmonic minor, reverberating piano, guitar, harmonica and ney. Long periods of silence.
  - **Dawn (05–08):** Major seventh chords, kalimba and flute, heartbeat-like drums and birds.
  - **Day (08–17):** Lo-fi drums, electric piano, kalimba, flute, bass and birds.
  - **Evening (17–22):** A return to minor, soft drums, electric piano and harmonica.
- The horizon scene changes with the time. The moon reflects its actual phase, and the waves respond to the music.

## Usage

- Tap the screen to start, and tap again to stop. The space bar also works.
- Move the mouse to reveal the volume control. Use the arrow keys to adjust the volume and M to mute.
- The website can be installed as a PWA. On Android, it continues playing with the screen off and shows controls on the lock screen.
- The **Share this moment** (Bu anı paylaş) button provides a link to that moment (e.g. `?an=2026-11-12T02:30`). Anyone opening the link can revisit that moment with exactly the same music.
- To test another time today, append `?saat=02:30` to the URL.

## Running locally

```bash
python -m http.server 8765
```

## Acknowledgments

- [Tone.js](https://tonejs.github.io/): Web Audio framework.
- Piano recordings: [Salamander Grand Piano](https://archive.org/details/SalamanderGrandPianoV3), Alexander Holm, CC BY 3.0.

Created by **Ahmet Kayra**. [GitHub](https://github.com/AKM-8byte) · [Instagram](https://instagram.com/ahmetkyrm) · [Web](https://akm-8byte.github.io/akmwebsite/)
