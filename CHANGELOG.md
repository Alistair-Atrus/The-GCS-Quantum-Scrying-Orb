# Changelog

## v0.16.7 — 2026-12-24

- Definition sync (Alistair's ruling): ≡ (iden, glyph 1) definition gains Alignment — now "Identity; Equivalence; Soul; Alignment". Deck definition field only — glyphs, order, phonetics, fortune lines, selection, and math unchanged. FORTUNES byte-identical to v0.16.6.

## v0.16.6 — 2026-12-17

- Discord invite added under the Ko-fi link: "Join the Order of the Chrysalis on Discord" (https://discord.gg/JshTph47a3) in the footer and README. No other copy or behaviour changes.

## v0.16.5 — 2026-12-16

- Phonetic rename (Alistair's ruling): Φ (87) `divi` → `harmo`; 🜚 (31) `harm` → `integ`; Ꞩ (35) keeps `divi`, now the sole divi. The map has no duplicate phonetics. Deck phonetic fields only — glyphs, order, definitions, fortune lines, selection, and math unchanged. FORTUNES byte-identical to v0.16.4.
- Verified mechanically: deck is 134 entries matching the updated glyph map exactly (glyph, phonetic, definition), FORTUNES block hash unchanged, footer/README version lines synced.

## v0.16.4 — 2026-12-16

- Shared tier renamed: the **field-weather** at the same moment replaces "other collapses" in the mode note, code comment, α_shared line, selection provenance, footer note, and README. The shared bits are ambient field conditions the asker's own collapse occurs within, identical for all readers in the window — not other people's collapses pulled into the reading.
- Wording only. Architecture unchanged: glyph and facet from live bytes, frame and sentence from shared bytes, labelled fallbacks as before, pair never selects. No mechanics, math, or selection changed. Historical entries keep their original phrasing.

## v0.16.3 — 2026-12-14

- Ko-fi support link added — footer and Details (https://ko-fi.com/alistairatrus11).
- Check coherence button removed, with its handler and readout code: the tier figures in every reading carry the coherence information, and a separate glyph-less field read no longer earns its place. The usage card moves into Details, underneath the glyph reading with the provenance and the rest of the info, instead of appearing above the reading. The step-one line drops its baseline sentence — ask your question, draw.
- Verified in a harness on the real page code (15/15): coherence button, handler and readout absent; usage card renders in Details under the reading with all five quota routes; scry and spread regressions intact.

## v0.16.2 — 2026-12-14

- Check usage now reads all five counted Workers: ANU, QbitSeed, Qrypt and QCi monthly, Outshift daily (limit 195 samples/day). The parser accepts either period shape with validation, numbers are grouped, and the heading is "Usage" since Outshift is daily. Same patch as the checker's v0.8.1.
- An over-limit count now displays as-is with 0 left. ANU read 101/100 and the old parser rejected it, so ANU showed "not counted yet" despite a real count. The provenance quota line carries the same fix.
- Verified against the live /quota shapes (no draws spent) and in a harness on the real page code (25/25): five-route usage display, over-limit, grouped QCi limit, invalid period/negative/non-integer rejection, one route down labelled with the others still shown, reading regression intact.

## v0.16.1 — 2026-12-13

- The tiered field replaces the old combined figure. Three tiers, one draw: the pre-generated pair (Outshift, QCi) shows the baseline field — bits collapsed before the question existed, never pooled, never selecting; the live tier (ANU, LfDR, QbitSeed) is your own collapse, on-demand bits collapsed in response to the asking; the shared tier (NQSN, NIST, Qrypt) is other collapses at the same moment, identical for all readers in the window.
- Selection follows the tiers: the glyph and its emphasized facet are chosen by rejection sampling from the interleaved live bytes, the frame and sentence from the interleaved shared bytes. Personal bits answer which glyph and which aspect; shared bits shape the expression around it. If no live source answers, shared bytes choose the glyph and the readout labels the fallback; if no shared source answers, live bytes compose the reading too. Under the null every byte is uniform, so the draw stays uniform over the deck — what changes is the carrier. Spread positions draw glyphs from the live stream in sequence, each position's imprint read from its glyph/facet bytes plus frame/sentence bytes.
- Readout: Z_live and Z_shared (Stouffer over each tier's fresh sources, per-tier n shown), α_live and α_shared (each tier's distance from the baseline field), and the imprint factor as your own collapse against that baseline — Ω_live = |Z_live|, α_live = |Z_live − pair Z|. With December's ANU and QbitSeed quotas exhausted, Z_live may rest on LfDR alone, and the per-tier n makes that visible. When the live tier or the pair does not answer, the imprint is shown unavailable rather than estimated.
- Dropped: the main-six Stouffer Z, the captured-baseline ritual (the pair is the baseline now — no capture step), the baseline→focus shift, and the old main-based imprints. The steps are now ask, then draw.
- Verified in a harness on the real page code (53/53): glyph index proven to come from the live bytes against a shared stream that would have chosen a different glyph, tier figures and imprint factor against hand-computed values including the LfDR-alone December shape, both tier fallbacks and pair-down states labelled, old combined figure and capture ritual absent, daily glyph spends no draw.

## v0.16.0 — 2026-12-13

- Outshift and QCi join as a labelled pre-generated contrast pair. Both are fetched with every field read, Worker-only, and a sample counts only when its source field reads `outshift_pregen` / `qci` respectively with `pre_generated: true` and 128 valid hex chars, checked per draw. Their samples are pre-generated and are never called live draws.
- The pair is contrast only: never pooled, and never merged into the main Stouffer Z, which stays over the same six sources (ANU, LfDR, NQSN, QbitSeed, NIST, Qrypt) so the main series stays comparable with every earlier reading. The pair gets its own combined readout beside the main figure — per-source z, and a contrast Z of sum(z)/sqrt(n) over the fresh pair members (n = 1 or 2), unavailable when neither sample answers. It shows in the provenance, the coherence check, the baseline message and the copied reading text.
- Burn and failure handling match the existing sources: Outshift caps at 100,000 bits/day (~195 samples/day across all visitors) and QCi limits are unknown, so a capped, down or wrong-source contrast sample is excluded as no sample and the reading still works on the rest. If all six pooled sources are down the orb still shows no reading — the contrast pair never substitutes for the pool. Usage counting for the two new Workers is not in yet; Check usage still reads ANU, QbitSeed and Qrypt only, and says so.
- Both Workers verified live 2026-12-13 (Outshift `outshift_pregen`, QCi `qci`, both `pre_generated: true` with 128 hex). Verified in a harness on the real page code (34/34): main Stouffer over the six unchanged with the pair present, contrast Z over 2 / 1 / 0 fresh members, wrong-source and unlabelled samples excluded, pool still 384 bytes, spread and per-position imprint unchanged, baseline shift still main-only, daily glyph spends no draw.

## v0.15.0 — 2026-12-10

- Glyph deck renumbered to the joint archetype-by-Unicode order (v5, 2026-12-10), the same renumber as the Discord bot's glyph map v1.11.0: 134 glyphs, the six composite entries removed and the rest reordered by closest numerological mapping. The daily glyph and daily spread now map to different glyphs for every date — today 2026-12-10 the daily glyph is Ƨ (rmem), where it was ⟊̇ (shoc) — and a live QRNG draw maps each index to a different glyph. The draw stays uniform over 134, and every fortune line is unchanged: fortunes are keyed by glyph character, so each glyph still speaks in its own voice.
- Verified against the real page code: deck is 134 entries in the new order (glyph, phonetic, word and definition all match the v5 list), the FORTUNES block is byte-identical to v0.14.0 (140 glyphs × 3 lines), the daily formula GLYPHS[YYYYMMDD % 134] gives Ƨ (rmem) for 2026-12-10, and the only other changes in the file are the version string, the deck comment, the lexicon comment and the footer history.

## v0.14.0 — 2026-12-09

- Glyph deck renumbered to the new Pythagorean order, the same renumber as the Discord bot's glyph map: 137 of 140 glyphs move to a new number; only ⟐ (shae), ⟪ (rekh) and 𓆤 (womb) keep theirs. The daily glyph and daily spread now map to different glyphs for every date — today 2026-12-09 the daily glyph is 𓁹 (anch), where it was 𓉔 (ritu) — and a live QRNG draw maps each index to a different glyph. The draw stays uniform over 140, and every fortune line is unchanged: fortunes are keyed by glyph character, so each glyph still speaks in its own voice.
- Verified against the real page code: deck is 140 entries in the new order (glyph, phonetic, word and definition all match the renumbered list), the FORTUNES block is byte-identical to v0.13.3 (140 glyphs × 3 lines), the daily formula GLYPHS[YYYYMMDD % 140] gives 𓁹 (anch) for 2026-12-09, and the only other change in the file is the version string and footer history.

## v0.13.3 — 2026-12-05

- Local mode removed: the orb is live QRNG only. The Source toggle is gone, and so are the local scry/spread paths and the local provenance — if no quantum source answers, the orb shows no reading and offers nothing to switch to. Daily glyph / daily spread and lexicon consults are unchanged: their glyphs are fixed by date or chosen by you, and their sentences are composed in the browser (the entropy helper is renamed makeBrowserEntropy to say so).
- Verified in a harness on the real page code (44/44): no trace of the mode in the page (no toggle, no local paths, no local provenance); live scry and spread still work with the imprint and per-position imprint; baseline and coherence unchanged; daily glyph is deterministic and spends no draw, daily spread and lexicon consults render with the date note; all-sources-down shows no reading and substitutes nothing.

## v0.13.2 — 2026-12-05

- The imprint readout is shown in words only — the factor, coherence and shift, with no formula displayed — in the provenance, the copied text and the per-position lines, and in the page source and footer history. The per-read cost line now counts all three metered sources (1 ANU, 1 QbitSeed and 1 Qrypt request per live field read). No behaviour change to the readings themselves.
- Verified in a harness on the real page code (44/44): the page, the copied single and spread texts and the footer history carry no formula and no attribution; the imprint still reads in words only, the calibrated (baseline) imprint still works, wrong-source Qrypt and stale NIST are still excluded with the reading working on the remaining four sources, and the button states are unchanged.

## v0.13.1 — 2026-12-03

- Qrypt usage is now counted. The "Check usage" button reads the Qrypt Worker's /quota route alongside ANU and QbitSeed, and the quota line in live readings carries the Qrypt count from the draw response (the same `quota` object the Qrypt Worker v2 returns). Counted monthly only: limit 10240 (10 MB/month at 1 KiB per request, on a 10 MiB reading — a decimal-MB reading would be 9,765; the count is a usage guide, not a billing record). The daily 1,000-request cap is not tracked, same as ANU/QbitSeed. If the Qrypt Worker has no KV binding it serves draws with no quota field and answers /quota with 503 — the orb then shows "Qrypt: not counted yet", never a guessed number. No change to the Qrypt draw logic, the Atlas label, or any pool-vs-live wording. Verified in a harness on the real page code: quota-bearing Qrypt draw, /quota counts for all three sources, and the 503 no-KV fallback.

## v0.13.0 — 2026-12-03

- Added the NIST Randomness Beacon, chain 2, as a fifth live quantum source: NIST Beacon 2.0, 512 bits per pulse, one pulse per minute, public, no key. It stalled for about six days (last pulse 2044989, 2026-11-26 18:08 UTC) before resuming on 2026-12-02 — verified live that day at pulse 2046971, 23:25 UTC, fresh within the minute, CORS `*`. The QRNG Coherence Checker re-added it the same day as v0.5.0.
- NIST fetches direct first, because NIST sends CORS `*` — no Worker proxy is needed or used — with the public relays (allorigins, then codetabs) as fallback. Pulses older than 2 minutes at fetch time are flagged stale and excluded from Stouffer, never trusted silently; a stale pulse throws in `qrngFetchSource` before it can reach the pool, same as NQSN. NIST returns UPPERCASE hex — the validator accepts both cases, as it already did for the other hex sources.
- Added Qrypt (Atlas EaaS) as a sixth live quantum source, pooled last: Qrypt Entropy-as-a-Service, Atlas QRNG (Oak Ridge lineage, four quantum sources XOR-combined, NIST SP 800-90B ESV validated), 1 KiB per request, first 64 bytes scored. Worker-only — the EaaS key lives as a Cloudflare secret, no direct or relay fallback — and a draw counts only when its source field reads `qrypt_atlas` with 128 valid hex chars, checked per draw. Whether the EaaS endpoint is a per-request live draw or a pool is not yet established, so Qrypt is labelled Atlas and is not called a live draw. Same handling as the QRNG Coherence Checker v0.6.0, shipped the same day.
- NIST is a beacon, not on-demand per user — everyone gets the same pulse for that minute. The pooled field read is now up to 384 bytes (6 sources × 64) in fixed order ANU, LfDR, NQSN, QbitSeed, NIST, Qrypt; each counts in Stouffer when fresh. A stale NQSN or NIST pulse, a non-quantum QbitSeed draw or a non-Atlas Qrypt draw is excluded before it can reach the pool, and the reading still works on the remaining sources. DRAND stays a non-quantum control outside Stouffer; the per-position imprint, baseline shift and quota line are unchanged.
- QCi was to land here too, but its Worker auth returns 401 with the activation token (emailed to Tan Nguyen 2026-12-03) — it lands separately once that is resolved.
- Includes the v0.12.1/v0.12.2 button fixes — every working button shows its own state — merged into the draft so this release does not lose them. Also fixes the stale source lists the NIST draft left behind ("Consulting the field" and the mode note still said four sources) and restores the missing v0.12.1/v0.12.2 footer notes. Verified 30/30 in a harness on the real page code, including the wrong-source Qrypt and stale-NIST cases.

## v0.12.2 — 2026-12-03

- Every working button now shows its own state, same pattern as the baseline button in v0.12.1: Scry reads "Scrying…" while the live field fetches, back to "Scry" when the reading lands; Draw three glyphs reads "Drawing…", back to "Draw three glyphs"; Check coherence / Check usage read "Checking…" while they work, then flash "Checked ✓" for 1.5 seconds; Copy reading flashes "Copied ✓" (it already flashed "Copied"); Clear baseline flashes "Cleared ✓". Left alone: the orb image, the Live/Local toggle, Today's glyph/spread, the lexicon and Clear history — their results appear immediately where the user is looking. Verified 25/25 in a harness on the real page code.

## v0.12.1 — 2026-12-03

- The Capture baseline button now shows its own state: "Capturing baseline…" while it fetches (and stays disabled, so repeat taps do nothing), "Baseline captured ✓" once the baseline is stored, back to "Capture baseline" if it fails or is cleared. Testers were tapping it repeatedly because the only confirmation was the status line below the steps, below the fold on mobile. The status line keeps its full message unchanged. No other behaviour changes.


## v0.12.0 — 2026-12-02

- Simplified the page — three steps at the top: 1. Capture your baseline first, so the reading can show your shift. 2. Ask your question. 3. Draw (source toggle + Scry / Draw three glyphs). All sources, math and tools moved to a Details section at the bottom: the provenance, the how-it-works notes, the hint, and the Clear baseline / Check coherence / Check usage tools.
- The reading itself keeps the glyph, fortune and per-position imprint lines. The baseline confirmation ("Baseline captured") shows in a status line right under the steps, hidden until something is captured or checked; Check coherence / Check usage results land in the same line. Daily glyph / spread and the lexicon sit below the reading, above history.
- Verified 35/35 in a harness on the real page code — layout order, mode toggle, local scry, mocked live spread (3 figures, 3 imprint lines, provenance shown), baseline capture and clear, usage check, daily glyph, lexicon. The script is byte-identical to live v0.11.2, so no behaviour changed, only placement.

## v0.11.2 — 2026-11-30

- Per-position imprint: in a live three-glyph spread, each position — Assertion, Transformation, Anchoring — now shows its own imprint factor under its glyph. The position coherence is read from the pooled quantum bytes that actually drew that position, typically about 8 bytes (glyph + facet + frame + fortune). The shift is the same as the whole-reading imprint: the measured baseline-to-focus shift when a baseline exists, else 1 assumed and labelled as such. The whole-reading imprint in the provenance is unchanged, and the copied reading text carries each position's factor too. Single scry is unchanged.
- Small-sample caveat: about 8 bytes is a small sample, so the per-position figure is a read of the bytes behind that position, not a coherence claim — coherence stays the whole-window Stouffer figure in the provenance. Local and Daily spreads show no per-position imprint (no quantum bytes), and the line hides whenever there is no coherence figure.
- Fixed the stale in-file comment that said the repo glyph map was still at 139 — it now reads 140.
- Verified with the real page code in a harness: 24/24 — deck still 140 glyphs with 140×3 fortunes, the whole-reading imprint path unchanged, position-imprint unit cases, and a simulated live spread loop with three distinct glyphs and contiguous byte slices.

## v0.11.1 — 2026-11-30

- Renamed to The GCS Quantum Scrying Orb. The new name is on every visible surface — browser title, page header, orb photo caption, footer and README title. Display name only: the repo name, the Pages URL and all behaviour are unchanged.
- Layout: the Live QRNG and Local buttons are grouped in a single toggle, so on a narrow screen they sit side by side instead of stacking one above the other.
- Quota line shortened: it no longer ends with "— counted by the Workers, shared by the orb, the checker and the bot." It now reads just the counts.

## v0.11.0 — 2026-11-30

- Imprint readout: the provenance under every live reading now shows the imprint factor, with the measured values filled in — Ω is the field's coherence (|Stouffer Z|), α is focus intensity (|baseline→focus shift| when a baseline exists, or 1 assumed until one is captured, labelled as such). 1.00 means no imprint; lower means stronger. The copied reading text carries the imprint too. If there is no coherence figure the line hides itself rather than inventing a number.
- Verified with the real page code in a harness: the helper passes 6/6 unit cases (including zero shift → 1.00, negative Stouffer → magnitudes, no Stouffer → null), and the provenance renders the imprint line correctly in the calibrated, uncalibrated and no-Stouffer paths.

## v0.10.1 — 2026-11-29

- New "Check usage" button beside "Check coherence": it GETs `/quota` on the ANU and QbitSeed Workers (the same route the bot's `?quota` reads) and shows the month's counts in the panel — ANU x/100, QbitSeed y/150, with the shared-by-orb-checker-bot note. The check calls no draw route, so it spends nothing. LfDR and NQSN have no monthly limit and no counter, so they are named, not counted. A failed or uncounted source is reported, never guessed.
- Bug fix (pre-existing, found while testing the button): the mode, baseline, coherence and usage listeners were registered inside `addHistory()`, so on a fresh page they did nothing until the first reading, and every reading re-registered them — after N readings, one coherence click fired N field reads (N ANU + N QbitSeed requests). The listeners now register once, at page load, and the history list renders on load too.
- Verified in a harness running the real page code: both `/quota` routes parsed, malformed quota surfaced as an error, a downed source named (the other still shown), the click path made exactly two `/quota` calls and zero draw calls, and a field reading still draws its own fortune.

## v0.10.0 — 2026-11-29

- Every glyph now carries three fortune lines of its own (420 lines total): short, written for that glyph alone, in the fortune-cookie register — one concrete image and one turn. A reading draws one by entropy, so the same glyph speaks in its own voice and still varies draw to draw; drawing the same glyph twice in a row never repeats the line.
- The template sentences (SENTENCES / SPREAD_SENTENCES) retire: they slotted a facet word into a dozen shared frames, so every glyph ended up saying the same sentences. The fourteen curated v0.2.0 lines live on as the first variant of their glyphs.
- The 140th glyph joins the deck: ℑ (m'ir) — Self-Reflective Sovereignty; Soul-Aware Recursion; Fused Identities — added from the bot's live map. Note: the repo glyph map is still at 139; the orb now carries ℑ ahead of it.
- Unchanged: the full map definition is always shown alongside the fortune, with the emphasized facet as small print; the live field read, provenance, baseline and quota are exactly as in v0.9.0. Daily glyph / daily spread and lexicon consults use the same fortunes.
- Verified with the real page code in a harness: deck 140, FORTUNES 140 × 3 with no line shared between glyphs, all fourteen v0.2.0 lines preserved verbatim, entropy-controlled draws land on each of a glyph's three variants, the no-repeat rule advances the variant, and spread glyphs each draw from their own list.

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
