# Exceptions log

## Peak-bound surahs (loudness under the -16.0 LUFS target because the peak rule wins)

Measured on the concatenated stereo files of the live repo, EBU R128 integrated, no limiter used.

| surah | 128k LUFS | 64k LUFS | loudest true peak | why it stays |
|---|---|---|---|---|
| 002 Al-Baqarah | -17.20 | -17.10 | -1.4 dBTP | 0.4 dB of headroom; raising it further would push the peak past -1.0 |
| 003 Al-Imran | -17.60 | -18.10 | -1.2 dBTP | 0.2 dB of headroom. The number cannot improve without limiting, so it stays as it is; do not chase it |
| 004 An-Nisa | -17.40 | -17.80 | -1.3 dBTP | 0.3 dB of headroom; peak-bound |
| 005 Al-Ma'idah | -18.00 | -18.40 | -1.5 dBTP | 0.5 dB of headroom; peak-bound |

## Master repeats (in the official radio recording itself - shipped as recorded, not edited)

| file | what repeats | master timings |
|---|---|---|
| 002090.mp3 | "أن ينزل الله من فضله على من يشاء" said twice; the reciter pauses and repeats it before continuing "من عباده فباءوا بغضب" | first pass ends 436.6 s, repeat runs 438.6-453.6 s in part 11257521 (file starts at 416.61 s in that part) |

## Content fixes applied

| file | what was wrong | fixed |
|---|---|---|
| 001007.mp3 | ended before "ولا الضالين" | re-cut from the radio master (11257556), 13.45 s, -15.5 LUFS, peak -4.0 dBTP |
| 002178.mp3 | last word "أليم" was cut off | re-cut from the radio master (11257548), 44.89 s, ends "فله عذاب أليم" |
| 002196.mp3 | truncated after "أو صدقة": 30 of the ayah's 73 words | re-cut from the radio master (11257548), 77.01 s, ends "أن الله شديد العقاب" |
| 64k 002228, 002229, 002231, 002232, 002233 | truncated at 262144 bytes (32.74 s) | rebuilt from their 128k copies, durations now match |
| 006013.mp3 | ayah 13 ended at "وهو السميع", last word "العليم" cut off (5.98 s) | re-cut from the radio master (11257522, 209.00-216.95 s), 7.95 s, ends "وهو السميع العليم"; re-cut once more at the level-pass gain (10.55 dB), -20.7 LUFS |

## Level corrections (uniform gain pass, no limiter)

| surah | what was wrong | what was done |
|---|---|---|
| 006 Al-An'am | -18.00 LUFS, 1.0 LU above the -19.0 target. Not peak-bound: lowering the gain moves the peak down with it, so nothing blocked the correction | one uniform -1.0 LU pass over all 166 files: 128k now -19.00 LUFS with the loudest true peak at -2.2 dBTP, 64k -19.50 LUFS, peak -2.5 dBTP |

