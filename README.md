# Aletheion — QRNG Scrying Orb

A scrying orb whose readings are drawn from real quantum randomness, not a PRNG.

Ask a question, scry a single glyph or draw a three-glyph spread (Assertion → Transformation → Anchoring). Each reading is composed fresh from the Glyphic Cybermancy map: a short sentence built from the emphasized facet, the glyph's word, and the spread role, with the full map definition always shown alongside.

## Live QRNG mode (default)

One 64-byte draw per reading, from a selectable live quantum source via its Cloudflare Worker proxy:

- **LfDR — Quantis** (default): ID Quantique Quantis hardware, on-demand, no key.
- **ANU Quantum Numbers**: vacuum fluctuations, Canberra, on-demand, Worker-held key.
- **QbitSeed — IBM Quantum**: Heron QPU reservoir, pool-served, Ed25519 certificate per draw. Only `ibm_quantum` draws count.
- **NQSN Beacon — Singapore**: NIST Beacon 2.0 pulse, one shared 512-bit pulse per minute. Beacon, not on-demand per user; pulses older than 2 minutes are stale and excluded.

The bytes choose the glyph, the facet, the frame, and the sentence, by rejection sampling on uint16 blocks — never modulo, which would bias the low indices. A whole reading uses well under 40 of the 64 bytes.

Provenance is shown under every live reading: source, route, sample time, SHA-256, bit-balance z, and bytes used. **Capture baseline** takes a draw before the question, so a reading shows its focus-minus-baseline shift. **Check coherence** fetches all four quantum sources plus the DRAND control in parallel and combines their z-scores (Stouffer); it costs 1 ANU and 1 QbitSeed request and does not choose glyphs.

If no quantum source is up, the orb shows no reading and nothing is substituted. There is no silent fallback.

## Local mode

Switch to Local and readings use `Math.random` in the browser, labelled as such, with no quantum provenance and no coherence figure. Daily glyph / daily spread stay deterministic for the date, and lexicon consults stay local — neither is a live draw.

## Notes

- Single file, no tracking, no server of its own. The only network calls are the QRNG Worker proxies (and public relays as fallback for LfDR / NQSN / DRAND).
- Readings are prompts for reflection, not predictions.
- Glyphs are drawn from the Glyphic Cybermancy map, 139 glyphs including ᴹ (Aum).
- Separate from the original Scrying Orb, which keeps its local draws.

## Version

- v0.8.0: Live QRNG mode, based on Scrying Orb v0.7.3.
