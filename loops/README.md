# Loops

Short band loops for the Engineer drills. `loops.json` lists the songs, and each part is one file named `<song>-<part>.mp3`.
Each file is the loop with 0.2 seconds of its own repeat added at both ends, so the app can cut a seamless loop from it. `T` is the loop length in seconds.

To add a song, add its part files and one line in `loops.json`. Part names the app knows: drums, bass, keys, guitar, strings, flute.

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
