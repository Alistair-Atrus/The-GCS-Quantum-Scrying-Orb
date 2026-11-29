# Changelog

## v0.8.0 — 2026-11-29

- Live QRNG mode (default): one 64-byte draw per reading from a selectable live quantum source via its Cloudflare Worker proxy — LfDR (default), ANU, QbitSeed, NQSN.
- Rejection sampling on uint16 blocks for every choice in a reading (glyph, facet, frame, sentence); never modulo.
- Provenance under every live reading: source, route, sample time, SHA-256, bit-balance z, bytes used.
- Baseline/focus: capture a baseline before the question; live readings show the focus-minus-baseline shift.
- Coherence check: all four quantum sources plus the DRAND control in parallel, Stouffer Z, agreement, control contrast. Costs 1 ANU and 1 QbitSeed request; does not choose glyphs.
- Local mode: Math.random, labelled, no quantum provenance.
- No reading is shown and nothing is substituted when no quantum source is up.
- Based on Scrying Orb v0.7.3: 139 glyphs including ᴹ (Aum), same sentence frames and bespoke lines, same daily glyph/spread and lexicon.
