# EducaMonde – Montessori phoneme (speech sound) clips

Speech **sounds** of the sandpaper letters and the sound game (not letter names):
`montessori/sounds/phonemes/{fr|en|tr}/{clipId}.mp3`, read by `MontessoriPhoneme`
(bundled asset first, then this CDN path, then the TTS fallback).

| lang | clips | voice |
|---|---|---|
| fr | a, m, o, s, i, l | Microsoft neural fr-FR-DeniseNeural |
| en | a, m, o, s, i | Microsoft neural en-GB-SoniaNeural |
| tr | a, m, o, s, i, e | Microsoft neural tr-TR-EmelNeural |

Each clip is cut from a carrier syllable/word spoken by that voice (one consistent voice per
language). Short voiced continuants (tr m, fr l) are lengthened with TD-PSOLA (pitch kept).
Not published yet: fr p, tr g (plosives — no clean isolated release in the neural carriers).

Format: MP3 96 kbps, 24 kHz mono. Mastering: active-part loudness ≈ −16 LUFS (BS.1770, active
part tiled), true peak ≤ −1.5 dBTP, ~50 ms lead / ~150 ms tail silence, fades (no clicks).
Checked by measurement (loudness, true peak, clipping, silence, band energy, formants) and
speech-to-text; not reviewed by ear.
