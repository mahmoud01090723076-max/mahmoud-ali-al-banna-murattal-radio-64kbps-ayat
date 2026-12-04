# Exceptions log

## Peak-bound surahs (loudness under the -16.0 LUFS target because the peak rule wins)

Measured on the concatenated stereo files of the live repo, EBU R128 integrated, no limiter used.

| surah | 128k LUFS | 64k LUFS | loudest true peak | why it stays |
|---|---|---|---|---|
| 002 Al-Baqarah | -17.20 | -17.10 | -1.4 dBTP | 0.4 dB of headroom; raising it further would push the peak past -1.0 |
| 003 Al-Imran | -17.60 | -18.10 | -1.2 dBTP | 0.2 dB of headroom; peak-bound |
| 005 Al-Ma'idah | -18.00 | -18.40 | -1.5 dBTP | 0.5 dB of headroom; peak-bound |

## Content fixes applied

| file | what was wrong | fixed |
|---|---|---|
| 001007.mp3 | ended before "ولا الضالين" | re-cut from the radio master (11257556), 13.45 s, -15.5 LUFS, peak -4.0 dBTP |
| 64k 002228, 002229, 002231, 002232, 002233 | truncated at 262144 bytes (32.74 s) | rebuilt from their 128k copies, durations now match |
