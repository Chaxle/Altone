# Third-party software and sounds

Altone contains the work listed here. The `licenses` folder has the texts of the licenses.

## Software

| What | Used for | License |
| --- | --- | --- |
| [Electron](https://www.electronjs.org) 45.8.2 | Runs Altone as a program | MIT |
| [Chromium](https://www.chromium.org) and its parts, including FFmpeg | Part of Electron | Several. `LICENSES.chromium.html` in the program's folder lists all of them |
| [LAME](https://lame.sourceforge.io) | Makes MP3 files | LGPL 2 |
| [wasm-media-encoders](https://github.com/arseneyr/wasm-media-encoders) 0.7.0 | Lets LAME run inside Altone | MIT |
| [IBM Plex Sans](https://github.com/IBM/plex) | The font | SIL Open Font License 1.1 |

Altone uses LAME without changes, as the file `wasm/mp3.wasm` from wasm-media-encoders 0.7.0. The source code of LAME and of wasm-media-encoders is at the links above. In the program, LAME is the separate file `js/lame.js`, so you can replace it with your own build.

## Recorded instruments

All recordings are released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). You can use them in any music, including music you sell, without credit. Thank you to the people who made them.

| Collection | By | Used for |
| --- | --- | --- |
| [VS Chamber Orchestra: Community Edition](https://github.com/sgossner/VSCO-2-CE) | Versilian Studios. Recorded by Sam Gossner and Simon Dalzell, samples cut by Elan Hickler of Soundemote | Orchestral strings, brass, and woodwinds, and the harp |
| [Versilian Community Sample Library](https://github.com/sgossner/VCSL) | Versilian Studios, Sam Gossner, and contributors | Pianos and other keys, strumstick, tenor saxophone, small winds, mallets, timpani, kalimba, and parts of the drum kits |
| [Virtuosity Drums](https://github.com/sfzinstruments/virtuosity_drums) | Versilian Studios. Played by Austin McMahon at Virtuosity Musical Instruments in Boston | Jazz drum kit |
| [Big Rusty Drums](https://github.com/sfzinstruments/karoryfer.big-rusty-drums) | Karoryfer Samples | Vintage rock kit |
| [Swirly Drums](https://github.com/sfzinstruments/karoryfer.swirly-drums) | Karoryfer Samples | Brushed drum kit |
| [Emilyguitar](https://github.com/sfzinstruments/karoryfer.emilyguitar) | Karoryfer Samples | Clean electric guitar |
| [Shinyguitar](https://github.com/sfzinstruments/karoryfer.shinyguitar) | Karoryfer Samples | Steel guitar |
| [Black And Green Guitars](https://github.com/sfzinstruments/karoryfer.black-and-green-guitars) | Karoryfer Samples | Hollow body guitar and muted guitar |
| [Growlybass](https://github.com/sfzinstruments/karoryfer.growlybass) | Karoryfer Samples | Electric bass |
| [Meatbass](https://github.com/sfzinstruments/karoryfer.meatbass) | Karoryfer Samples | Upright bass and bowed double bass |
| [Spanish Classical Guitar](https://github.com/freepats/spanish-classical-guitar) | FreePats | Nylon guitar |
| [Ganjo](https://github.com/sfzinstruments/ganjo) | itsclipping | Banjo |

For Altone, the recordings were mixed to mono, filtered, trimmed, matched in loudness, and saved as MP3.
