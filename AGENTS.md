Liberation Fonts is a collection of 12 typefaces (Sans, Serif, Mono ×
Regular/Bold/Italic/BoldItalic) metric-compatible with Arial, Times New
Roman and Courier New. Sources are FontForge `.sfd` files; everything
else (ttf/woff/svg/eot) is generated.

## Repository layout

- `src/*.sfd` — the ONLY editable font sources (12 files). Never edit
  generated TTFs; never hand-edit SFD text — always use the FontForge
  Python API (`fontforge -lang=py -script <script.py>`).
- `scripts/` — build scripts. `sfd2ttf.pe` builds one TTF:
  `fontforge -lang=ff -script scripts/sfd2ttf.pe src/<Name>.sfd`
  (writes `src/<Name>.ttf`). `fontexport.pe` for other formats.
- `Makefile` — `make ttf`, `make 4web`, `make dist` (release tarballs).
- `docs/CVTSpecs.csv` — TrueType CVT hinting specs.

## Toolchain / access

- `fontforge` CLI. Python API via `fontforge -lang=py -script file.py` (NOT `ffpython`).
- `fontlint` — lint generated TTFs.
- `python3` with `fontTools` and `PIL` — used for validation and proof
  rendering. PIL loads TTFs directly by path (no font install needed).

## Ground rules (MANDATORY)

1. **Plan first**: share the plan with the repo owner and wait for
   approval before implementing.
2. **Branch per issue/feature**: `git checkout -b issue-<n>-<slug>`
   from `main`.
3. **Never push to GitHub.** Leave that to the owner.
4. **Back up before editing**: copy the original `.sfd` to
   `./tmp/old_src/` (create it if missing) before any modification.
5. **Render proof of every change**: write before/after renders to
   `./tmp/render/` in black-on-white, and give the owner a standalone
   CLI command to reproduce the render manually.
6. **Always produce `comparison.png`** at repo root: the old-vs-new
   rendering diff, black text on white background. It is git-ignored —
   do NOT commit it; the owner attaches it to the PR via GitHub
   drag-and-drop.
7. **No binaries in commits** (PNGs, TTFs, tarballs). Keep the working
   tree clean; `tmp/` is scratch space (consider adding `tmp/` to
   `.gitignore`).
8. **One squashed commit per issue** in `git log`. Add the trailer
   `Co-authored-by: Pi (GLM 5.3) <noreply@local>` at the end of the
   commit message.

## FontForge SFD editing — API pitfalls (verified the hard way)

- **`f[int]` looks up by encoding SLOT, not Unicode codepoint.** With
  this repo's `Encoding: UnicodeBmp` + `UnicodeInterp: none`, slots and
  codepoints disagree. To find a glyph by Unicode, iterate
  `for g in f.glyphs(): match g.unicode`, or look up by glyph name
  `f['onesuperior']`.
- **`g.transform((a,b,c,d,e,f))` also scales the advance width.** Always
  set `g.width` explicitly AFTER transforming.
- Replace outlines safely: `tg.clear(); tg.foreground = src.foreground;
  tg.transform(mat); tg.width = w; tg.ttinstrs = ()`.
- **`g.ttinstrs`** returns bytes and is assignable; `g.ttinstrs = ()`
  clears stale TrueType instructions (mandatory after outline surgery —
  stale instructions corrupt rendering).
- After edits run `g.autoHint()` to regenerate PostScript hints.
- `g.references` exposes component refs; guard with
  `len(g.references) == 0` before measuring outlines.
- **FontForge rewrites the whole SFD on save.** Diffs are large (hundreds
  of lines) even for small edits — that is normal. Verify the diff only
  touches intended glyph blocks; a load+save round-trip with no edits
  produces ~12 noise lines in these files.

## Font design conventions (measured from src/*.sfd)

### Global metrics — identical in all 12 faces

- Em size 2048, ascent 1638, descent 410.
- Vertical metrics and slant vary by family:

| Family | cap height | x-height | italic angle | weight classes (OS/2)   |
|--------|-----------|----------|--------------|-------------------------|
| Sans   | 1409      | 1082     | -12°         | Book/Bold (400/700)     |
| Serif  | 1341      | 940      | -16.333°     | Book/Bold (400/700)     |
| Mono   | 1349      | 1082     | -12°         | Book/Bold (400/700)     |

Read them from the font (`f.capHeight`, `f.xHeight`, `f.italicangle`)
rather than hardcoding — this table is a reference, not a substitute.

### Glyph inventory and coverage (~2400-2650 glyphs per face)

- Script coverage is IDENTICAL across all three families: Latin
  (~913 glyphs), Greek (356), Cyrillic (274), Hebrew (133), Coptic
  (14), plus modifier letters (179), combining marks (137), box
  drawing (40), and blackletter (13). OpenType script tags in use:
  DFLT, latn, grek, cyrl (with MKD/SRB language systems), hebr,
  copt, bopo.
- Encoding is `UnicodeBmp` in Sans-Regular/Bold but `Custom` in all
  other faces — never assume encoding slot == Unicode codepoint.
- Liberation Sans/Serif/Mono are metric-compatible with Arial /
  Times New Roman / Courier New: **advance widths must not drift**
  from those reference metrics.

### Glyph naming conventions

- Small figures: `<digit>.sups` / `<digit>.subs` — EXCEPT the
  Latin-1 superscripts, which are named `onesuperior`,
  `twosuperior`, `threesuperior` (U+00B9/B2/B3), and `zero.sups`
  (U+2070). When adding a small figure, follow the `.sups`/`.subs`
  convention.
- Other suffixes found in all faces: `.cap` (13 — cap-form variants),
  `.uc` / `.lc` (8 each — script-specific case forms), `.alt1`…
  `.alt15` (localization alternates, e.g. Serbian/Macedonian
  Cyrillic forms), `.cyr`, `.dotless`, `.short`, `.notdef`, `.null`
  (Serif also has one `.x`). Reuse these suffixes for consistency.

### Spacing conventions

| Family | digits    | text glyphs          | kerning                        |
|--------|-----------|----------------------|--------------------------------|
| Sans   | tabular 1139 | proportional (A=1366, a=1139, space=569) | heavy: ~2000 glyphs carry GPOS pair kerning |
| Serif  | tabular 1024 | proportional (A=1479, a=909, space=512)  | medium: ~868 kerned glyphs     |
| Mono   | tabular 1229 | MONOSPACED — every spacing glyph = 1229  | none (monospace)               |

- Small figures: Mono tabular (1229); Serif tabular per style
  (614/712/714 across the four styles); Sans proportional (ink
  width + ~2×116 optical bearings, ink roughly centered).
- Mono's zero is slashed (3 contours) — anything derived from it
  (⁰, ₀) inherits the slash by design.

### Small figures (super/subscripts)

- Derived from the base digits by a NON-UNIFORM scale (x ≠ y).
  Always MEASURE the existing consistent group in the target font
  and match it — parameters differ per family AND per style:
  Mono and Serif subscripts are exact 0.600/0.600 copies of their
  digits; Serif sups y×0.6 with an x-scale cluster ~0.62–0.64;
  Sans sups are per-style measured (Regular x×0.6334/y×0.5758,
  baseline +525.3). Never copy parameters across faces or styles.
- Small figures carry NO TrueType instructions (unhinted).

### OpenType features

- GSUB: `sups` and `subs` single substitutions (digits → small
  figures), registered for DFLT/latn/grek/cyrl/hebr/copt/bopo;
  Hebrew has `dlig` and `ccmp` lookups.
- GPOS: `kern` (see table above), `mark`/`mkmk` attachment
  lookups (mainly Hebrew), single/pairwise positioning.
- When adding feature entries, guard against duplicates via
  `g.getPosSub(subtable)` before `src.addPosSub(...)`.

### Hinting

- ~80–88% of base glyphs carry TrueType instructions (e.g. Mono-
  Regular 2136/2424) — hand-tuned against `docs/CVTSpecs.csv`.
  Preserve instructions on untouched glyphs.
- When replacing an outline, clear stale instructions
  (`g.ttinstrs = ()`) and regenerate PS hints (`g.autoHint()`);
  leave small figures unhinted to match the existing group.

### Name table metadata

- Family: "Liberation Sans" / "Liberation Serif" / "Liberation
  Mono"; styles Regular, Bold, Italic, BoldItalic; UniqueID prefix
  "Ascender - Liberation ...". Copyright string: "Digitized data
  copyright (c) 2010 Google Corporation. Copyright (c) 2012 Red
  Hat, Inc." — do not alter these in glyph work; version bumps go
  through `scripts/fontfile_version_update.py` at release time.

## Validation workflow (run ALL before committing)

1. Build: `fontforge -lang=ff -script scripts/sfd2ttf.pe <fixed>.sfd`
   must succeed.
2. `fontlint` the new TTF and compare with the pre-change build:
   error summaries must be IDENTICAL to the pre-change build (e.g.
   Sans-Regular baseline: 2 self-intersecting, 3 wrong-direction, 5
   missing-extrema — pre-existing, untouched glyphs).
   New errors mean the edit broke something.
3. GSUB check: all expected substitutions present in the built TTF.
4. Metric check: bounding boxes/stems of touched glyphs must match the
   reference group (measure ink bboxes via contour flattening, stems
   via scanline widths).
5. Render `comparison.png` (PIL, black on white) and hand the owner a
   standalone reproduce command.

## Proof rendering (no font installation)

```python
from PIL import Image, ImageDraw, ImageFont
font = ImageFont.truetype("/path/to/font.ttf", 64)
img = Image.new("RGB", (width, height), "white")   # white bg, black text
ImageDraw.Draw(img).text((x, y), "test string", font=font, fill="black")
```
Test string for superscript/subscript work:
`0123456789  X⁰¹²³⁴⁵⁶⁷⁸⁹  X₀₁₂₃₄₅₆₇₈₉`
Always init the canvas WHITE and draw BLACK (black-on-black renders
blank images). Missing codepoints render as blanks/notdef in the
"before" font — that itself is evidence.
