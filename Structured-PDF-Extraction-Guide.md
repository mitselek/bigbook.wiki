# Structured PDF Extraction — A Field Guide

This guide captures hard-won lessons from extracting the 4th edition of _Alcoholics Anonymous_ (a 581-page PDF, 68 structural sections, ~2,000 paragraphs) into a faithful JSON representation. We tried three different approaches across several weeks; the third worked. Use this guide if you need to extract a similar book-length PDF into structured content.

## TL;DR

- **Don't** pipe the PDF through `pdftotext` and then try to re-discover structure with regexes. You're reverse-engineering a lossy projection.
- **Do** use PyMuPDF's `get_text("dict")` — it preserves font, font-size, and bounding-box per text span. That is the structural data you want.
- **Do** dispatch one AI subagent per section of the book. Give each agent explicit page-range metadata and a shared conventions document. Let agents propose rule refinements; let a human PO approve between waves.
- **Do** build at least two independent pipelines and diff them. Boundary bugs hide until you compare.

## The extraction problem

A book PDF like the Big Book contains rich structural information: chapter headings in a specific font-size, body paragraphs wrapping to a fixed column width, drop-caps opening each chapter, numbered lists, tables, footnotes, quoted passages, author sign-offs. A reader-facing application wants this structure as typed blocks — `heading`, `paragraph`, `list-item`, `footnote`, `byline`, `table`, `verse`, `blockquote` — not as a soup of whitespace-separated lines.

The temptation is to reach for `pdftotext -layout` because it's simple. That's a trap. `pdftotext` performs a 2D→1D projection that loses the font, the exact position, and the distinction between a small-font running header and a large-font section heading. Everything downstream becomes "recover structure from whitespace heuristics." Every clever regex you write fails on the next edge case you look at.

Run-down of what we encountered that defeats naive approaches:

- **42 false-positive verses** on dialogue passages — both our first two pipelines mis-classified quoted speech as verse because they detected "short lines starting with quote marks" without checking for the real verse signals (shared x-coordinate, blank-line bracketing).
- **The Twelve Steps fragmented into 24 blocks** — a hanging-indent numbered list where item labels (`1.`–`12.`) sit at column 14 and continuations at column 17. An indent-based paragraph detector treats every continuation as a new paragraph.
- **Cross-line hyphens destroying real words** — `life-and-death` split across lines as `life-and-` / `death` gets rejoined as `life-anddeath` (the middle "and" isn't in the compound-word allowlist).
- **Page-number leaks mid-paragraph** — page numbers at size 12pt in `NewCaledonia-SC` slip through a `size <= 9.5` running-header filter and embed in body text as `"if we 74 expect to live long"`.
- **Section-boundary misattribution** — the last sentence of one story bleeds into the first paragraph of the next because a page-break detection misread a form-feed.
- **Drop-caps with internal whitespace** — `W         ar fever ran high` because the oversized `W` and the small-caps `ar` are on different PDF layers with a coordinate gap.

Each of these is solvable in isolation. The point is: you can't guess them in advance from reading one chapter. You find them by extracting the whole book and diffing the output against ground truth.

## What didn't work

### Approach 1: `pdftotext` + regex pipeline (TypeScript)

Feed `pdftotext -layout` output through a chain of normalizing transforms: strip running headers, rejoin cross-line hyphens, detect paragraph boundaries by indent, classify blocks by opening-line patterns.

The failures, with counts against our 68-section ground truth:

| Bug class                          | Count  |
| ---------------------------------- | ------ |
| False-positive verse blocks        | 42     |
| Twelve Steps as one giant paragraph | 12 steps all in 1 block |
| Verse blocks with truncated text (Hampshire Grenadier missing the 6th line) | 1 |
| `Chapter N` label emitted as heading | 11 |
| Byline blocks missing entirely     | all 3  |
| Tables flattened to prose          | 1 (resentment inventory) |
| Blockquotes missing entirely       | all 12 |

**What we learned:** regex-over-text is fundamentally limited because the information you need — font size, coordinates, italic flag — was discarded upstream by `pdftotext`. You're trying to recover it from whitespace.

### Approach 2: Sequential text-transform pipeline (Python)

Instead of one big regex pipeline, decompose into sequenced transforms: `m_001.py` strips print-production annotations, `m_002.py` removes running headers, `m_003.py` rejoins hyphens, etc. Each stage writes to `.txt` so a human can sanity-check.

**Better in several ways:** individual stages are auditable; list-item detection improves dramatically (the Twelve Traditions rendered cleanly); heading kind is typed; ~99% character-level overlap with the ground-truth text.

**But** it shares the fundamental limitation — input is still `pdftotext`. Structural information is still reconstructed from whitespace and line-level patterns. Consequences:

- **0 verses detected** (opposite failure mode of Approach 1)
- **12 list-items per Twelve Step** instead of 12 (each step fragmented into "truncated label + continuation paragraph")
- **Section-boundary misattribution** between `story-window-of-opportunity` and `story-my-bottle-my-resentments-and-me` — 3,000 characters of one story absorbed into the other, visible only in character-count diff
- `blockquote` and `byline` kinds unused

## The winning approach

Use **PyMuPDF** (`import pymupdf`; legacy alias `fitz`) and call `page.get_text("dict")`. You get a hierarchical structure: pages → blocks → lines → spans. Each span has `text`, `font`, `size`, and `bbox`. That is the data you want for structure detection.

Then wrap the per-section extraction in an AI subagent architecture:

1. Build section metadata first — a flat list of `{id, kind, title, pdfPageStart, pdfPageEnd, parentGroup?}`.
2. Dispatch one subagent per section with the metadata + a shared conventions document.
3. Subagents write their own extraction script under `.tmp/`, run it against the PDF, and emit `<section-id>.json` + `<section-id>.md` (a freeform problems report).
4. Review between waves of subagents; accept or reject rule refinements; add accepted rules to the conventions document so subsequent waves apply them.

The key insight: **structural quirks are section-specific**, so section-isolation is the right boundary. When a bug surfaces in one agent's output, it doesn't corrupt the others. Each agent proposes a fix to the shared conventions; the next wave applies it.

Our run produced **2,094 blocks across 68 sections**, with `paragraph` (1,883), `list-item` (110), `heading` (69), `footnote` (15), `blockquote` (12), `byline` (3), `table` (1), `verse` (1) — every structural feature the book actually has, typed correctly.

## The methodology

### Start with the outline

If the PDF has a built-in outline (`mutool show <pdf> outline`), use it directly. Each outline entry becomes a section with a page-start.

If there's no outline (the Estonian edition of our book had none), scan the printed table-of-contents page and build the outline manually. Pages are easy to identify by searching for section titles at heading font-size. We used:

```python
page = doc[pn]
d = page.get_text("dict")
for block in d.get('blocks', []):
    for line in block.get('lines', []):
        max_size = max((span['size'] for span in line.get('spans', [])), default=0)
        if max_size >= 13.0:
            # candidate heading
```

Body text in our book was 12.0pt. Headings 13.5pt (or 14.0pt in the Estonian edition). Running headers/footers 9.0pt. Your book will have its own fingerprint.

### Build the conventions document as a shared prompt

This is the single most important artifact. It contains:

- Schema (TypeScript interface for the output JSON)
- Block-id scheme (we used `<section-id>-<prefix><NNN>` with per-kind prefixes `h` / `p` / `l` / `q` / `v` / `f` / `t` / `b`)
- Emit-vs-drop rules (chapter labels drop, page numbers drop, section titles emit)
- Text normalization rules (ligatures, hyphens, curly quotes, em-dashes)
- Detection heuristics (font-size for heading, y-position for running header, etc.)
- Known useful facts (body font, body margins, drop-cap font)
- **Evolution log** — a dated history of accepted/deferred proposals, so you can trace why each rule is what it is

Every subagent reads the full conventions document at the start of its task. The document becomes the shared prompt across dozens of parallel agents.

### Scale with waves

We used a Fibonacci-ish ramp: 1, 2, 3, 5, 8, 13, 18, 18 = 68 sections over 8 waves. This worked well because:

- **Wave 1 (pilot)** surfaces the most obvious bugs with minimal dispatched agents.
- **Waves 2-3** test variety (chapter + story + appendix) while rules are still maturing.
- **Waves 4+** scale up once the conventions stabilize.

Between every wave, a human PO:

1. Skims each agent's problems report (the `.md` file)
2. Reviews the JSON for obviously wrong output
3. Decides on each proposed rule change — accept (add to conventions, propagate to next wave), defer (add to deferred list), or reject (tell the agent to conform)

This gate matters. Agents occasionally propose over-narrow or over-broad rules; the human caught several that would have caused regressions if blindly accepted.

### Retro-fix vs defer

Accepted proposals mean existing extracted sections may now be wrong. Two options:

- **Retro-fix** by a targeted find-replace across prior outputs (we did this 5 times across the run — always small, surgical edits).
- **Defer** — live with known artifacts in older outputs and document them in the evolution log. Re-running 67 subagents for every rule change is wasteful.

Our rule of thumb: retro-fix if the fix is a single-line find-replace and the artifact is actually wrong (not "style might be better"). Otherwise, defer.

## The technical playbook

### PyMuPDF basics

```python
import pymupdf
doc = pymupdf.open(pdf_path)
for pn in range(pdf_page_start - 1, pdf_page_end):  # 0-indexed
    page = doc[pn]
    d = page.get_text("dict")
    for block in d.get('blocks', []):
        for line in block.get('lines', []):
            spans = line.get('spans', [])
            text = ''.join(span['text'] for span in spans)
            # Line-level properties
            max_size = max((span['size'] for span in spans), default=0)
            fonts = {span['font'] for span in spans}
            x0, y0, x1, y1 = line['bbox']
```

Key APIs:
- `get_text("dict")` → page → blocks → lines → spans (the core structural dump)
- `get_text("text")` → plain concatenated text (useful for sanity-checking)
- `get_text("rawdict")` → down to individual characters with bbox (for letter-spaced numerals, superscripts)
- `get_text("blocks")` → coarser grouping, useful for block-level layout

### Font-size heuristics

Print the font-size histogram of your book's body pages before you extract. Typical profile:

| Size | What it probably is                       |
| ---- | ----------------------------------------- |
| 9pt  | Running headers, page numbers, footnotes  |
| 11pt | Italic subtitle/deck, small-caps tails    |
| 12pt | Body text                                 |
| 12.5-13.0pt | Chapter-label (italic)             |
| 13.5pt | Section heading (chapters)              |
| 14.0pt | Section heading (front matter)          |
| 18pt (ParkAvenue or similar) | Small lead-in cap     |
| 51pt (ParkAvenue or similar) | Drop-cap              |

Cross-check size with position (`y0`) and font name. A 9pt line at `y0 < 50` is almost certainly a running header. A 9pt line in the middle of a page is a footnote.

### Running-header drop

```python
# Combined rule: page tops have small-font runners AND/OR numeric-only page numbers
if y0 < 50 and (max_size <= 9.5 or text.strip().isdigit()):
    continue  # drop
```

The critical `isdigit()` branch catches 12pt page numbers that slip past the `size <= 9.5` check. We missed this in early waves and produced mid-paragraph `"...if we 74 expect to live long..."` artifacts.

Front-matter pages may have no running header at all — their section title lives in the `y0 < 50` zone at full heading size. Don't blindly drop by y alone.

### Paragraph-boundary detection

Two strategies, use either depending on section layout:

1. **First-line indent** (most body text): paragraph starts when `x0 > body_margin + N` (typically +12pt). Continuation lines sit at `body_margin`.
2. **Y-gap + terminal punctuation** (front matter with no first-line indent): new paragraph when y-gap exceeds a threshold (we used 20pt) OR when the previous line ended in `.!?":`.

Combine them: check first-line indent if the section uses it, fall back to terminal-punctuation otherwise.

### Cross-line hyphenation

When a line ends in `-`, you have four possibilities:

1. Strip-and-join (most cases): `emo-` / `tion` → `emotion`.
2. Preserve hyphen (compound prefix allowlist): `self-` / `pity` → `self-pity`.
3. Preserve hyphen (multi-hyphen compound): `life-and-` / `death` → `life-and-death`.
4. Preserve hyphen (uppercase continuation): `Mic-` / `Mac` → `Mic-Mac`.

Keep the allowlist **narrow**. Don't include `re-`, `pre-`, `sub-`, `super-`, `ex-` — they produce false positives on `remember`, `return`, `prepare`, `submit`, `experience`, `explanation` which overwhelmingly outnumber genuine compounds. We learned this by over-including and fixing it later.

For multi-hyphen compounds, require the middle word to be a **connector** (`and`, `to`, `a`, `in`, `of`, `or`). This correctly preserves `life-and-death` and `face-to-face` while stripping `self-centered-ness` (middle word isn't a connector).

### Drop-cap handling

Drop-caps are oversized first letters in a different font (typically ParkAvenue at ~51pt). They sit at the top-left of the first body paragraph. Merge them into the first word without emitting a separate block:

- `W` + `ar` → `War` (no space; drop-cap is the first letter)
- `I` + `was born` → `I was born` (space; drop-cap is a standalone word)

There's a narrow-glyph exception. Wide glyphs (`W`, `M`, `P`) need a wrap-zone x-offset of `+35`; narrow glyphs (`I`, `J`) need `+20` or body lines at wrap indent get misread as new paragraphs.

PyMuPDF may also emit a NUL byte (`\x00`) after the drop-cap glyph. Always `text.replace('\x00', '')` during normalization.

Front-matter has a variant: small lead-in caps at ~18pt (e.g., `T` + `HIS IS` in Preface, `WE OF` in Doctor's Opinion). Same merge rule, different font size.

### List detection

Trigger on marker at line start:

- Arabic numbered: `^\d{1,2}\.\s`
- Roman numbered: `^[IVX]+\.\s`
- Word-numbered: `^(One|Two|Three|...|Twelve)[\u2014-]\s?`
- Lettered: `^\([a-z]\)\s`

Continuation lines have greater leading whitespace than the marker line (hanging indent) AND no marker. Absorb continuations into the current list-item until the next marker, a blank line, OR a return to body-margin indent.

Critical: items can span multiple lines with the marker font AND tail font differing. The Twelve Steps use `NewCaledonia-SC` for item labels and `NewCaledonia` for continuations. Track font explicitly rather than assuming it's uniform within an item.

### Table detection

The single table in our book (the resentment inventory) has three columns with different x0 coordinates:

```
x ≈ 52   x ≈ 127   x ≈ 238
I'm resentful at | The Cause | Affects my
...
```

Cluster lines by y-coordinate band (rows) and within each row, cluster spans by x-coordinate (cells). Emit as a new `table` kind with `rows: string[][]` field + text serialization using pipes and newlines for fallback-readable rendering:

```
I'm resentful at | The Cause | Affects my
Mr. Brown | His attention to my wife | Sex relations
...
```

### Verse detection

Verse is the trickiest. Be strict — our first pipeline over-detected 42 times on dialogue.

True verse signals (all three required):

1. **Consistent short lines** — line lengths < 50 characters, low variance across the stanza
2. **Shared x-coordinate** — all verse lines center-indented at the same x, different from body margin
3. **Bracketed by opening and closing quotes** or blank lines

Explicitly NOT verse:
- Dialogue turns (short lines starting with `"` but at body indent)
- Italic pull-quotes (italic font but at body indent)
- Quoted scripture or song titles inline in prose

The only true verse in our book is the Hampshire Grenadier tombstone in chapter 1 (6 lines). If you find "many verses" in a prose book, your detector is wrong.

### Text normalization checklist

Always apply:

- **Ligatures**: U+FB01 `ﬁ` → `fi`, U+FB02 `ﬂ` → `fl`, U+FB03 `ﬃ` → `ffi`, U+FB04 `ﬄ` → `ffl`, U+FB00 `ﬀ` → `ff`, U+FB05 `ﬅ` → `st`.
- **NUL byte**: `\x00` → strip (PyMuPDF artifact after drop-caps).
- **Soft hyphen**: `\xAD` → strip.
- **Curly quotes**: preserve. Don't flatten `""`/`''` to ASCII.
- **Em-dash**: preserve. Do NOT insert a space when joining a line that ends with `—` OR starts with `—`.
- **Cross-line hyphen**: see above.

After flattening small-caps to regular case, re-capitalize the pronoun `I` (`\bi\b → I`). Proper nouns like `sunday` or `african-american` lose capitalization in small-caps too — extending the re-capitalization to weekday/month/nationality names is open-ended and we left it as a known gap.

## Edge case catalog

Things we've seen across 68 English and (in-progress) 67 Estonian sections:

| Edge case | Handling |
|---|---|
| Running page number at body font-size (12pt) | `y<50 AND (size<=9.5 OR isdigit)` |
| Drop-cap with NUL byte | Strip `\x00` during normalization |
| Drop-cap + body on same PyMuPDF line | Handle both layouts (alone OR pre-joined) |
| Narrow-glyph drop-cap wrap-zone | `+20` x-offset vs `+35` for wide glyphs |
| Multi-line appendix heading (`I` / `TITLE`) | Merge with space; parenthesized disambiguator merges too |
| Letter-spaced heading numerals (`V I I`) | Collapse whitespace before merging |
| Small lead-in caps (18pt) vs chapter drop-cap (51pt) | Same merge rule, different font size |
| Facsimile page (all text at 9pt) | Text-match heading detection first; exclude from running-header drop |
| Two-line story title (`THE HOUSEWIFE WHO DRANK` / `AT HOME`) | Same merge as appendix headings |
| Multi-paragraph subtitle (italic deck with multiple indents) | Honor source typography — emit multiple paragraphs |
| Editorial interlude (smaller font, own indent, stage-direction brackets) | `blockquote` kind |
| Byline: story sign-off vs signed-letter vs epigraph attribution | All three use `byline` kind |
| Multi-line byline join (`Sincerely,` + `Name`) | Single byline with `", "` separator |
| Cross-page paragraph continuation | Right-margin carry-over (indented) or terminal-punctuation (no-indent) |
| Superscript fraction (`1⁄2`) with tiny denominator on separate line | Fold tiny line into host after `⁄` character |
| Inline font change mid-row | Row-merge pre-pass: cluster by y-band, sort by x0, concatenate |
| `A.A.` in heading | Per-section — some rendered as `A.A.`, others as `ALCOHOLIC ANONYMOUS` |
| Copyright page with no heading | `BookSection.blocks[0].kind != "heading"` is valid |

## Convergence validation

Once you have one extraction, build a second pipeline — even a naive one — just for convergence checking. We had three, and the third-way diff caught a real bug in the second pipeline that would otherwise have shipped.

Metrics we used:

1. **Section-count match** — all three pipelines produced all 68 sections in document order. Easy to check.
2. **Block-kind totals** — reveals which pipeline under/over-detects each kind (Approach 1 had 42 verses vs Approach 3's 1; Approach 2 had 0 vs Approach 3's 1).
3. **5-gram Jaccard similarity** on concatenated block text — ≥0.99 means agreement. Below 0.97 means something real diverges.
4. **Character-length per section** — sections where one pipeline differs by >500 chars often indicate section-boundary misattribution or content loss. This is how we caught the story-boundary bug in pipeline 2.

Bake these into a script. Run it every time you make a rule change.

## Wave discipline tips

- **Start small.** Wave 1 is one section. You'll find bugs. Don't fan out 20 agents until the obvious ones are patched.
- **Pick pilot sections strategically.** Use a section that stresses the most features you expect to handle: drop-cap + dialogue + verse + footnote in one.
- **Mix kinds per wave.** Each wave should include at least one chapter, one story, and one appendix (if your book has those kinds). Divergent layouts surface divergent bugs.
- **Read the reports, not just the JSONs.** Agents flag uncertainty in the `.md` report. Missed flags become silent regressions.
- **Retroactively verify when narrowing a rule.** If a later wave narrows a rule, scan previous waves' outputs for the pattern the rule was too loose about — you may have committed artifacts you now know are wrong.
- **Defer is a valid answer.** Some rules need lexical dictionaries we don't want to build (`pay-day` vs `payday`, `low-down` vs `lowdown`). Log them in the evolution log and move on.

## Cross-language application

We're mid-extraction on the Estonian edition of the same book at the time of writing. Observations so far:

- **Book structure is 95% identical** (67 sections vs English's 68; Estonian is missing the A.A. Pamphlets catalog).
- **Diacritics pass through cleanly** via PyMuPDF. `õ ä ö ü` arrive as Latin-Extended codepoints.
- **Compound-word allowlist is completely different.** English compounds (`self-`, `well-`, `co-`) don't exist in Estonian. The Estonian allowlist starts empty and fills by discovery.
- **Conventions doc split:** the parent (English) conventions remain the baseline. A small Estonian companion document records language-specific additions only. Rules applicable to both languages live in the parent.

General principle: the **methodology** transfers completely (per-section subagents, waves, conventions doc, review gates). The **rule content** is partly language-specific. Plan for ~80% rule reuse, ~20% language-specific evolution.

## Common pitfalls

- **"I'll just use `pdftotext`, it's simpler."** You'll spend a week recovering structural information from whitespace. Switch to PyMuPDF on day one.
- **"One big regex pipeline will work."** It won't. Every new section you look at breaks something.
- **"I'll extract without a conventions doc."** You'll re-debate the same rules with every subagent. The conventions doc is the shared prompt.
- **"Font size alone is enough to detect headings."** It isn't. Front-matter headings are often at different sizes than chapter headings. Always combine with y-position and text content.
- **"I'll skip the review gate between waves to go faster."** You'll propagate early bugs across dozens of sections.
- **"I'll trust the first pipeline to be correct."** Build a second one. Diff them. You'll find something.
- **"Dropping by `y0 < 50` alone is fine."** It kills front-matter section titles. Always combine with font size.
- **"I'll over-generalize the rule to catch this edge case."** Over-generalization catches the one case you wanted and 30 false positives elsewhere. Prefer narrow, explicit rules.

## Related artifacts in this repository

- **Source PDF**: `legacy/assets/AA-BigBook-4th-Edition.pdf` (English), `legacy/_source/BIGBOOK layout.pdf` (Estonian)
- **Conventions doc (English, primary baseline)**: `docs/superpowers/specs/2026-04-18-structured-extraction-conventions.md`
- **Conventions doc (Estonian companion)**: `docs/superpowers/specs/2026-04-18-structured-extraction-et-conventions.md`
- **Design specs**: `docs/superpowers/specs/2026-04-18-structured-extraction-design.md`, `docs/superpowers/specs/2026-04-18-structured-extraction-et-design.md`
- **English outputs**: `data/extractions/structured/<section-id>.json` + consolidated `en-4th-edition.json`
- **Estonian outputs**: `data/extractions/structured-et/<section-id>.json` (in progress)
- **Earlier (deprecated) approaches**: `scripts/extract-en-book/` (normalize.ts pipeline), `data/extractions/migrations/` (Python sequential transforms)

## Closing note

The single biggest lesson: **the PDF already encodes the structure you want**. Your job is to read it with the right tool, not to re-derive it from text. PyMuPDF reads it. Per-section subagents keep the failure surface small. A living conventions document makes the work scale. Wave review keeps it honest.
