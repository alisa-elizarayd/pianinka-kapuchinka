# Pianinka Kapuchinka

## State — 2026-11-30
- PWA for iPhone and desktop; 88 keys A0–C8, Russian/English note names, octave names, volume, sustain, zoom, multitouch, MOVE and LOCK modes.
- Preserve original TimGM6mb piano samples and existing visual design.
- Current index.html references separate samples.js; CSS and application logic remain inline. Service worker cache pianinka-v2 includes index.html, samples.js and manifest.webmanifest; PNG icons are optional during caching.
- Earlier symptom: black keyboard area and inert sound button. Current index renders independently from samples variable; actual iPhone playback and deployment remain unverified. Sample file integrity not verified; connector returned empty content for requested first line, which is not proof the file is empty.
- Working baseline uploaded by user: Grand_Piano_Mobile(1).html. Do not replace audio with synthesized substitutes.

## Next steps
1. Verify deployed page shows 88 keys, then test sound, LOCK, MOVE, multitouch and offline reload on iPhone.
2. If samples fail, verify original audio data using local tooling without printing Base64; restore exact samples if needed.
3. Keep large audio data separate from editable code. Never dump samples.js or embedded Base64 into chat; use metadata, bounded snippets of code, or local scripts with summary-only output.
4. Check manifest icons and GitHub Pages deployment. Update cache version whenever assets change.
5. Update this document after every meaningful change, recording tests and unresolved issues.

## Audio diagnostic update
- Verified samples.js blob contains valid JSON with all 88 nonempty sample strings; audio decoding/playback not yet tested on iPhone.
- Audio activation now awaits AudioContext.resume(); sound button plays a C4 test and reports errors. Cache bumped to v3. Await device test.
