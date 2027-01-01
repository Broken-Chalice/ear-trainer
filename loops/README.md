# Loops

Short band loops for the Engineer drills. `loops.json` lists the songs, and each part is one file named `<song>-<part>.mp3`.
Each file is the loop with 0.2 seconds of its own repeat added at both ends, so the app can cut a seamless loop from it. `T` is the loop length in seconds.

To add a song, add its part files and one line in `loops.json`. Every song needs parts called drums and bass. Other part names can be anything listed in `SRC` in index.html. `new: 1` marks songs that the test run plays first.

## Where the sounds come from

The tunes were written for this app. They are played with single-note recordings that their authors released under CC0 1.0 (public domain), plus electronic sounds made in code.

| Instrument | Original recordings |
| --- | --- |
| Drums | Versilian Studios and Karoryfer Samples, https://github.com/sfzinstruments/virtuosity_drums |
| Electric bass | Karoryfer Samples, https://github.com/sfzinstruments/karoryfer.black-and-blue-basses |
| Guitar | FreePats, https://github.com/freepats/spanish-classical-guitar |
| Piano | Versilian Studios, https://github.com/sgossner/VCSL |
| Strings, flute | Versilian Studios, https://github.com/sgossner/VSCO-2-CE |

The notes were taken from the `@kition/resource-instruments-*` packages on npm, which carry the same CC0 licence.

## The synth and drum machine songs

The songs marked `new` in `loops.json`, and the `hits-*.mp3` drum kits, were made with:

| Sound | How it was made |
| --- | --- |
| Synths | [Surge XT](https://surge-synthesizer.github.io/) 1.3.4, a free, open source synth (GPL 3). Every sound was set up from its blank patch. No factory presets, wavetables or samples were used. The licence covers the program, and no part of the program is in this repository, only audio made with it. |
| Electronic drum kits | Worked out in code. No samples. |
| Acoustic drums, electric bass, guitar, piano, strings, flute | The CC0 recordings in the table above |

Parts are dry (no reverb, echo or compression), because the drills add those.
