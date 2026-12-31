# AGENTS.md - Revision sheets (k-tex asset)

Canonical template: `~/.agents/skills/k-tex/assets/template_revisions/`
(source of truth; full doctrine -> `k-tex` SKILL.md, section Revision Sheets).

You are reading either that template, or a course `revisions/` folder copied from it.
**The rules below apply to both.**

This folder is an **embedded LaTeX project**, so its own name follows the project naming
convention: **all lowercase, no underscore** (as in `revisions/`). The files inside follow
the scheme described below, also all lowercase.

## What this is

Dense revision sheets (fiches de révision) that pack a whole course onto minimal pages:
8pt landscape A4, the page split in **3 columns** (`multicol`), 0.5cm margins, compact
lists, grayscale `mybox` highlights for definitions and key concepts. Every square
centimetre has to earn its place.

## Golden rule: COPY, never symlink

To start a course, **copy** this whole folder into the course directory (for example
`revisions/`, next to the course material), then adjust it.

**Never create symlinks to template files.** Two reasons, both proven:

1. Several KπX mounts (the Google Drive FUSE mount, `~/Gdrive_X`) do not support
   symbolic links at all: `ln -s` and `cp -a` of a symlink fail with
   `Input/output error` (EIO, confirmed 2026-09-17).
2. A file edited in one place must not silently change in twenty others.

For that reason the `Makefile` and `scripts/check-dashes.sh` shipped here are **real
self-contained copies of the canonical gate**, not the symlinks used elsewhere in the `.agents` kernel; refresh them from `$HOME/.agents/scripts/check-dashes.sh` after any change.

## File naming: one file per lesson, one file per PC

Number every file and repeat the lesson number in its name:

* **Lessons**: `1_<short_title>_lecon1.tex`, `2_<short_title>_lecon2.tex`, `3_..._lecon3.tex`, and so on.
* **PC sessions** (*petite classe*, typically the scientific courses): `pc1_<short_title>_pc1.tex`,
  `pc2_<short_title>_pc2.tex`, and so on.

There is **no generic `1.tex`** in a real course folder: the file name must say which
lesson or which PC it holds. The template ships `1_titre_lecon1.tex` only as a placeholder
example.

## Wiring `main.tex`: each PC follows its lesson

`main.tex` imports every file **in teaching order, interleaving each PC right after the
lesson it belongs to**:

```latex
\input{1_..._lecon1}
\input{pc1_..._pc1}
\input{2_..._lecon2}
\input{pc2_..._pc2}
```

A PC is the *petite classe* attached to a lesson: it is read right after that lesson, so it
is placed right after it. **Never group the PCs at the end of the document.**

## Mandatory markers: the lessons must be visible

A printed sheet is read fast, so the reader must see at a glance which lesson a block
belongs to. Every lesson file therefore opens with a **visible, uppercase marker**:

```latex
\section{LECON 1 : TITRE DE LA LECON EN MAJUSCULES}
```

Every PC file follows the same rule, with its own label, and the content goes underneath:

```latex
\section{PC1 : TITRE DU PC EN MAJUSCULES}
```

The marker is the anchor of the sheet. It is what makes the document navigable: without
it, a reader cannot tell where lesson 2 starts and lesson 1 ends.

## Hard size budget: between 900 and 1200 pure words per sub-file

Each `.tex` sub-file must land **between 900 and 1200 pure words**, and the count is taken
on the **rendered PDF**, never on the source.

**Why the rendered PDF.** The PDF is what gets read and revised from. A source can be
complete while the print is not: a single unclosed brace makes LaTeX abort and drop
everything after it, with the build still reporting success (proven 2026-09-18 on the
Gouvernance sheet, 4 sections missing, `make build` returned 0). Measure the artifact.

**Why words rather than characters.** A character count is polluted by markup: every
`\subsection`, `\textbf` and `mybox` counts in the source and never appears on the page.
Measured on the same day, on the two sheets of this house: Opera printed 770 words against
Gouvernance 723 (**6% less content**), while their pure character counts printed 3617
against 3566 (1.4% apart) and their **source** character counts were **inverted** (3967
against 4048). Words track content; characters track formatting.

How to measure, on the built PDF:

```bash
pdftotext build/main.pdf - | wc -w
```

Rationale, and both bounds matter:

* **the ceiling (1200)** keeps a lesson on a single sheet that can still be scanned quickly;
* **the floor (900)** guarantees that the sheet actually carries the lesson. A sheet below
  the floor is either not a lesson, or the sign that it was cut too aggressively.

If a sub-file prints above 1200, split it or cut it. If it prints below 900, go back to the
source material (professor slides, transcript, course notes) and put the missing content
back in. Reference points at the moment this rule was written: Opera 770 printed words,
Gouvernance 723, both to be raised to the floor.

## Style: intuitive formality, pragmatic side

These sheets follow KπX's teaching style. The order in which a concept is introduced
matters more than the amount of information. For every concept, respect this progression:

1. 🧩 **Preoccupation** - what problem does this solve, and why should anyone care?
2. 💡 **Intuition** - the key idea in plain language, on the simplest possible case first.
3. 🔓 **What it unlocks** - what becomes possible once this is understood.
4. 📐 **Formalism** - only then the definition, the notation, the exact statement.

Additional rules inherited from that style:

* **Pragmatic first.** Never open with a sterile definition. Start from the concrete
  obstacle, then elevate to the concept.
* **Simplest case before the general case.** A toy case is the portal to the abstraction,
  never the other way round.
* **Announce the why before the what.**
* **Name a concept only once it has been earned**, at the end, as the need to agree on a
  name.
* **Signal divergence between sources** instead of silently arbitrating.

Two practical limits, specific to these LaTeX sheets:

* **No emoji.** The sheet is typeset with `pdflatex`, which cannot render them. Carry the
  emphasis with **bold**, the `mybox` environment, and short labelled sections instead.
* **Keep it scannable.** Short bullets over long sentences, bold key terms, one `mybox`
  per concept that deserves to be remembered.

## Language policy

**Write every sheet in the language of the source material it comes from**, before
distributing anything:

* a lecture recording (audio, voice memo, transcription) -> the language spoken in it;
* a course markdown or slide PDF -> the language written in it.

Do not translate a French lecture into English, and do not mix two languages in one sheet.
Each sheet should record which source it was built from, so the language rule stays
verifiable.

## Files

* `assets/tokens.tex` - copy from `k-tex/assets/tokens.tex` (k-ui bridge; L1 Brume default)
* `main.tex` - formatting and imports (3-column layout, lesson inputs then PC inputs).
* `1_titre_lecon1.tex` - placeholder example; replace it with `<n>_<title>_lecon<n>.tex` files.
* `Makefile` - `make check` (dash gate), `make build` (check, then compile), `make push`.
* `scripts/check-dashes.sh` - real self-contained copy of the canonical em-dash gate `$HOME/.agents/scripts/check-dashes.sh` (see the golden rule); refresh from it after any change.
* `.gitignore` - build debris, except the final PDF inside `build/`.

## Build

```bash
make build      # runs the dash gate first, then latexmk
```

The artifact is **`build/main.pdf`**. There is no copy to the folder root: `build/main.pdf`
is the deliverable, and it is the only build output tracked by `.gitignore`
(`build/*` + `!build/*.pdf`). Open the PDF from `build/`.
