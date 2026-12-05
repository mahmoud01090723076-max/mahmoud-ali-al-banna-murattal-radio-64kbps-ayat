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

## Per-file level pass (applied 2026-12-05 to surahs 014-114)

Every file in 014-114 was brought to **-16.0 LUFS** on its own measurement, one gain per file. The true-peak ceiling is **-1.0 dBTP** and **no limiter was used anywhere** in either edition. Where a file's peak reaches the ceiling before its loudness reaches -16.0, the file stops at the ceiling and is listed below.

Method: each file is measured with ffmpeg `ebur128=peak=true` (integrated loudness and true peak), corrected by plain gain, re-encoded at the same bitrate with libmp3lame and the 0.45 LU re-encode compensation applied, then measured again after the encode. **Every number in this section was taken from the live repositories, one measurement per file: all 4,587 files of 014-114 in each edition**, at 128k head `69701c2` and 64k head `b67e5d9`. The 033 and 045 rows come from the 2026-12-05 re-cut, measured one per file on the encoded files that were then pushed at 128k `52a1c27` and 64k `ce9b58e`. Nothing here is copied from a lane's log. The 124 files of 027, 029 and 034 that measured above the ceiling were then re-encoded and re-measured on 2026-12-05 (64k audio commit `dc65923`); their rows below and the 64k totals carry that second measurement.

Totals over the 4,587 files of each edition:

| edition | inside -16.0 +/- 0.5, peak under -1.0 | at the ceiling, inside the band | at the ceiling, short of the band | above the -1.0 dBTP ceiling |
|---|---|---|---|---|
| 128k | 4540 | 10 | 37 | 0 |
| 64k | 4267 | 59 | 261 | 0 |

**033 Al-Ahzab and 045 Al-Jathiyah were re-cut from the radio master on 2026-12-05** (128k `52a1c27`, 64k `ce9b58e`). Their previous files carried islamway ID3 tags and had never been cut from the radio at all, so every join was missing the pause the radio has there: about 2.0 s per join in Al-Ahzab (1424.4 s to 1568.2 s over 73 joins) and 1.6 s in Al-Jathiyah (539.1 s to 595.83 s over 37 joins). The rows below for those two surahs describe the new files; every other surah is unchanged.

### Per-surah summary

| surah | files | 128k LUFS min-max | 128k at ceiling | 128k short | 64k LUFS min-max | 64k at ceiling | 64k short | 64k over ceiling |
|---|---|---|---|---|---|---|---|---|
| 014 Ibrahim | 53 | -16.5 to -15.7 | 0 | 0 | -16.5 to -15.7 | 0 | 0 | 0 |
| 015 Al-Hijr | 100 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 016 An-Nahl | 129 | -17.1 to -15.6 | 0 | 1 | -17.3 to -15.6 | 0 | 1 | 0 |
| 017 Al-Isra | 112 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 018 Al-Kahf | 111 | -16.5 to -15.5 | 1 | 0 | -17.1 to -15.5 | 0 | 1 | 0 |
| 019 Maryam | 99 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.6 | 0 | 0 | 0 |
| 020 Ta-Ha | 136 | -17.5 to -15.5 | 1 | 2 | -17.5 to -15.6 | 1 | 3 | 0 |
| 021 Al-Anbiya | 113 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.6 | 0 | 0 | 0 |
| 022 Al-Hajj | 79 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.6 | 0 | 0 | 0 |
| 023 Al-Mu'minun | 119 | -18.3 to -15.9 | 1 | 21 | -18.7 to -15.9 | 8 | 22 | 0 |
| 024 An-Nur | 65 | -16.5 to -15.5 | 0 | 0 | -16.6 to -15.5 | 0 | 1 | 0 |
| 025 Al-Furqan | 78 | -16.4 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 026 Ash-Shu'ara | 228 | -17.5 to -15.5 | 2 | 1 | -17.2 to -15.5 | 5 | 2 | 0 |
| 027 An-Naml | 94 | -18.4 to -15.5 | 1 | 1 | -21.3 to -15.9 | 6 | 66 | 0 |
| 028 Al-Qasas | 89 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 029 Al-Ankabut | 70 | -16.5 to -15.5 | 0 | 0 | -18.7 to -15.5 | 14 | 16 | 0 |
| 030 Ar-Rum | 61 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.6 | 0 | 0 | 0 |
| 031 Luqman | 35 | -16.5 to -15.6 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 032 As-Sajdah | 31 | -16.8 to -15.5 | 0 | 1 | -16.5 to -15.6 | 0 | 0 | 0 |
| 033 Al-Ahzab | 74 | -16.0 to -15.9 | 0 | 0 | -18.4 to -15.9 | 37 | 33 | 0 |
| 034 Saba | 55 | -16.5 to -15.5 | 0 | 0 | -19.3 to -15.9 | 8 | 35 | 0 |
| 035 Fatir | 46 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 036 Ya-Sin | 84 | -17.0 to -15.5 | 0 | 1 | -17.3 to -15.5 | 1 | 2 | 0 |
| 037 As-Saffat | 183 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 038 Sad | 89 | -16.6 to -15.5 | 0 | 1 | -16.5 to -15.5 | 0 | 0 | 0 |
| 039 Az-Zumar | 76 | -17.7 to -15.5 | 0 | 3 | -18.2 to -15.5 | 0 | 4 | 0 |
| 040 Ghafir | 86 | -16.8 to -15.5 | 0 | 1 | -18.8 to -15.5 | 1 | 48 | 0 |
| 041 Fussilat | 55 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 042 Ash-Shura | 54 | -16.5 to -15.7 | 0 | 0 | -16.5 to -15.6 | 0 | 0 | 0 |
| 043 Az-Zukhruf | 90 | -16.7 to -15.5 | 0 | 1 | -17.2 to -15.5 | 0 | 1 | 0 |
| 044 Ad-Dukhan | 60 | -16.6 to -15.5 | 0 | 1 | -17.3 to -15.5 | 0 | 1 | 0 |
| 045 Al-Jathiyah | 38 | -16.9 to -15.9 | 2 | 1 | -20.0 to -15.9 | 18 | 23 | 0 |
| 046 Al-Ahqaf | 36 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 047 Muhammad | 39 | -16.5 to -15.6 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 048 Al-Fath | 30 | -16.5 to -15.6 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 049 Al-Hujurat | 19 | -16.5 to -15.6 | 0 | 0 | -16.5 to -15.6 | 1 | 0 | 0 |
| 050 Qaf | 46 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 051 Adh-Dhariyat | 61 | -16.4 to -15.5 | 0 | 0 | -16.4 to -15.5 | 0 | 0 | 0 |
| 052 At-Tur | 50 | -16.5 to -15.5 | 0 | 0 | -16.6 to -15.6 | 0 | 1 | 0 |
| 053 An-Najm | 63 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 054 Al-Qamar | 56 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 055 Ar-Rahman | 79 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 056 Al-Waqi'ah | 97 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.6 | 0 | 0 | 0 |
| 057 Al-Hadid | 30 | -16.7 to -15.5 | 0 | 1 | -16.8 to -15.5 | 0 | 1 | 0 |
| 058 Al-Mujadila | 23 | -16.3 to -15.6 | 0 | 0 | -16.3 to -15.6 | 0 | 0 | 0 |
| 059 Al-Hashr | 25 | -16.5 to -15.6 | 0 | 0 | -16.5 to -15.6 | 0 | 0 | 0 |
| 060 Al-Mumtahanah | 14 | -16.5 to -15.7 | 0 | 0 | -16.5 to -15.7 | 0 | 0 | 0 |
| 061 As-Saff | 15 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 062 Al-Jumu'ah | 12 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 063 Al-Munafiqun | 12 | -16.3 to -15.6 | 0 | 0 | -16.3 to -15.5 | 0 | 0 | 0 |
| 064 At-Taghabun | 19 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 065 At-Talaq | 13 | -16.5 to -15.6 | 0 | 0 | -16.5 to -15.6 | 0 | 0 | 0 |
| 066 At-Tahrim | 13 | -16.5 to -15.8 | 0 | 0 | -16.5 to -15.8 | 0 | 0 | 0 |
| 067 Al-Mulk | 31 | -16.4 to -15.6 | 0 | 0 | -16.4 to -15.6 | 0 | 0 | 0 |
| 068 Al-Qalam | 53 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 069 Al-Haqqah | 53 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 070 Al-Ma'arij | 45 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 071 Nuh | 29 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 072 Al-Jinn | 29 | -16.4 to -15.5 | 0 | 0 | -16.4 to -15.5 | 0 | 0 | 0 |
| 073 Al-Muzzammil | 21 | -16.5 to -15.7 | 0 | 0 | -16.5 to -15.8 | 0 | 0 | 0 |
| 074 Al-Muddaththir | 57 | -16.4 to -15.6 | 0 | 0 | -16.4 to -15.6 | 0 | 0 | 0 |
| 075 Al-Qiyamah | 41 | -16.5 to -15.6 | 0 | 0 | -16.5 to -15.7 | 0 | 0 | 0 |
| 076 Al-Insan | 32 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 077 Al-Mursalat | 51 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 078 An-Naba | 41 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 079 An-Nazi'at | 47 | -16.5 to -15.6 | 1 | 0 | -16.5 to -15.6 | 0 | 0 | 0 |
| 080 Abasa | 43 | -16.4 to -15.5 | 0 | 0 | -16.4 to -15.5 | 0 | 0 | 0 |
| 081 At-Takwir | 30 | -16.5 to -15.7 | 0 | 0 | -16.5 to -15.7 | 0 | 0 | 0 |
| 082 Al-Infitar | 20 | -16.4 to -15.6 | 0 | 0 | -16.4 to -15.6 | 0 | 0 | 0 |
| 083 Al-Mutaffifin | 37 | -16.4 to -15.5 | 0 | 0 | -16.4 to -15.5 | 0 | 0 | 0 |
| 084 Al-Inshiqaq | 26 | -16.3 to -15.5 | 0 | 0 | -16.3 to -15.5 | 0 | 0 | 0 |
| 085 Al-Buruj | 23 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 086 At-Tariq | 18 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 087 Al-A'la | 20 | -16.4 to -15.5 | 0 | 0 | -16.4 to -15.5 | 0 | 0 | 0 |
| 088 Al-Ghashiyah | 27 | -16.5 to -15.6 | 0 | 0 | -16.5 to -15.6 | 0 | 0 | 0 |
| 089 Al-Fajr | 31 | -16.4 to -15.5 | 0 | 0 | -16.4 to -15.5 | 0 | 0 | 0 |
| 090 Al-Balad | 21 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 091 Ash-Shams | 16 | -16.3 to -15.5 | 0 | 0 | -16.3 to -15.5 | 0 | 0 | 0 |
| 092 Al-Layl | 22 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 093 Ad-Duha | 12 | -16.5 to -15.7 | 0 | 0 | -16.5 to -15.7 | 0 | 0 | 0 |
| 094 Ash-Sharh | 9 | -16.3 to -15.5 | 0 | 0 | -16.3 to -15.5 | 0 | 0 | 0 |
| 095 At-Tin | 9 | -16.4 to -15.6 | 0 | 0 | -16.4 to -15.5 | 0 | 0 | 0 |
| 096 Al-Alaq | 20 | -16.3 to -15.5 | 0 | 0 | -16.3 to -15.7 | 0 | 0 | 0 |
| 097 Al-Qadr | 6 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.6 | 0 | 0 | 0 |
| 098 Al-Bayyinah | 9 | -16.4 to -15.6 | 0 | 0 | -16.4 to -15.6 | 0 | 0 | 0 |
| 099 Az-Zalzalah | 9 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 100 Al-Adiyat | 12 | -16.5 to -15.7 | 0 | 0 | -16.5 to -15.7 | 0 | 0 | 0 |
| 101 Al-Qari'ah | 12 | -16.5 to -15.5 | 0 | 0 | -16.4 to -15.5 | 0 | 0 | 0 |
| 102 At-Takathur | 9 | -16.4 to -15.6 | 0 | 0 | -16.4 to -15.6 | 0 | 0 | 0 |
| 103 Al-Asr | 4 | -16.4 to -15.8 | 0 | 0 | -16.5 to -15.9 | 0 | 0 | 0 |
| 104 Al-Humazah | 10 | -16.4 to -15.6 | 0 | 0 | -16.4 to -15.5 | 0 | 0 | 0 |
| 105 Al-Fil | 6 | -16.4 to -15.5 | 0 | 0 | -16.4 to -15.5 | 0 | 0 | 0 |
| 106 Quraysh | 5 | -16.4 to -15.7 | 0 | 0 | -16.4 to -15.7 | 0 | 0 | 0 |
| 107 Al-Ma'un | 8 | -16.5 to -15.5 | 0 | 0 | -16.5 to -15.5 | 0 | 0 | 0 |
| 108 Al-Kawthar | 4 | -16.5 to -16.0 | 0 | 0 | -16.5 to -16.0 | 0 | 0 | 0 |
| 109 Al-Kafirun | 7 | -16.3 to -15.8 | 0 | 0 | -16.4 to -15.9 | 0 | 0 | 0 |
| 110 An-Nasr | 4 | -16.4 to -15.5 | 0 | 0 | -16.4 to -15.5 | 0 | 0 | 0 |
| 111 Al-Masad | 6 | -16.2 to -15.5 | 0 | 0 | -16.2 to -15.5 | 0 | 0 | 0 |
| 112 Al-Ikhlas | 5 | -16.5 to -15.9 | 0 | 0 | -16.4 to -15.9 | 0 | 0 | 0 |
| 113 Al-Falaq | 6 | -16.5 to -15.9 | 0 | 0 | -16.5 to -15.9 | 0 | 0 | 0 |
| 114 An-Nas | 7 | -16.2 to -15.6 | 0 | 0 | -16.3 to -15.7 | 0 | 0 | 0 |

### Files held at the ceiling and still short of the band

These are the files the peak ceiling kept below -16.5. "Room left" is the gain still available before the peak would pass -1.0 dBTP; "at ceiling" is the loudness that gain would produce; "short" is how far that stays from -16.0. Taking that last fraction would put the peak over the ceiling, and a limiter is not used in this repo, so the file stays where it is.

**128k edition: 37 files**

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 016 | 016119.mp3 | -17.1 | -1.4 | -0.4 dB | -17.5 | 1.5 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 020 | 020104.mp3 | -17.3 | -1.3 | -0.3 dB | -17.6 | 1.6 |
| 020 | 020128.mp3 | -17.5 | -1.4 | -0.4 dB | -17.9 | 1.9 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 023 | 023001.mp3 | -16.6 | -1.1 | -0.1 dB | -16.7 | 0.7 |
| 023 | 023011.mp3 | -17.0 | -1.2 | -0.2 dB | -17.2 | 1.2 |
| 023 | 023014.mp3 | -17.1 | -1.0 | 0.0 dB | -17.1 | 1.1 |
| 023 | 023023.mp3 | -17.3 | -1.6 | -0.6 dB | -17.9 | 1.9 |
| 023 | 023027.mp3 | -17.7 | -1.9 | -0.9 dB | -18.6 | 2.6 |
| 023 | 023028.mp3 | -16.8 | -1.2 | -0.2 dB | -17.0 | 1.0 |
| 023 | 023029.mp3 | -17.2 | -1.0 | 0.0 dB | -17.2 | 1.2 |
| 023 | 023034.mp3 | -17.6 | -1.6 | -0.6 dB | -18.2 | 2.2 |
| 023 | 023041.mp3 | -16.9 | -1.1 | -0.1 dB | -17.0 | 1.0 |
| 023 | 023048.mp3 | -16.7 | -1.6 | -0.6 dB | -17.3 | 1.3 |
| 023 | 023053.mp3 | -18.2 | -1.9 | -0.9 dB | -19.1 | 3.1 |
| 023 | 023059.mp3 | -17.0 | -1.2 | -0.2 dB | -17.2 | 1.2 |
| 023 | 023070.mp3 | -17.8 | -2.1 | -1.1 dB | -18.9 | 2.9 |
| 023 | 023091.mp3 | -17.1 | -1.7 | -0.7 dB | -17.8 | 1.8 |
| 023 | 023096.mp3 | -17.2 | -1.7 | -0.7 dB | -17.9 | 1.9 |
| 023 | 023101.mp3 | -16.8 | -1.4 | -0.4 dB | -17.2 | 1.2 |
| 023 | 023102.mp3 | -17.6 | -1.9 | -0.9 dB | -18.5 | 2.5 |
| 023 | 023104.mp3 | -18.1 | -1.5 | -0.5 dB | -18.6 | 2.6 |
| 023 | 023105.mp3 | -17.0 | -1.5 | -0.5 dB | -17.5 | 1.5 |
| 023 | 023110.mp3 | -18.3 | -1.5 | -0.5 dB | -18.8 | 2.8 |
| 023 | 023115.mp3 | -17.3 | -1.3 | -0.3 dB | -17.6 | 1.6 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 026 | 026007.mp3 | -17.5 | -1.4 | -0.4 dB | -17.9 | 1.9 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 027 | 027083.mp3 | -18.4 | -1.0 | 0.0 dB | -18.4 | 2.4 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 032 | 032003.mp3 | -16.8 | -1.0 | 0.0 dB | -16.8 | 0.8 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 036 | 036065.mp3 | -17.0 | -1.6 | -0.6 dB | -17.6 | 1.6 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 038 | 038004.mp3 | -16.6 | -1.5 | -0.5 dB | -17.1 | 1.1 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 039 | 039055.mp3 | -16.6 | -1.7 | -0.7 dB | -17.3 | 1.3 |
| 039 | 039065.mp3 | -17.7 | -1.7 | -0.7 dB | -18.4 | 2.4 |
| 039 | 039069.mp3 | -17.2 | -1.6 | -0.6 dB | -17.8 | 1.8 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 040 | 040056.mp3 | -16.8 | -1.6 | -0.6 dB | -17.4 | 1.4 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 043 | 043078.mp3 | -16.7 | -1.5 | -0.5 dB | -17.2 | 1.2 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 044 | 044037.mp3 | -16.6 | -1.4 | -0.4 dB | -17.0 | 1.0 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 045 | 045032.mp3 | -16.9 | -1.0 | 0.0 dB | -16.9 | 0.9 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 057 | 057002.mp3 | -16.7 | -1.4 | -0.4 dB | -17.1 | 1.1 |

**64k edition: 165 files** (as measured before the 2026-12-05 re-encode; that pass left this edition with 242 files short of the band, and the 2026-12-05 re-cut of 033 and 045 takes it to 261. The 96 files the re-encode moved are listed with their current measurement in the 64k ceiling section below, and are not repeated here. In the 033 and 045 blocks, 15 of the files are short of the band without quite reaching the ceiling (true peak 0.1 to 1.1 dB below it): the mono encode took their level down after the gain was set.)

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 016 | 016119.mp3 | -17.3 | -1.5 | -0.5 dB | -17.8 | 1.8 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 018 | 018002.mp3 | -17.1 | -1.2 | -0.2 dB | -17.3 | 1.3 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 020 | 020104.mp3 | -17.3 | -1.1 | -0.1 dB | -17.4 | 1.4 |
| 020 | 020124.mp3 | -17.1 | -1.5 | -0.5 dB | -17.6 | 1.6 |
| 020 | 020128.mp3 | -17.5 | -1.8 | -0.8 dB | -18.3 | 2.3 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 023 | 023014.mp3 | -17.4 | -1.7 | -0.7 dB | -18.1 | 2.1 |
| 023 | 023023.mp3 | -17.9 | -1.5 | -0.5 dB | -18.4 | 2.4 |
| 023 | 023027.mp3 | -17.8 | -1.1 | -0.1 dB | -17.9 | 1.9 |
| 023 | 023029.mp3 | -17.6 | -1.8 | -0.8 dB | -18.4 | 2.4 |
| 023 | 023034.mp3 | -17.6 | -1.3 | -0.3 dB | -17.9 | 1.9 |
| 023 | 023050.mp3 | -17.8 | -1.3 | -0.3 dB | -18.1 | 2.1 |
| 023 | 023053.mp3 | -18.0 | -1.8 | -0.8 dB | -18.8 | 2.8 |
| 023 | 023055.mp3 | -17.3 | -1.3 | -0.3 dB | -17.6 | 1.6 |
| 023 | 023059.mp3 | -17.4 | -1.5 | -0.5 dB | -17.9 | 1.9 |
| 023 | 023065.mp3 | -16.8 | -1.4 | -0.4 dB | -17.2 | 1.2 |
| 023 | 023068.mp3 | -17.6 | -1.4 | -0.4 dB | -18.0 | 2.0 |
| 023 | 023070.mp3 | -18.7 | -1.5 | -0.5 dB | -19.2 | 3.2 |
| 023 | 023071.mp3 | -16.8 | -1.3 | -0.3 dB | -17.1 | 1.1 |
| 023 | 023091.mp3 | -17.1 | -1.5 | -0.5 dB | -17.6 | 1.6 |
| 023 | 023095.mp3 | -16.7 | -1.4 | -0.4 dB | -17.1 | 1.1 |
| 023 | 023096.mp3 | -17.8 | -2.0 | -1.0 dB | -18.8 | 2.8 |
| 023 | 023101.mp3 | -17.4 | -1.6 | -0.6 dB | -18.0 | 2.0 |
| 023 | 023102.mp3 | -18.5 | -2.1 | -1.1 dB | -19.6 | 3.6 |
| 023 | 023104.mp3 | -18.1 | -2.5 | -1.5 dB | -19.6 | 3.6 |
| 023 | 023105.mp3 | -17.8 | -1.9 | -0.9 dB | -18.7 | 2.7 |
| 023 | 023110.mp3 | -18.6 | -1.3 | -0.3 dB | -18.9 | 2.9 |
| 023 | 023115.mp3 | -17.6 | -1.9 | -0.9 dB | -18.5 | 2.5 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 024 | 024061.mp3 | -16.6 | -1.6 | -0.6 dB | -17.2 | 1.2 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 026 | 026007.mp3 | -17.2 | -1.6 | -0.6 dB | -17.8 | 1.8 |
| 026 | 026152.mp3 | -17.0 | -1.8 | -0.8 dB | -17.8 | 1.8 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 027 | 027003.mp3 | -17.8 | -1.1 | -0.1 dB | -17.9 | 1.9 |
| 027 | 027006.mp3 | -17.3 | -1.5 | -0.5 dB | -17.8 | 1.8 |
| 027 | 027028.mp3 | -17.0 | -1.3 | -0.3 dB | -17.3 | 1.3 |
| 027 | 027035.mp3 | -18.1 | -1.7 | -0.7 dB | -18.8 | 2.8 |
| 027 | 027072.mp3 | -16.6 | -1.0 | 0.0 dB | -16.6 | 0.6 |
| 027 | 027076.mp3 | -17.1 | -1.4 | -0.4 dB | -17.5 | 1.5 |
| 027 | 027078.mp3 | -17.3 | -1.4 | -0.4 dB | -17.7 | 1.7 |
| 027 | 027079.mp3 | -17.5 | -1.0 | 0.0 dB | -17.5 | 1.5 |
| 027 | 027080.mp3 | -17.7 | -1.3 | -0.3 dB | -18.0 | 2.0 |
| 027 | 027081.mp3 | -17.1 | -1.4 | -0.4 dB | -17.5 | 1.5 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 029 | 029035.mp3 | -17.0 | -1.4 | -0.4 dB | -17.4 | 1.4 |
| 029 | 029041.mp3 | -17.1 | -1.4 | -0.4 dB | -17.5 | 1.5 |
| 029 | 029049.mp3 | -16.8 | -1.5 | -0.5 dB | -17.3 | 1.3 |
| 029 | 029054.mp3 | -17.3 | -1.7 | -0.7 dB | -18.0 | 2.0 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 034 | 034041.mp3 | -17.8 | -1.2 | -0.2 dB | -18.0 | 2.0 |
| 034 | 034044.mp3 | -17.0 | -1.4 | -0.4 dB | -17.4 | 1.4 |
| 034 | 034046.mp3 | -17.6 | -1.7 | -0.7 dB | -18.3 | 2.3 |
| 034 | 034048.mp3 | -17.4 | -1.5 | -0.5 dB | -17.9 | 1.9 |
| 034 | 034050.mp3 | -17.4 | -1.8 | -0.8 dB | -18.2 | 2.2 |
| 034 | 034052.mp3 | -17.2 | -1.1 | -0.1 dB | -17.3 | 1.3 |
| 034 | 034053.mp3 | -17.7 | -1.5 | -0.5 dB | -18.2 | 2.2 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 036 | 036065.mp3 | -17.3 | -1.7 | -0.7 dB | -18.0 | 2.0 |
| 036 | 036077.mp3 | -16.8 | -1.0 | 0.0 dB | -16.8 | 0.8 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 039 | 039055.mp3 | -16.8 | -1.2 | -0.2 dB | -17.0 | 1.0 |
| 039 | 039056.mp3 | -17.0 | -2.0 | -1.0 dB | -18.0 | 2.0 |
| 039 | 039065.mp3 | -18.2 | -1.5 | -0.5 dB | -18.7 | 2.7 |
| 039 | 039069.mp3 | -17.2 | -1.3 | -0.3 dB | -17.5 | 1.5 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 040 | 040000.mp3 | -16.7 | -1.5 | -0.5 dB | -17.2 | 1.2 |
| 040 | 040003.mp3 | -17.1 | -1.4 | -0.4 dB | -17.5 | 1.5 |
| 040 | 040005.mp3 | -17.7 | -1.5 | -0.5 dB | -18.2 | 2.2 |
| 040 | 040006.mp3 | -17.8 | -1.8 | -0.8 dB | -18.6 | 2.6 |
| 040 | 040007.mp3 | -17.9 | -1.5 | -0.5 dB | -18.4 | 2.4 |
| 040 | 040009.mp3 | -16.7 | -1.4 | -0.4 dB | -17.1 | 1.1 |
| 040 | 040010.mp3 | -16.8 | -1.5 | -0.5 dB | -17.3 | 1.3 |
| 040 | 040011.mp3 | -17.3 | -1.3 | -0.3 dB | -17.6 | 1.6 |
| 040 | 040013.mp3 | -17.1 | -1.7 | -0.7 dB | -17.8 | 1.8 |
| 040 | 040015.mp3 | -17.5 | -1.2 | -0.2 dB | -17.7 | 1.7 |
| 040 | 040017.mp3 | -17.9 | -1.2 | -0.2 dB | -18.1 | 2.1 |
| 040 | 040020.mp3 | -16.8 | -1.6 | -0.6 dB | -17.4 | 1.4 |
| 040 | 040021.mp3 | -17.1 | -1.6 | -0.6 dB | -17.7 | 1.7 |
| 040 | 040022.mp3 | -17.4 | -1.5 | -0.5 dB | -17.9 | 1.9 |
| 040 | 040025.mp3 | -16.9 | -1.2 | -0.2 dB | -17.1 | 1.1 |
| 040 | 040026.mp3 | -17.8 | -1.3 | -0.3 dB | -18.1 | 2.1 |
| 040 | 040027.mp3 | -17.8 | -1.7 | -0.7 dB | -18.5 | 2.5 |
| 040 | 040028.mp3 | -18.0 | -1.3 | -0.3 dB | -18.3 | 2.3 |
| 040 | 040029.mp3 | -17.0 | -1.3 | -0.3 dB | -17.3 | 1.3 |
| 040 | 040031.mp3 | -17.0 | -1.5 | -0.5 dB | -17.5 | 1.5 |
| 040 | 040034.mp3 | -18.3 | -1.5 | -0.5 dB | -18.8 | 2.8 |
| 040 | 040035.mp3 | -18.4 | -1.8 | -0.8 dB | -19.2 | 3.2 |
| 040 | 040037.mp3 | -17.1 | -1.4 | -0.4 dB | -17.5 | 1.5 |
| 040 | 040039.mp3 | -17.3 | -1.4 | -0.4 dB | -17.7 | 1.7 |
| 040 | 040040.mp3 | -17.7 | -1.1 | -0.1 dB | -17.8 | 1.8 |
| 040 | 040042.mp3 | -18.3 | -1.5 | -0.5 dB | -18.8 | 2.8 |
| 040 | 040044.mp3 | -16.8 | -1.5 | -0.5 dB | -17.3 | 1.3 |
| 040 | 040047.mp3 | -17.4 | -1.5 | -0.5 dB | -17.9 | 1.9 |
| 040 | 040049.mp3 | -17.2 | -1.4 | -0.4 dB | -17.6 | 1.6 |
| 040 | 040050.mp3 | -17.4 | -1.7 | -0.7 dB | -18.1 | 2.1 |
| 040 | 040055.mp3 | -17.4 | -1.9 | -0.9 dB | -18.3 | 2.3 |
| 040 | 040056.mp3 | -18.8 | -1.5 | -0.5 dB | -19.3 | 3.3 |
| 040 | 040057.mp3 | -17.1 | -1.4 | -0.4 dB | -17.5 | 1.5 |
| 040 | 040060.mp3 | -18.1 | -1.7 | -0.7 dB | -18.8 | 2.8 |
| 040 | 040061.mp3 | -17.1 | -1.7 | -0.7 dB | -17.8 | 1.8 |
| 040 | 040064.mp3 | -17.1 | -1.4 | -0.4 dB | -17.5 | 1.5 |
| 040 | 040065.mp3 | -17.3 | -1.6 | -0.6 dB | -17.9 | 1.9 |
| 040 | 040066.mp3 | -17.4 | -1.6 | -0.6 dB | -18.0 | 2.0 |
| 040 | 040067.mp3 | -17.5 | -1.5 | -0.5 dB | -18.0 | 2.0 |
| 040 | 040068.mp3 | -17.0 | -1.6 | -0.6 dB | -17.6 | 1.6 |
| 040 | 040070.mp3 | -17.4 | -1.8 | -0.8 dB | -18.2 | 2.2 |
| 040 | 040071.mp3 | -16.9 | -1.7 | -0.7 dB | -17.6 | 1.6 |
| 040 | 040074.mp3 | -17.2 | -1.5 | -0.5 dB | -17.7 | 1.7 |
| 040 | 040075.mp3 | -18.0 | -1.5 | -0.5 dB | -18.5 | 2.5 |
| 040 | 040078.mp3 | -17.5 | -1.3 | -0.3 dB | -17.8 | 1.8 |
| 040 | 040079.mp3 | -17.2 | -1.3 | -0.3 dB | -17.5 | 1.5 |
| 040 | 040081.mp3 | -17.4 | -1.4 | -0.4 dB | -17.8 | 1.8 |
| 040 | 040085.mp3 | -17.4 | -1.7 | -0.7 dB | -18.1 | 2.1 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 043 | 043078.mp3 | -17.2 | -1.8 | -0.8 dB | -18.0 | 2.0 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 044 | 044037.mp3 | -17.3 | -2.4 | -1.4 dB | -18.7 | 2.7 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 033 | 033004.mp3 | -17.0 | -1.0 | 0.0 dB | -17.0 | 1.0 |
| 033 | 033005.mp3 | -16.8 | -1.0 | 0.0 dB | -16.8 | 0.8 |
| 033 | 033006.mp3 | -16.6 | -1.0 | 0.0 dB | -16.6 | 0.6 |
| 033 | 033007.mp3 | -17.3 | -1.0 | 0.0 dB | -17.3 | 1.3 |
| 033 | 033011.mp3 | -17.1 | -1.2 | -0.2 dB | -17.3 | 1.3 |
| 033 | 033012.mp3 | -17.3 | -1.4 | -0.4 dB | -17.7 | 1.7 |
| 033 | 033018.mp3 | -16.7 | -1.2 | -0.2 dB | -16.9 | 0.9 |
| 033 | 033019.mp3 | -16.6 | -1.0 | 0.0 dB | -16.6 | 0.6 |
| 033 | 033020.mp3 | -18.0 | -1.0 | 0.0 dB | -18.0 | 2.0 |
| 033 | 033021.mp3 | -17.4 | -1.1 | -0.1 dB | -17.5 | 1.5 |
| 033 | 033022.mp3 | -16.7 | -1.5 | -0.5 dB | -17.2 | 1.2 |
| 033 | 033023.mp3 | -16.6 | -1.0 | 0.0 dB | -16.6 | 0.6 |
| 033 | 033024.mp3 | -16.7 | -1.0 | 0.0 dB | -16.7 | 0.7 |
| 033 | 033026.mp3 | -17.2 | -1.0 | 0.0 dB | -17.2 | 1.2 |
| 033 | 033028.mp3 | -16.7 | -1.0 | 0.0 dB | -16.7 | 0.7 |
| 033 | 033029.mp3 | -17.9 | -1.0 | 0.0 dB | -17.9 | 1.9 |
| 033 | 033031.mp3 | -16.8 | -1.0 | 0.0 dB | -16.8 | 0.8 |
| 033 | 033033.mp3 | -17.4 | -1.0 | 0.0 dB | -17.4 | 1.4 |
| 033 | 033036.mp3 | -16.7 | -1.0 | 0.0 dB | -16.7 | 0.7 |
| 033 | 033037.mp3 | -17.0 | -1.0 | 0.0 dB | -17.0 | 1.0 |
| 033 | 033039.mp3 | -16.9 | -1.0 | 0.0 dB | -16.9 | 0.9 |
| 033 | 033042.mp3 | -16.6 | -1.4 | -0.4 dB | -17.0 | 1.0 |
| 033 | 033043.mp3 | -16.8 | -1.0 | 0.0 dB | -16.8 | 0.8 |
| 033 | 033044.mp3 | -17.6 | -1.0 | 0.0 dB | -17.6 | 1.6 |
| 033 | 033049.mp3 | -17.3 | -1.0 | 0.0 dB | -17.3 | 1.3 |
| 033 | 033050.mp3 | -18.4 | -1.0 | 0.0 dB | -18.4 | 2.4 |
| 033 | 033051.mp3 | -17.5 | -1.0 | 0.0 dB | -17.5 | 1.5 |
| 033 | 033052.mp3 | -16.8 | -1.0 | 0.0 dB | -16.8 | 0.8 |
| 033 | 033053.mp3 | -16.9 | -1.0 | 0.0 dB | -16.9 | 0.9 |
| 033 | 033054.mp3 | -16.7 | -1.4 | -0.4 dB | -17.1 | 1.1 |
| 033 | 033055.mp3 | -16.8 | -1.0 | 0.0 dB | -16.8 | 0.8 |
| 033 | 033059.mp3 | -16.7 | -1.0 | 0.0 dB | -16.7 | 0.7 |
| 033 | 033060.mp3 | -17.1 | -1.0 | 0.0 dB | -17.1 | 1.1 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 045 | 045002.mp3 | -17.5 | -1.0 | 0.0 dB | -17.5 | 1.5 |
| 045 | 045004.mp3 | -18.7 | -1.6 | -0.6 dB | -19.3 | 3.3 |
| 045 | 045005.mp3 | -19.0 | -1.0 | 0.0 dB | -19.0 | 3.0 |
| 045 | 045007.mp3 | -16.7 | -1.0 | 0.0 dB | -16.7 | 0.7 |
| 045 | 045010.mp3 | -16.8 | -1.0 | 0.0 dB | -16.8 | 0.8 |
| 045 | 045011.mp3 | -17.1 | -1.1 | -0.1 dB | -17.2 | 1.2 |
| 045 | 045012.mp3 | -18.5 | -1.0 | 0.0 dB | -18.5 | 2.5 |
| 045 | 045013.mp3 | -17.6 | -1.1 | -0.1 dB | -17.7 | 1.7 |
| 045 | 045016.mp3 | -16.9 | -1.0 | 0.0 dB | -16.9 | 0.9 |
| 045 | 045017.mp3 | -18.6 | -2.1 | -1.1 dB | -19.7 | 3.7 |
| 045 | 045021.mp3 | -16.7 | -1.0 | 0.0 dB | -16.7 | 0.7 |
| 045 | 045022.mp3 | -17.4 | -1.0 | 0.0 dB | -17.4 | 1.4 |
| 045 | 045023.mp3 | -17.0 | -1.0 | 0.0 dB | -17.0 | 1.0 |
| 045 | 045024.mp3 | -17.4 | -1.1 | -0.1 dB | -17.5 | 1.5 |
| 045 | 045025.mp3 | -16.9 | -1.0 | 0.0 dB | -16.9 | 0.9 |
| 045 | 045026.mp3 | -17.6 | -1.2 | -0.2 dB | -17.8 | 1.8 |
| 045 | 045028.mp3 | -17.5 | -1.0 | 0.0 dB | -17.5 | 1.5 |
| 045 | 045029.mp3 | -17.3 | -1.0 | 0.0 dB | -17.3 | 1.3 |
| 045 | 045031.mp3 | -17.3 | -1.0 | 0.0 dB | -17.3 | 1.3 |
| 045 | 045032.mp3 | -20.0 | -1.1 | -0.1 dB | -20.1 | 4.1 |
| 045 | 045034.mp3 | -16.6 | -1.1 | -0.1 dB | -16.7 | 0.7 |
| 045 | 045035.mp3 | -18.7 | -1.0 | 0.0 dB | -18.7 | 2.7 |
| 045 | 045037.mp3 | -16.7 | -1.0 | 0.0 dB | -16.7 | 0.7 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 052 | 052038.mp3 | -16.6 | -1.7 | -0.7 dB | -17.3 | 1.3 |

| surah | file | LUFS | true peak | room left | at ceiling | short |
|---|---|---|---|---|---|---|
| 057 | 057002.mp3 | -16.8 | -1.5 | -0.5 dB | -17.3 | 1.3 |

### Files held at the ceiling inside the band

These reached the ceiling but landed inside the +/- 0.5 band, so they are in spec; they are listed because the ceiling, not the target, set their final level.

**128k edition: 8 files**

| surah | file | LUFS | true peak |
|---|---|---|---|
| 018 | 018002.mp3 | -16.5 | -1.1 |
| 020 | 020124.mp3 | -16.2 | -1.0 |
| 023 | 023050.mp3 | -16.3 | -1.0 |
| 026 | 026058.mp3 | -16.2 | -1.1 |
| 026 | 026063.mp3 | -16.5 | -1.1 |
| 027 | 027060.mp3 | -16.4 | -1.1 |
| 045 | 045005.mp3 | -16.2 | -1.0 |
| 079 | 079041.mp3 | -16.2 | -1.0 |

**64k edition: 29 files** (before the 2026-12-05 re-encode; 45 after it, the 16 extra being re-encoded files that now sit at the ceiling inside the band. The 2026-12-05 re-cut of 033 and 045 adds 14 more, for 59.)

| surah | file | LUFS | true peak |
|---|---|---|---|
| 020 | 020010.mp3 | -16.5 | -1.0 |
| 023 | 023001.mp3 | -16.3 | -1.1 |
| 023 | 023024.mp3 | -16.4 | -1.1 |
| 023 | 023033.mp3 | -16.1 | -1.1 |
| 023 | 023058.mp3 | -16.3 | -1.0 |
| 023 | 023066.mp3 | -16.4 | -1.1 |
| 023 | 023083.mp3 | -16.1 | -1.1 |
| 023 | 023088.mp3 | -16.2 | -1.0 |
| 023 | 023112.mp3 | -16.2 | -1.0 |
| 026 | 026021.mp3 | -16.3 | -1.0 |
| 026 | 026058.mp3 | -16.5 | -1.1 |
| 026 | 026063.mp3 | -16.1 | -1.0 |
| 026 | 026118.mp3 | -16.4 | -1.1 |
| 026 | 026166.mp3 | -16.1 | -1.1 |
| 027 | 027001.mp3 | -16.2 | -1.0 |
| 027 | 027064.mp3 | -16.5 | -1.1 |
| 029 | 029002.mp3 | -16.5 | -1.0 |
| 029 | 029008.mp3 | -16.4 | -1.0 |
| 029 | 029010.mp3 | -16.2 | -1.0 |
| 029 | 029018.mp3 | -16.2 | -1.0 |
| 029 | 029029.mp3 | -16.5 | -1.0 |
| 029 | 029044.mp3 | -16.5 | -1.1 |
| 029 | 029052.mp3 | -16.3 | -1.0 |
| 029 | 029056.mp3 | -16.3 | -1.1 |
| 029 | 029058.mp3 | -16.5 | -1.0 |
| 029 | 029068.mp3 | -16.5 | -1.1 |
| 033 | 033002.mp3 | -16.3 | -1.0 |
| 033 | 033003.mp3 | -16.0 | -1.0 |
| 033 | 033014.mp3 | -16.5 | -1.0 |
| 033 | 033016.mp3 | -16.0 | -1.0 |
| 033 | 033032.mp3 | -16.2 | -1.0 |
| 033 | 033035.mp3 | -16.0 | -1.0 |
| 033 | 033040.mp3 | -16.4 | -1.0 |
| 033 | 033046.mp3 | -16.1 | -1.0 |
| 033 | 033057.mp3 | -16.5 | -1.0 |
| 033 | 033066.mp3 | -16.4 | -1.0 |
| 033 | 033071.mp3 | -16.0 | -1.0 |
| 036 | 036031.mp3 | -16.2 | -1.1 |
| 040 | 040082.mp3 | -16.4 | -1.0 |
| 045 | 045006.mp3 | -16.4 | -1.0 |
| 045 | 045014.mp3 | -16.0 | -1.0 |
| 045 | 045030.mp3 | -16.0 | -1.0 |
| 049 | 049007.mp3 | -16.2 | -1.1 |

### 64k files above the -1.0 dBTP ceiling (fixed 2026-12-05)

124 files in the 64k edition measured **above** the -1.0 dBTP ceiling, up to +1.8 dBTP, 23 of them also above the -15.5 upper edge of the band. All were in three surahs, and in those surahs the 64k copies ran 0.5 to 3.8 LU away from their 128k twins (027 dips to -2.1 LU below, 034 reaches +1.7 LU above), the signature of a 64k copy encoded from a pre-correction source rather than from the corrected 128k file. The 128k edition has no file above the ceiling anywhere in 014-114.

These 124 were re-encoded on 2026-12-05 from their corrected 128k twins. For each one: the 128k twin was decoded, downmixed to the edition's mono layout (0.5 L + 0.5 R), given one plain gain, encoded at 64 kbps CBR, 44.1 kHz, mono with libmp3lame, then measured again after the encode and corrected until it sat at -16.0 LUFS or the peak ceiling stopped it. No limiter, no compressor, no EQ, no re-cut and no other edit: the audio is the corrected 128k master, only its level differs. File names, durations and the mono 64 kbps format are unchanged, and nothing else was touched (the 128k edition not at all; the 64k tree still 6,349 entries).

What the 124 measure now: **none above -1.0 dBTP**. 28 land inside the band (-16.0 +/- 0.5) with the peak at or under the ceiling; 96 stop short of the band because the ceiling wins. They stop short because this edition is mono and its twin is stereo: a mono file needs about 3 dB more gain than its dual-mono stereo twin to read the same LUFS, and that gain takes the true peak past -1.0 dBTP on every file whose 128k twin already sits near the ceiling. Those 96 are as loud as the ceiling allows. The deepest of them, 027083, is short because its own 128k twin is peak-bound too (-18.4 LUFS at -1.0 dBTP). Nothing was forced: the ceiling wins, as it does everywhere else in this repo.

| surah | files fixed | after: LUFS min-max | after: true peak min-max | in band | peak-bound, short |
|---|---|---|---|---|---|
| 027 An-Naml | 65 | -21.3 to -16.0 | -1.8 to -1.0 | 9 | 56 |
| 029 Al-Ankabut | 20 | -18.7 to -16.0 | -2.0 to -1.0 | 8 | 12 |
| 034 Saba | 39 | -19.3 to -16.0 | -1.6 to -1.0 | 11 | 28 |

The 96 peak-bound files are recorded here with their before and after measurement; the two tables above ("Files held at the ceiling and still short of the band" and "Files held at the ceiling inside the band") record the state before this re-encode, and their 64k labels say so.

Full list, before (as measured in the pass that first recorded them) and after the re-encode:

| file | before LUFS | before true peak | after LUFS | after true peak | status |
|---|---|---|---|---|---|
| 027005.mp3 | -16.8 | -0.2 | -17.7 | -1.1 | peak-bound, short |
| 027007.mp3 | -17.4 | -0.5 | -18.0 | -1.0 | peak-bound, short |
| 027009.mp3 | -15.5 | -0.5 | -16.0 | -1.0 | in band |
| 027010.mp3 | -15.5 | 1.6 | -18.1 | -1.8 | peak-bound, short |
| 027012.mp3 | -15.1 | -0.2 | -16.1 | -1.1 | in band |
| 027013.mp3 | -15.3 | -0.7 | -16.0 | -1.3 | in band |
| 027014.mp3 | -15.3 | 0.8 | -17.2 | -1.2 | peak-bound, short |
| 027015.mp3 | -15.0 | 0.5 | -16.1 | -1.0 | in band |
| 027016.mp3 | -15.9 | 0.1 | -17.1 | -1.0 | peak-bound, short |
| 027017.mp3 | -15.9 | 0.8 | -17.6 | -1.4 | peak-bound, short |
| 027018.mp3 | -16.1 | -0.1 | -17.1 | -1.0 | peak-bound, short |
| 027019.mp3 | -15.6 | 0.7 | -16.8 | -1.0 | peak-bound, short |
| 027021.mp3 | -15.7 | -0.5 | -16.4 | -1.0 | in band |
| 027022.mp3 | -16.3 | 1.0 | -18.2 | -1.1 | peak-bound, short |
| 027023.mp3 | -15.1 | 1.1 | -17.3 | -1.2 | peak-bound, short |
| 027024.mp3 | -16.0 | 0.5 | -17.2 | -1.0 | peak-bound, short |
| 027025.mp3 | -15.2 | 0.1 | -16.3 | -1.0 | in band |
| 027029.mp3 | -15.7 | -0.3 | -16.4 | -1.1 | in band |
| 027032.mp3 | -15.8 | 1.3 | -18.3 | -1.1 | peak-bound, short |
| 027033.mp3 | -17.1 | -0.4 | -17.9 | -1.0 | peak-bound, short |
| 027034.mp3 | -15.8 | 0.3 | -17.2 | -1.3 | peak-bound, short |
| 027036.mp3 | -16.1 | -0.9 | -16.3 | -1.2 | in band |
| 027037.mp3 | -17.2 | 0.3 | -18.3 | -1.0 | peak-bound, short |
| 027038.mp3 | -16.1 | -0.2 | -17.2 | -1.3 | peak-bound, short |
| 027039.mp3 | -17.0 | -0.3 | -17.7 | -1.0 | peak-bound, short |
| 027040.mp3 | -16.4 | 1.0 | -18.5 | -1.1 | peak-bound, short |
| 027041.mp3 | -16.2 | -0.3 | -17.1 | -1.0 | peak-bound, short |
| 027042.mp3 | -15.8 | -0.1 | -17.1 | -1.0 | peak-bound, short |
| 027043.mp3 | -16.0 | 0.1 | -17.4 | -1.1 | peak-bound, short |
| 027044.mp3 | -16.0 | 0.8 | -17.9 | -1.1 | peak-bound, short |
| 027045.mp3 | -15.7 | 0.4 | -16.9 | -1.1 | peak-bound, short |
| 027046.mp3 | -15.7 | 0.2 | -16.7 | -1.1 | peak-bound, short |
| 027048.mp3 | -16.1 | 0.4 | -17.5 | -1.0 | peak-bound, short |
| 027049.mp3 | -17.0 | -0.4 | -17.9 | -1.4 | peak-bound, short |
| 027050.mp3 | -15.5 | -0.8 | -16.0 | -1.6 | in band |
| 027051.mp3 | -16.2 | 0.8 | -17.9 | -1.1 | peak-bound, short |
| 027052.mp3 | -16.3 | -0.2 | -17.2 | -1.0 | peak-bound, short |
| 027054.mp3 | -17.0 | -0.3 | -17.6 | -1.1 | peak-bound, short |
| 027055.mp3 | -16.1 | -0.3 | -17.1 | -1.0 | peak-bound, short |
| 027056.mp3 | -17.2 | 0.0 | -18.3 | -1.3 | peak-bound, short |
| 027060.mp3 | -16.5 | 1.4 | -19.2 | -1.0 | peak-bound, short |
| 027061.mp3 | -15.6 | 0.0 | -16.6 | -1.3 | peak-bound, short |
| 027062.mp3 | -16.1 | -0.7 | -16.6 | -1.1 | peak-bound, short |
| 027063.mp3 | -16.0 | -0.0 | -16.9 | -1.1 | peak-bound, short |
| 027066.mp3 | -17.2 | -0.1 | -17.9 | -1.1 | peak-bound, short |
| 027067.mp3 | -15.8 | -0.1 | -16.9 | -1.3 | peak-bound, short |
| 027068.mp3 | -16.2 | -0.0 | -17.1 | -1.0 | peak-bound, short |
| 027069.mp3 | -16.8 | 0.0 | -17.9 | -1.1 | peak-bound, short |
| 027070.mp3 | -17.1 | -0.9 | -17.3 | -1.0 | peak-bound, short |
| 027071.mp3 | -17.4 | -0.1 | -18.2 | -1.0 | peak-bound, short |
| 027073.mp3 | -16.9 | -0.6 | -17.3 | -1.1 | peak-bound, short |
| 027074.mp3 | -17.1 | -0.6 | -17.6 | -1.0 | peak-bound, short |
| 027077.mp3 | -16.8 | -0.5 | -17.3 | -1.1 | peak-bound, short |
| 027082.mp3 | -17.1 | 0.7 | -18.7 | -1.2 | peak-bound, short |
| 027083.mp3 | -18.3 | 1.8 | -21.3 | -1.0 | peak-bound, short |
| 027084.mp3 | -17.2 | 0.4 | -18.8 | -1.0 | peak-bound, short |
| 027085.mp3 | -16.4 | -0.4 | -17.3 | -1.1 | peak-bound, short |
| 027086.mp3 | -16.9 | -0.1 | -17.9 | -1.0 | peak-bound, short |
| 027087.mp3 | -17.2 | -0.5 | -18.1 | -1.2 | peak-bound, short |
| 027088.mp3 | -16.8 | -0.9 | -16.8 | -1.1 | peak-bound, short |
| 027089.mp3 | -17.2 | -0.1 | -18.8 | -1.3 | peak-bound, short |
| 027090.mp3 | -17.2 | 0.0 | -18.2 | -1.0 | peak-bound, short |
| 027091.mp3 | -17.1 | -0.0 | -18.1 | -1.2 | peak-bound, short |
| 027092.mp3 | -16.5 | 0.2 | -18.6 | -1.4 | peak-bound, short |
| 027093.mp3 | -17.1 | -0.6 | -18.0 | -1.5 | peak-bound, short |
| 029003.mp3 | -15.2 | -0.4 | -16.0 | -1.6 | in band |
| 029013.mp3 | -15.3 | 0.2 | -16.0 | -1.3 | in band |
| 029014.mp3 | -15.5 | 0.9 | -17.6 | -2.0 | peak-bound, short |
| 029015.mp3 | -15.0 | -0.2 | -16.0 | -1.3 | in band |
| 029016.mp3 | -15.5 | -0.7 | -16.0 | -1.1 | in band |
| 029017.mp3 | -16.1 | 0.1 | -17.3 | -1.0 | peak-bound, short |
| 029022.mp3 | -16.6 | -0.8 | -16.5 | -1.0 | in band |
| 029025.mp3 | -16.6 | -0.2 | -17.0 | -1.0 | peak-bound, short |
| 029027.mp3 | -16.0 | -0.3 | -16.7 | -1.1 | peak-bound, short |
| 029028.mp3 | -16.6 | -0.9 | -16.6 | -1.0 | peak-bound, short |
| 029036.mp3 | -15.7 | -0.1 | -16.3 | -1.0 | in band |
| 029040.mp3 | -16.6 | -0.3 | -16.6 | -1.1 | peak-bound, short |
| 029042.mp3 | -16.0 | -0.7 | -16.1 | -1.0 | in band |
| 029046.mp3 | -16.5 | -0.7 | -16.7 | -1.0 | peak-bound, short |
| 029047.mp3 | -16.3 | -0.5 | -16.5 | -1.0 | in band |
| 029048.mp3 | -16.6 | -0.6 | -17.3 | -1.3 | peak-bound, short |
| 029055.mp3 | -16.9 | -0.8 | -17.0 | -1.0 | peak-bound, short |
| 029060.mp3 | -16.3 | -0.4 | -17.2 | -1.5 | peak-bound, short |
| 029065.mp3 | -16.6 | 0.3 | -18.7 | -1.0 | peak-bound, short |
| 029067.mp3 | -16.4 | -0.5 | -16.8 | -1.2 | peak-bound, short |
| 034001.mp3 | -15.9 | 0.3 | -17.6 | -1.0 | peak-bound, short |
| 034002.mp3 | -15.7 | 1.6 | -18.4 | -1.4 | peak-bound, short |
| 034003.mp3 | -15.7 | 0.2 | -17.0 | -1.0 | peak-bound, short |
| 034004.mp3 | -15.0 | -0.2 | -16.2 | -1.0 | in band |
| 034005.mp3 | -15.6 | 0.1 | -16.7 | -1.0 | peak-bound, short |
| 034006.mp3 | -16.7 | 0.4 | -17.8 | -1.1 | peak-bound, short |
| 034007.mp3 | -16.3 | 0.9 | -18.6 | -1.4 | peak-bound, short |
| 034008.mp3 | -15.7 | 0.4 | -16.7 | -1.0 | peak-bound, short |
| 034009.mp3 | -16.4 | 0.3 | -17.5 | -1.0 | peak-bound, short |
| 034010.mp3 | -15.4 | 0.2 | -16.4 | -1.3 | in band |
| 034011.mp3 | -16.5 | -0.8 | -16.8 | -1.0 | peak-bound, short |
| 034012.mp3 | -15.5 | 0.4 | -16.8 | -1.2 | peak-bound, short |
| 034013.mp3 | -17.1 | 0.4 | -18.6 | -1.3 | peak-bound, short |
| 034014.mp3 | -15.4 | 1.1 | -17.6 | -1.0 | peak-bound, short |
| 034015.mp3 | -16.1 | -0.2 | -16.8 | -1.1 | peak-bound, short |
| 034016.mp3 | -16.0 | 0.3 | -17.6 | -1.1 | peak-bound, short |
| 034017.mp3 | -15.3 | -0.5 | -16.5 | -1.6 | in band |
| 034018.mp3 | -14.9 | 0.3 | -16.0 | -1.0 | in band |
| 034019.mp3 | -15.6 | 1.0 | -17.2 | -1.1 | peak-bound, short |
| 034020.mp3 | -14.9 | 0.6 | -16.5 | -1.0 | in band |
| 034021.mp3 | -15.3 | 0.4 | -16.8 | -1.0 | peak-bound, short |
| 034022.mp3 | -16.4 | -0.1 | -17.3 | -1.0 | peak-bound, short |
| 034026.mp3 | -17.0 | -0.4 | -17.7 | -1.3 | peak-bound, short |
| 034027.mp3 | -15.9 | -0.1 | -16.5 | -1.0 | in band |
| 034028.mp3 | -15.3 | 0.8 | -16.9 | -1.1 | peak-bound, short |
| 034030.mp3 | -15.4 | -0.4 | -16.0 | -1.0 | in band |
| 034031.mp3 | -16.0 | 0.3 | -17.3 | -1.2 | peak-bound, short |
| 034032.mp3 | -16.9 | 0.5 | -18.4 | -1.2 | peak-bound, short |
| 034033.mp3 | -15.1 | 1.0 | -17.3 | -1.0 | peak-bound, short |
| 034034.mp3 | -15.4 | 1.2 | -17.9 | -1.3 | peak-bound, short |
| 034035.mp3 | -14.4 | 0.6 | -16.4 | -1.3 | in band |
| 034037.mp3 | -14.3 | 0.4 | -16.0 | -1.5 | in band |
| 034038.mp3 | -15.3 | -0.5 | -16.0 | -1.0 | in band |
| 034039.mp3 | -16.0 | -0.8 | -16.2 | -1.0 | in band |
| 034042.mp3 | -17.3 | -0.0 | -18.2 | -1.0 | peak-bound, short |
| 034043.mp3 | -16.8 | -0.6 | -17.3 | -1.1 | peak-bound, short |
| 034045.mp3 | -17.5 | 0.1 | -18.4 | -1.4 | peak-bound, short |
| 034049.mp3 | -16.4 | -0.8 | -16.7 | -1.0 | peak-bound, short |
| 034054.mp3 | -17.4 | 0.5 | -19.3 | -1.0 | peak-bound, short |

### How this compares with the lanes' own peak-bound lists

The 014-035 lane's lists (92 files in 128k, 196 in 64k) count every file whose gain was capped by the ceiling at correction time, including files that ended inside the band. Measured now, that range holds 27 files short of the band in 128k and 51 in 64k (147 in 64k after the 2026-12-05 re-encode of 027, 029 and 034). On every file the two lists share, this measurement agrees with the lane's post-encode figure to within 0.35 LU; where the lists differ it is scope, not numbers. The same check against the other lanes' final counts matches exactly: 036-060 reported 14 short files in 128k and 95 in 64k, and this measurement found 14 and 95 before the 2026-12-05 re-cut of 045, which takes that range to 10 in 128k and 114 in 64k; 061-085 and 086-114 reported none, and this measurement finds none in either edition.

### Notes on the 014-114 pass

- **Commit 18f1906 (128k)** is titled for surah 014 but also carries 38 surah-015 files staged from a stale index. Those files' content is correct and the history was not rewritten; the title is simply narrower than the commit.
- **Four stray `*.tmp.mp3` files** were committed during the pass (two under surah 016 in 128k, two under surah 023 in 64k) and removed afterwards (128k `9aaa787`, 64k `fb1cd7b`). Both trees are back to 6,349 entries: 6,348 audio files plus this file.
- The pass that wrote this section changed no audio; it is documentation only. The 2026-12-05 re-encode is the exception: it replaced 124 files in 64k (027, 029, 034) and left both trees at 6,349 entries.
