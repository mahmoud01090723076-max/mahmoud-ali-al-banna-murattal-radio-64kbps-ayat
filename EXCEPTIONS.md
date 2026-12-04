# Exceptions log

## Level standard (applied 2026-12-04 to surahs 001-013)

Every file is brought to **-16.0 LUFS** with **one gain per master part-span**, measured on that span's own concatenated audio. True-peak ceiling is **-1.0 dBTP**; no limiter is ever used. A span whose peak blocks the gain stays where the ceiling puts it and is listed below. Intra-span dynamics are the recitation's own and are preserved: a span's files keep their relative levels, only the span moves.

Surah figures after the pass, measured on the concatenated stereo files of the repo:

| surah | files | 128k LUFS | 128k peak | 64k LUFS | 64k peak |
|---|---|---|---|---|---|
| 001 Al-Fatiha | 7 | -16.0 | -3.9 | -16.4 | -3.9 |
| 002 Al-Baqarah | 287 | -16.2 | -1.0 | -16.6 | -1.0 |
| 003 Al-Imran | 201 | -16.2 | -1.0 | -16.6 | -1.4 |
| 004 An-Nisa | 177 | -16.0 | -1.6 | -16.4 | -2.1 |
| 005 Al-Ma'idah | 121 | -16.1 | -1.4 | -16.5 | -1.6 |
| 006 Al-An'am | 166 | -16.2 | -1.0 | -16.6 | -1.4 |
| 007 Al-A'raf | 207 | -16.2 | -1.4 | -16.5 | -1.5 |
| 008 Al-Anfal | 76 | -16.0 | -2.4 | -16.4 | -1.9 |
| 009 At-Tawbah | 129 | -16.5 | -1.0 | -17.0 | -1.2 |
| 010 Yunus | 110 | -16.0 | -1.5 | -16.3 | -1.7 |
| 011 Hud | 124 | -16.3 | -1.0 | -16.8 | -1.6 |
| 012 Yusuf | 112 | -16.0 | -2.0 | -16.4 | -2.0 |
| 013 Ar-Ra'd | 44 | -16.0 | -1.3 | -16.4 | -1.5 |

The 64k copy of each file is encoded from its corrected 128k file and sits 0.4 to 0.5 LU lower, which is the established cost of the second encoding. 009 and 011 are 1.0 LU under target in 64k because their 128k side is already peak-bound at -16.5 and -16.3.

## Peak-bound spans (level under target because the peak ceiling wins)

| span | ayahs | level | peak | why it stays |
|---|---|---|---|---|
| 002 | 253-286 | -16.9 | -1.0 dBTP | +1.7 dB would put the peak at 0.0; the ceiling allows +0.7 |
| 003 | 153-200 | -16.7 | -1.0 dBTP | +0.7 dB would put the peak at 0.0; the ceiling allows +0.2 |
| 006 | 1-73 | -16.4 | -1.0 dBTP | ceiling-limited to +2.1 of the +2.5 needed |
| 007 | 142-206 | -16.6 | -1.4 dBTP | ceiling-limited to +0.4 of the +0.6 needed |
| 009 | 1-59 | -17.2 | -1.0 dBTP | at the ceiling already; no gain available |
| 011 | 1-60 | -16.7 | -1.0 dBTP | ceiling-limited to +0.6 of the +1.3 needed |

## The 11257556 split

Part 11257556 runs from al-Fatiha 1 to al-Baqarah 74 in one continuous recording, but its shipped files did not share one gain: surah 001 sat at -15.7 LUFS and al-Baqarah 1-74 at -29.2, a 13.5 LU step inside a single part. One gain for the part would have pushed surah 001 to about -4 LUFS, so the span is treated as two: 001 at -0.3 dB and al-Baqarah 1-74 at +13.2 dB.

The lift was tested before it was taken. Silence floor measured as the 15th percentile of 100 ms frame RMS, median across the span's files:

| | silence floor | speech | after the +13.2 |
|---|---|---|---|
| al-Baqarah 1-74 before | -71.1 dBFS | -34.4 dBFS | floor -58.4, speech -20.9 |
| surah 001 reference | -57.8 dBFS | -20.1 dBFS | unchanged |

Speech rose 13.5 dB and the floor rose 12.7 dB together, and after the lift the span sits within 1 dB of surah 001 on both measures. These are the **same transfer at lower gain**, not a different or noisier source, and the lifted floor at -58.4 dBFS is below the -55 dBFS limit. The full gain stands.

## Master repeats (in the official radio recording itself - shipped as recorded, not edited)

| file | what repeats | master timings |
|---|---|---|
| 002090.mp3 | "أن ينزل الله من فضله على من يشاء" said twice; the reciter pauses and repeats it before continuing "من عباده فباءوا بغضب" | first pass ends 436.6 s, repeat runs 438.6-453.6 s in part 11257521 (file starts at 416.61 s in that part) |
| 009037.mp3 | the ayah's own opening is repeated by the reciter before the ayah continues | shipped as recorded |

## Content fixes applied

| file | what was wrong | fixed |
|---|---|---|
| 001007.mp3 | ended before "ولا الضالين" | re-cut from the radio master (11257556), 13.45 s, -15.5 LUFS, peak -4.0 dBTP |
| 002178.mp3 | last word "أليم" was cut off | re-cut from the radio master (11257548), 44.89 s, ends "فله عذاب أليم" |
| 002196.mp3 | truncated after "أو صدقة": 30 of the ayah's 73 words | re-cut from the radio master (11257548), 77.01 s, ends "أن الله شديد العقاب" |
| 005000.mp3 | basmala file did not hold the basmala alone | re-cut from the radio master (11257523) |
| 006013.mp3 | missing "العليم" | re-cut from the radio master (11257522) |
| 007179.mp3, 007180.mp3 | boundary sat inside ayah 179 | both re-cut from the radio master (11257520): 179 is 958.25-993.10 s, 180 is 993.10-1010.65 s |
| 015000.mp3 (64k) | 253-byte header-only file, no audio | rebuilt from its 128k twin |
| 64k 002228, 002229, 002231, 002232, 002233 | truncated at 262144 bytes (32.74 s) | rebuilt from their 128k copies, durations now match |
