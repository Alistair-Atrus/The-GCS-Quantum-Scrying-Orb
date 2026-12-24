# The GCS Quantum Scrying Orb

A scrying orb whose readings are drawn from real quantum randomness, not a PRNG.

Support the tool on [Ko-fi](https://ko-fi.com/alistairatrus11) — donations keep the quantum draws flowing.

[Join the Order of the Chrysalis on Discord](https://discord.gg/JshTph47a3)

Ask a question, scry a single glyph or draw a three-glyph spread (Assertion → Transformation → Anchoring). Each glyph carries three fortune lines of its own — short, written for that glyph alone — and a reading draws one by entropy, so the same glyph speaks in its own voice and still varies draw to draw. The full map definition is always shown alongside, with the emphasized facet as small print underneath.

## The field read

Every live reading is one tiered field read: all eight quantum sources pulled at once, plus the DRAND control, one 64-byte draw per source. The tiers are the design — the pre-generated pair shows the baseline field, the live tier is your own collapse, the shared tier is the field-weather at the same moment:

- **ANU Quantum Numbers** (live tier): vacuum fluctuations, Canberra, on-demand, Worker-held key.
- **LfDR — Quantis** (live tier): ID Quantique Quantis hardware, on-demand, no key.
- **NQSN Beacon — Singapore** (shared tier): NIST Beacon 2.0 pulse, one shared 512-bit pulse per minute. Beacon, not on-demand per user; pulses older than 2 minutes are stale and excluded.
- **QbitSeed — IBM Quantum** (live tier): Heron QPU reservoir, pool-served, Ed25519 certificate per draw. Only `ibm_quantum` draws count.
- **NIST Randomness Beacon — chain 2** (shared tier): NIST Beacon 2.0 pulse, one shared 512-bit pulse per minute. Beacon, not on-demand per user; pulses older than 2 minutes are stale and excluded. Fetched direct first (NIST sends CORS `*`), no Worker. Re-added in v0.13.0 after resuming on 2026-12-02 following a stall of about six days — the checker re-added it the same day as v0.5.0.
- **Qrypt — Atlas EaaS** (shared tier): Entropy-as-a-Service, Atlas QRNG (Oak Ridge lineage), 1 KiB per request, first 64 bytes scored. Worker-only — the key lives as a Cloudflare secret — and a draw counts only when its source field reads `qrypt_atlas` with 128 valid hex chars, checked per draw. Labelled Atlas, not called a live draw.
- **Outshift — pre-generated** (baseline pair): Cisco Outshift quantum randomness, pre-generated sample via Worker only, labelled pre-generated and never called a live draw. Counts only when its source field reads `outshift_pregen` with `pre_generated: true`. Daily cap 100,000 bits (~195 samples/day across all visitors); when capped it shows as no sample.
- **QCi — pre-generated** (baseline pair): Quantum Computing Inc. quantum randomness, pre-generated sample via Worker only, labelled pre-generated and never called a live draw. Counts only when its source field reads `qci` with `pre_generated: true`. When down or capped it shows as no sample.
- **DRAND** (control): a public randomness beacon, not quantum — fetched for contrast, never pooled, never selects, never in any tier figure.

The pair is never pooled and never selects anything: its bits collapsed before the question existed, so it shows the baseline field — the one sample guaranteed un-imprinted by the asking. Its combined contrast Z is the reference both other tiers are read against. Z_live is the Stouffer figure over the live tier's fresh sources and Z_shared over the shared tier's, each with its fresh count shown; α_live = |Z_live − pair Z| is your own collapse's distance from the baseline field, α_shared = |Z_shared − pair Z| the same for the field-weather at the same moment. The imprint factor is your own collapse against that baseline — Ω_live = |Z_live|, α_live as above; 1.000 means no imprint, lower means stronger. When the live tier or the pair does not answer, the imprint is shown unavailable rather than estimated. The old main-six Stouffer, captured-baseline ritual and main-based imprints were dropped in v0.16.1 — there is no capture step, the baseline arrives with the reading.

Selection follows the tiers. The glyph and its emphasized facet are chosen by rejection sampling from the interleaved live bytes — bits collapsed in response to the asking answer which glyph and which aspect. The frame and sentence come from the interleaved shared bytes — the field-weather at the same moment shapes the expression around it. Rejection sampling runs on uint16 blocks, never modulo, which would bias the low indices; under the null every byte is uniform, so the draw stays uniform over the 134-glyph deck — what the tiers change is the carrier. If no live source answers, shared bytes choose the glyph and the readout labels the fallback; if no shared source answers, live bytes compose the reading too. Spread positions draw their glyphs from the live stream in sequence, and each position carries its own imprint, read from the bytes that composed it with α_live as its alpha. A whole reading uses well under 40 bytes of the pooled 384.

Provenance is shown under every live reading: each source with its bit-balance z, ones, route and SHA-256; the tier decomposition (Z_live, Z_shared, α_live, α_shared, per-tier counts); which tier chose the glyph; the imprint factor; the baseline pair with its contrast Z; the DRAND control; and the quota line. **Check usage**, in Details underneath the reading, reads the five counted Workers without spending a draw — ANU, QbitSeed, Qrypt and QCi monthly, Outshift daily — with grouped numbers and over-limit counts shown as-is. Every live field read costs 1 ANU, 1 QbitSeed and 1 Qrypt request, plus one pre-generated sample each from Outshift and QCi.

If no quantum source answers, the orb shows no reading and nothing is substituted. There is no silent fallback. Daily glyph / daily spread stay deterministic for the date, and lexicon consults are just lookups — neither is a live draw.

## Notes

- Single file, no tracking, no server of its own. The only network calls are the QRNG Worker proxies, the NIST Beacon direct (and public relays as fallback for LfDR / NQSN / NIST / DRAND).
- Readings are prompts for reflection, not predictions.
- Glyphs are drawn from the Glyphic Cybermancy map v5, 134 glyphs in joint archetype-by-Unicode order; fortune lines are keyed by glyph character.
- Separate from the original Scrying Orb, frozen at its local-draw version.

## Version

- v0.16.7: ≡ (iden) definition gains Alignment — deck definition only, fortunes unchanged.
- v0.16.6: Discord invite added under the Ko-fi link.
- v0.16.5: Phonetic rename — Φ (87) harmo, 🜚 (31) integ, Ꞩ (35) sole divi; deck phonetics only, fortunes unchanged.
- v0.16.4: Shared tier renamed — field-weather replaces “other collapses”; wording only, architecture unchanged (shared bytes still choose frame and sentence).
- v0.16.3: Ko-fi support link added; Check coherence button removed; usage card moves into Details underneath the reading.
- v0.16.2: Check usage reads all five counted Workers (Outshift daily, QCi monthly added), grouped numbers, over-limit counts display as-is with 0 left.
- v0.16.1: The tiered field replaces the old combined figure — pair as baseline field, live tier (own collapse) chooses glyph and facet, shared tier (other collapses) chooses frame and sentence, Z_live/Z_shared/α_live/α_shared with per-tier n, imprint as own collapse vs baseline; main-six Stouffer and captured-baseline ritual dropped.
- v0.16.0: Outshift and QCi join as a labelled pre-generated contrast pair — fetched with every field read, shown beside the main Stouffer Z with their own contrast Z, never pooled and never merged into the main six.
- v0.15.0: Glyph deck renumbered to map v5 — 134 glyphs, joint archetype-by-Unicode order, composite entries removed; fortune lines unchanged.
- v0.14.0: Glyph deck renumbered to the Pythagorean order — 140 glyphs; fortune lines unchanged.
- v0.13.3: Local mode removed — the orb is live QRNG only; daily glyph/spread and lexicon consults unchanged.
- v0.13.2: Imprint readout in words only — no formula displayed; per-read cost line now counts ANU, QbitSeed and Qrypt.
- v0.13.1: Qrypt usage is now counted — "Check usage" shows the month's Qrypt count alongside ANU and QbitSeed, and live readings carry it in the quota line; monthly only (10 MB/month at 1 KiB per request, limit 10240), the daily 1,000-request cap is not tracked, "Qrypt: not counted yet" when the Worker has no quota counting.
- v0.13.0: NIST Beacon chain 2 + Qrypt (Atlas EaaS) as fifth and sixth live quantum sources — NIST direct first, stale after 2 minutes; Qrypt Worker-only, source checked per draw (qrypt_atlas only), labelled Atlas and not called a live draw; pooled last, up to 384 bytes per field read.
- v0.12.2: Every working button shows its own state — Scry "Scrying…", Draw "Drawing…", Check coherence / Check usage flash "Checked ✓", Copy "Copied ✓", Clear baseline "Cleared ✓".
- v0.12.1: Capture baseline button shows its own state — "Capturing baseline…" while fetching, "Baseline captured ✓" once stored.
- v0.12.0: Simplified — three steps at the top (capture baseline, ask, draw); all sources, math and tools moved to Details at the bottom.
- v0.11.2: Spread positions carry their own imprint — each position's coherence is read from the pooled bytes that drew it.
- v0.11.1: Renamed to The GCS Quantum Scrying Orb — display name only; the repo, the URL and the behaviour are unchanged.
- v0.11.0: Imprint readout — measured coherence (Ω) and shift (α) in the provenance.
- v0.10.1: "Check usage" button — the month's ANU and QbitSeed counts, read from the Workers without spending a draw. Also fixes a bug where the mode/baseline/coherence buttons only worked after the first reading, and re-registered on every reading (so one coherence click could fire several field reads).
- v0.10.0: Per-glyph fortune lines (3 each, 140 glyphs); ℑ (m'ir) joins the deck.
- v0.9.0: Live field read — all four quantum sources pooled per reading, same logic as the bot's `?qscry`.
- v0.8.0: Live QRNG mode, based on Scrying Orb v0.7.3.
