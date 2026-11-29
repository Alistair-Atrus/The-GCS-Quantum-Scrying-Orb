# Changelog

## v0.9.0 — 2026-11-29

- Live field read: every live reading now pulls ANU, LfDR, NQSN and QbitSeed at once, plus the DRAND control, and pools the fresh quantum bytes in fixed order ANU, LfDR, NQSN, QbitSeed — the same logic as the Discord bot's `?qscry` / `?qspread` (v1.3.1). The source selector is gone; there is no single-source draw any more.
- Glyph, facet, frame and sentence are sampled from the pooled bytes by rejection sampling on uint16 blocks, exactly as before. A whole reading uses well under 40 bytes of the pooled 256.
- Provenance under every live reading now lists each source (z, ones, route, SHA-256), the Stouffer Z over the fresh quantum sources, the DRAND contrast, and the quota line (ANU / QbitSeed used and left this month, counted by the Workers, shared with the checker and the bot). If the Workers stop returning a count it says "not counted yet" — it never guesses.
- Baseline is now a field read too: its Stouffer Z is stored, and readings show the focus-minus-baseline shift in Stouffer Z. **Check coherence** is the same field read on its own, without choosing glyphs.
- Rules unchanged: stale NQSN pulses (>2 min) and non-quantum QbitSeed draws are excluded before they can reach the pool; DRAND is never pooled and never enters Stouffer; if no quantum source answers, no reading is shown and nothing is substituted. Every live field read costs 1 ANU + 1 QbitSeed request.
- Verified with live Worker payloads replayed through the real page code: 4 fresh sources, 256 pooled bytes in ANU→LfDR→NQSN→QbitSeed order, Stouffer math, quota parsing, deterministic glyph from the same pooled bytes, stale NQSN excluded, all-sources-down returns no reading.

## v0.8.0 — 2026-11-29

- Live QRNG mode (default): one 64-byte draw per reading from a selectable live quantum source via its Cloudflare Worker proxy — LfDR (default), ANU, QbitSeed, NQSN.
- Rejection sampling on uint16 blocks for every choice in a reading (glyph, facet, frame, sentence); never modulo.
- Provenance under every live reading: source, route, sample time, SHA-256, bit-balance z, bytes used.
- Baseline/focus: capture a baseline before the question; live readings show the focus-minus-baseline shift.
- Coherence check: all four quantum sources plus the DRAND control in parallel, Stouffer Z, agreement, control contrast. Costs 1 ANU and 1 QbitSeed request; does not choose glyphs.
- Local mode: Math.random, labelled, no quantum provenance.
- No reading is shown and nothing is substituted when no quantum source is up.
- Based on Scrying Orb v0.7.3: 139 glyphs including ᴹ (Aum), same sentence frames and bespoke lines, same daily glyph/spread and lexicon.
