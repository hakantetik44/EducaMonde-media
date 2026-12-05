# EducaMonde – Montessori sounds: credits & provenance

Every sound in this set (bells, drum, sound-box rattles, singing bowl, chime, correct, try-again,
tray-complete) is **original** and was synthesised by the code in `tool/montessori_sounds/`
(numpy / scipy modal & additive synthesis, loudness by pyloudnorm). No third-party recording,
sample pack or preset was used, so there is no external licence to honour.

Owner: EducaMonde (Hakan Tetik). The sounds may ship with the app and be hosted on the media CDN.

| file | what | length | loudness |
|---|---|---|---|
| bell_{c5,d5,e5,f5,g5,a5,b5,c6}_v1.wav | Montessori handbells, C major scale C5–C6, bronze-bell modes, soft mallet strike | 2.0 s | −16 LUFS each |
| drum_beat_v1.wav | frame drum, rhythm game | 0.4 s | ≈ −17 LUFS |
| drum_loud_v1.wav / drum_soft_v1.wav | same drum, hard vs soft strike (soft is darker and ~10 LU quieter) | 0.4 s | ≈ −18 / −28 LUFS |
| soundbox_loud_v1.wav / soundbox_soft_v1.wav | sound-box seed rattle, loud vs soft (~10 LU apart) | 0.4 s | ≈ −19 / −30 LUFS |
| silence_bowl_v1.wav | singing bowl, end of the silence game | 4.1 s | −18 LUFS |
| chime_v1.wav (= assets/sounds/chime.wav) | soft two-note handbell chime | 1.5 s | −16 LUFS |
| correct_v1.wav | rising marimba pair | 0.8 s | −16 LUFS |
| tryagain_v1.wav | muted falling wood tap (gentle, not a buzzer) | 0.6 s | −19 LUFS |
| complete_v1.wav | tray-complete glockenspiel arpeggio + bell | 2.1 s | −16 LUFS |

Mastering: 44.1 kHz mono 16-bit, leading silence trimmed, fade in/out (no clicks),
loudness aligned to −16 LUFS (BS.1770) where the −1 dBTP true-peak ceiling allows it
(short percussive sounds end 1–4 LU lower; a lookahead limiter never takes more than 3 dB).
Loud/soft pairs are deliberately different in level: that is the lesson.
