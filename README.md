# NOK — The Icarus Cycle: A Verbatim Greek Tragedy

An interactive, mobile-friendly theatrical web experience that stages a year of real **Yahoo Finance Community (`NYSE: NOK`)** message-board threads as a five-act classical Greek tragedy — tracking the Dec 2025 – Nov 2026 rally and collapse (`$6.50 → $17.45 → $6.81`).

**Live site:** https://driesverb.github.io/nokia/

## What the Project Is

Every line of dialogue on stage is **verbatim** from real community posts, with real usernames replaced by Greek mythological masks:

- **Five Classical Acts (32 scenes, 146 stage lines, 7 *stichomythia* duels, 17 choral odes):**
  1. **Act I — The Awakening** (`$6.50 → $7.98`): Post-Nvidia stirrings, skeptical veterans, and the Mar 28 Goldman `+128%` fuse.
  2. **Act II — The Ascent: Wings of Wax** (`$8.07 → $17.45`): Parabolic AI-optical climb into the Jun 1–4 zenith.
  3. **Act III — Peripeteia: The Crack & The Fall** (`$14.38 → $8.37`): From the Jun 5 `-13.5%` summit fracture through the Q2 collapse.
  4. **Act IV — The False Dawn** (`$8.41 → $11.17 → $9.65`): The widest crowd of the year chasing the rebound into the Sep 14 `-13.3%` ambush.
  5. **Act V — Nemesis & The Echo Chamber** (`$10.20 → $6.81`): The Oct 22 `-14.8%` Q3 FCF shock drives tourists out, leaving a shrinking diehard chorus.
- **Four Interwoven Plotlines:** *The Wax Wings*, *The Blood Feud of One Penny*, *The Initiation*, and *The Watchmen & The Island*.
- **Interactive Stage & Forensics:**
  - Proscenium beat-by-beat stage with character portraits, keyboard/mobile navigation, optional sound cues, and auto-play.
  - Synchronized `$NOK` stock timeline scrubber anchored to 14 market reality markers and shock windows.
  - Per-line **Forensic Inspector** and **Backstage Character Dossiers** for the 12 masked regulars (*Daedalus, Icarus, Phaethon, Thersites, Ajax, Solon, Kassandra, Nemesis, Priam, Sisyphus, Telemachus, Orpheus*) plus the Chorus.
  - **Ensemble Interlock Constellation:** interactive coalition graph of bull/bear stances, alliances, rivalries, bridges, and pairwise reply ledger.

## How It Was Created

1. **Corpus Collection & Market Alignment**
   - Harvested **14,568 posts** from **1,228 users** — **14,246** Yahoo Finance Community posts (`$NOK`, `finmb_205573`) supplemented by **322** Wayback Machine–archived posts — aligned against **2,579** daily market bars and **240** interaction/rivalry edges.
2. **Narrative Curation, Anonymization & Verification**
   - Tagged posts (`1,968` tagged nodes) were clustered into recurring character arcs, reply-graph coalitions, and five-act dramatic beats.
   - All real handles were anonymized into classical masks with **0 PII leaks** and **0 raw mention links remaining**.
   - Automated verification checked every staged quote and timeline boundary: **201 / 201 verbatim checks passed** (`146` stage lines + `55` signature quotes) with **0 chronology inversions**.
3. **Standalone Static Build**
   - The compiled dataset lives in [`refs/tragedy_bundle.json`](refs/tragedy_bundle.json), paired with custom character portraits in [`assets/portraits/`](assets/portraits/) and a zero-dependency, self-contained HTML/CSS/JS stage in [`index.html`](index.html) (with `.nojekyll` for direct GitHub Pages hosting).

## Hosting / Local Preview

Because the build is completely static, you can preview it locally with any static server:

```bash
python3 -m http.server 8000
```

To publish on GitHub Pages, open **Settings → Pages**, set **Source** to **Deploy from a branch**, choose **`main`** and **`/ (root)`**, and save.
