---
name: k-tex
description: >
  KπX LaTeX architecture & compilation workflows  -  latexmk multi-pass, pdfunite merging,
  two canonical report archetypes (envision-copilot-rapport & culling-rapport),
  and a dense revision-sheet template (template_revisions/).
  Load when creating, editing, structuring, or building any LaTeX project or report  - 
  and ALWAYS when the task is making revision sheets (fiches de révision).
metadata:
  author: KpihX
  scope: templates-workflow
  target-agent: all
allowed-tools: Bash, Read, Write, Edit
---

# KπX  -  LaTeX Architecture & Workflows

> **Design kernel**: load `k-ui/SKILL.md` before designing any document. Reports
> default to **L1 Brume** (never flat `#FFFFFF` ground) and technical/terminal
> reports to **D1 Obsidienne**, via `assets/tokens.tex` (real copy of
> `k-ui/pi-ui/tokens/tokens.tex`, generated from `tokens.css`). The same
> palette feeds `k-presentation/scripts/tokens_pptx.py` (Engine B) and
> Engine A (`assets/pi-deck/vendor/tokens.css`): zero ad-hoc colours.
> **Litote**: k-ui Law 1 governs projected slides; long-form reports and dense
> revision sheets are explicitly labelled **reference exceptions** (read on
> demand, not projected). For companion slides use `k-presentation` with
> `engine: pi-ui-html` (default OS-first themes) or `pptx` (imposed template)
> and the LOCKED non-relaxable `litote.py` gate. Zero em-dash (Law 2) in `.tex`
> prose; zero PII, zero secrets, no hardcoded `/home/<user>` in any asset.

> **Mandatory Agent Reflex:** Before creating, editing, or configuring ANY LaTeX project, agents MUST inspect the reference structures of KπX's canonical LaTeX repos (`Makefile`, `main.tex`, `assets/`, `polytechnique.sty`, `build/`). If absent on disk, clone temporarily to `/var/tmp/kpihx-agents-scratch/` to inspect structure and build patterns.

---

## Tooling & Core Commands

| Tool | Role | Command / Usage |
|------|------|-----------------|
| **`latexmk`** | Automated multi-pass build (handles `pdflatex`, `biber`, cross-refs, and ToC until convergence) | `latexmk -pdf -f -interaction=nonstopmode -output-directory=build main.tex` followed by `grep -q '^!' build/main.log` and `test -s build/main.pdf` (no `\|\| true`) |
| **`pdflatex`** | Underlying TeX compiler (called by `latexmk`) | Driven via `latexmk`; standalone only for single-pass dry runs |
| **`pdfunite`** | Lossless PDF concatenation (`poppler-utils`)  -  appends external PDFs (form fields, signatures) without re-encoding | `pdfunite build/main.pdf assets/Fiche_Evaluation.pdf build/main_final.pdf && mv build/main_final.pdf build/main.pdf` |
| **`pdfminer.six`** | Font audit (family, size, occurrences) via `k-pdf` | `uv run --with pdfminer.six python $HOME/.agents/skills/k-pdf/scripts/pdf-fonts.py build/main.pdf output.txt` |
| **`libs/humanize`** | Centralized PROSE dash gate (single source of truth)  -  `libs/humanize/humanize_lib.sh` / `.js` / `.py` twins + `scripts/check-dashes.sh` + `skills/k-opencode/scripts/plugins/opencode-hooks/modules/guards/humanize.ts` (currently disabled in `guards.ts`) | Sourced by `scripts/check-dashes.sh`; JS twin used by `humanize.ts` |

---

## Project Directory Standard

Every KπX LaTeX project MUST obey this directory structure:

```
<project-name>/
├── main.tex                   ← Entry point (root)
├── polytechnique.sty          ← Style / template class (or custom .sty)
├── Makefile                   ← Standard build & push interface
├── .gitignore                 ← Ignore build/* except !build/*.pdf
├── README.md                  ← Project documentation & build instructions
├── assets/                    ← Non-code visual assets & external PDFs
│   ├── tokens.tex             ← k-ui / pi-ui canonical color bridge (copy from this skill)
│   ├── figures/               ← Diagrams, PNG/JPG figures
│   └── x/                     ← Official logo PDFs (polytechnique-*.pdf)
└── build/                     ← Build outputs & LaTeX debris (tracked: build/main.pdf)
```

## k-ui Token Bridge & Cross-Domain Bridges

Copy `assets/tokens.tex` from this skill into every project's `assets/tokens.tex`,
load it after `\usepackage{xcolor}`, and select the theme explicitly:

```latex
\usepackage{xcolor}
\input{assets/tokens.tex}      % defines kuiLight* (L1 Brume) + kuiDark* (D1 Obsidienne)
\kuiTheme{light}               % default for reports; \kuiTheme{dark} for technical demos
% Active aliases: kuiBg, kuiSurface, kuiText, kuiSecondary, kuiMuted, kuiAccent, kuiPi
```

Both shipped templates (`assets/template-report/preambule.tex`,
`assets/template_revisions/main.tex`) already wire this bridge. Link and report
colours use `kuiAccent` / `kuiSecondary`; revision-sheet `mybox` uses
`kuiSurface` + `kuiAccent`. Never introduce indigo / violet / purple accents or
flat `#000000` / `#FFFFFF` grounds.

Cross-skill flow:
- **k-ui** is the single source of truth (`pi-ui/tokens/tokens.css` and
  `pi-ui/tokens/tokens.tex`), with `k-ui/SKILL.md` Law 1 (litote), Law 2
  (zero em-dash), Law 4 (no AI cliches) and Law 5 (zero cherry-picking).
- **k-presentation**: export key `amsmath` equations and TikZ diagrams as
  standalone SVG (`latexmk` + `dvisvgm`) or cropped PNG (`pdftoppm`) for direct
  inclusion in Engine A pi-ui decks or Engine B `figure:` slots. Keep projected
  slides under `k-presentation/scripts/litote.py` (6 words/line, 2 focal
  points) and move derivation detail into `## Notes` or `.k-reveal`.
- **k-pdf**: audit the compiled PDF with `k-pdf/scripts/pdf-fonts.py` and
  `pdffonts` to verify declared font families survived and no substitution
  (`Noto Sans`, `ArialMT`, `Carlito`) occurred.

---

## Canonical Report Archetypes

KπX maintains two canonical reference archetypes for LaTeX documents:

### Archetype 1: Modular Long-Form Report (`envision-copilot-rapport`)

- **Use Case**: Long R&D / PSC internship reports (30+ pages), heavy literature reviews, split chapters, full bibliography.
- **Structure**:
  - Split into sub-`.tex` files (`01_Introduction.tex`, `02_Etat_Art.tex`, `03_Architecture_Technique.tex`, `08_Bibliographie.tex`).
  - `main.tex` at root acts as orchestrator (`\input{01_Introduction.tex}`, etc.).
  - Full BibTeX bibliography at the end (`08_Bibliographie.tex`).
  - Assets organized in `assets/x/` (official logos) and `assets/figures/`.
- **Compilation**: `latexmk` multi-pass with BibTeX integration -> `build/main.pdf`.
- **Reference Locations**:
  - **Local**: `$HOME/Labs/KpihX-Labs/AI/envision/envision-copilot-rapport`
  - **GitHub**: `https://github.com/KpihX/envision-copilot-rapport` (default: `main`)
  - **GitLab**: `https://gitlab.com/kpihx-labs/ai/envision/envision-copilot-rapport` (default: `main`)

### Archetype 2: Compact Single-File Report (`culling-rapport`)

- **Use Case**: Short to medium reports (15-20 pages), single-file prose, in-page reference footers, external PDF attachment.
- **Structure**:
  - Single `main.tex` file (400+ lines, no sub-`.tex` split).
  - References placed in-page / footnotes.
  - External PDF attachment (e.g. evaluation form) merged post-compilation.
- **Compilation & PDF Merging**:
  - `latexmk` compiles `main.tex` into `build/main.pdf`.
  - `pdfunite` appends `assets/Fiche_Evaluation_*.pdf` to `build/main.pdf` without re-encoding or stripping form fields!
- **Reference Locations**:
  - **Local**: `$HOME/Labs/KpihX-Labs/Culling/culling-rapport`
  - **GitHub**: `https://github.com/KpihX/culling-rapport` (default: `main`)
  - **GitLab**: `https://gitlab.com/k-culling/culling-rapport` (default: `main`)

### Archetype 3: Modular Report Template (`assets/template-report/`)

- **Use Case**: General-purpose modular report template (10-30 pages)  -  works for any institution, project type, or language. Use as-is for generic reports.
- **Structure**:
  - `main.tex` entry point with `\include{}` for each sub-file.
  - `preambule.tex`  -  packages, geometry, graphics path (`assets/bgs/`), bibliography.
  - `titlepage.tex`  -  wallpaper background + title block.
  - `introduction.tex`, `conclusion.tex`  -  content placeholders.
  - `biblio.tex` / `biblio.bib`  -  bibliography.
  - `assets/bgs/`  -  background images (Bg.png … Bg9.webp).
- **Compilation**: `latexmk` via `make build` → `build/main.pdf`.
- **Asset**: `skills/k-tex/assets/template-report/`
- **Polytechnique X adaptation**: for École Polytechnique projects/reports, do NOT use this template directly. Instead, adapt `culling-rapport` (Archetype 2) as the starting point  -  it carries `polytechnique.sty`, the official Poly logo paths (`assets/x/`), and the X typography stack (Arial via `helvet`, specific spacing). See `culling-rapport` for the Poly-specific Preambule, geometry, and `\subtitle` pattern.

---

## Canonical Live Example: `cv` (CI/CD reference project)

Single-file CV with full CI/CD (`$HOME/Labs/cv`, GitHub/GitLab `master`):
read its `AGENTS.md` before scaffolding. GitHub Actions builds, commits the
preview and releases on a `YYYY-MM-DD` tag; GitLab CI keeps PDF + preview
artifacts for 1 year. `make check` runs the dash gate FIRST, then build and
1-page gate, and gates `make push`.

---

## Revision Sheets (`assets/template_revisions/`)

Dense fiches de révision that pack a whole course onto minimal pages: 8pt
landscape, page split in **3 columns** (`multicol`), 0.5cm margins, compact
lists, grayscale `mybox` highlights  -  every square centimeter earns its place.

- **Asset**: `assets/template_revisions/` (`main.tex`, lesson files, `Makefile`,
  `.gitignore`, `AGENTS.md`, plus `assets/tokens.tex` from this skill).
- **Full rules live in `assets/template_revisions/AGENTS.md`**: file naming
  (`1_<title>_lecon1.tex`, `pc1_<title>_pc1.tex`), mandatory uppercase
  `\section{}` markers, PC interleaving, the **900-1200 pure words** budget per
  sub-file on the rendered PDF, intuitio-formel style, and language policy.
  Revision sheets and reports are explicitly labelled litote reference exceptions.
- **Copy, never symlink** into the course `revisions/` folder: FUSE mounts reject
  symlinks and a shared template must not drift. Shipped `Makefile` and
  `scripts/check-dashes.sh` are real self-contained copies of the canonical gate.
- **Build**: `make build` runs the dash + brace gates then `latexmk` to
  `build/main.pdf`. Keep projects on disk (e.g.
  `~/Labs/KpihX-Labs/Academic/X/<Year>/<Period>/<Course>/revisions/`), never on
  FUSE mounts; copy back only notes, syllabus and final PDF.

---

## Mandatory `check-dashes` (NEVER forget)
Canonical copy now lives at `scripts/check-dashes.sh` (global, single source
of truth, sources `libs/humanize/humanize_lib.sh`). Every KπX TeX-family
project MUST wire `scripts/check-dashes.sh` as the FIRST step of `make build`
(via `check:` target, before any compilation)  -  it scans tracked
`*.tex` + `*.md` + `*.txt` + `*.rst` + `*.adoc` for 4 blocked patterns:
triple-hyphen delimiter, U+2014, spaced double-hyphen, and U+2013 (no interval
exemption; use ASCII `2024-2025`). Exemptions: TeX `%` comments and standalone
horizontal-rule / front-matter delimiter lines. The shipped `scripts/check-dashes.sh` in each template is a
**real self-contained copy of the canonical gate**; new projects copy it into their own
`scripts/` and keep it in sync with `$HOME/.agents/scripts/check-dashes.sh`. The hook
`skills/k-opencode/scripts/plugins/opencode-hooks/modules/guards/humanize.ts` (merged, currently disabled in `guards.ts`) provides the write-time gate using the same
`libs/humanize/humanize_lib.js` lib (same 4 patterns, code-extension
whitelist via `isCodeFile`).

---

## Standard Makefile & `.gitignore`

Centralized in `skills/k-tex/assets/Makefile` and `skills/k-tex/assets/.gitignore`
(copied into every new project at creation, not symlinked).
Both `template-report/` and `template_revisions/` ship **real self-contained copies** of the Makefile and gate instead of symlinks (their target mounts cannot create symlinks, see Revision Sheets above); `.gitignore` stays a copy too, and the copies are refreshed from the canonical files.
Setup rule: at project creation, copy (never symlink) `assets/.gitignore` to `.gitignore` in the new repo root. Git cannot reliably read a symlinked `.gitignore` (proven 2026-09-17: `git status` warns `unable to access ... Too many levels of symbolic links` and silently drops its rules).

**Makefile**  -  `check` gates `build` (calls copied central script FIRST, must pass before build), `push` is standalone:
```makefile
SHELL := /bin/zsh
.PHONY: check build push

check:  ## Dashes + brace-balance gates (must pass before build)
	sh scripts/check-dashes.sh
	@for f in *.tex; do \
		o=$$(sed '/^[[:space:]]*%/d' "$$f" | tr -cd '{' | wc -c); \
		c=$$(sed '/^[[:space:]]*%/d' "$$f" | tr -cd '}' | wc -c); \
		if [ "$$o" -ne "$$c" ]; then echo "BRACE MISMATCH in $$f"; exit 1; fi; \
	done

build: check  ## Build (runs dashes + brace gates first) -> build/main.pdf
	@mkdir -p build
	@latexmk -pdf -f -interaction=nonstopmode -output-directory=build main.tex; rc=$$?; \
	if grep -q '^!' build/main.log; then echo 'LaTeX ERROR in build/main.log'; exit 1; fi; \
	test -s build/main.pdf || { echo 'build/main.pdf missing or empty'; exit 1; }; \
	exit $$rc

push:  ## Push to remotes
	git push gitlab main
	git push github main
```

For projects requiring external PDF appending (e.g. `culling-rapport` style),
extend `build:` with `pdfunite` + `mv` after `latexmk`.

**`.gitignore`**  -  build debris ignored, final PDF always committed:
```gitignore
build/*
!build/*.pdf
```
🔴 **Renders rule:** `build/*` (not bare `build/`), and `!build/*.pdf` stays
so the final PDF is ALWAYS committed.

---

## Asset Path Wiring & `polytechnique.sty`

When using the official Polytechnique LaTeX style (`polytechnique.sty`), logo PDF paths MUST be updated to point to `assets/x/`:

```latex
% In polytechnique.sty:
\newcommand{\polyfiletlongrouge}{assets/x/polytechnique-filetlongrouge.pdf}
\newcommand{\polyfiletcourt}{assets/x/polytechnique-filetcourt.pdf}
\newcommand{\polylogovert}{assets/x/polytechnique-logovert.pdf}
\newcommand{\polylogohori}{assets/x/polytechnique-logohori.pdf}
\newcommand{\polyarmes}{assets/x/polytechnique-armes.pdf}
```

In `main.tex`, graphics includes MUST reference `assets/figures/`:
```latex
\includegraphics[width=0.85\textwidth]{assets/figures/my_diagram.png}
```

---

## Workflow for Markdown Integration (Pandoc)

1. Copy the appropriate archetype (`main.tex`, `polytechnique.sty`, `Makefile`, `.gitignore`) to working directory.
2. Convert Markdown content to raw LaTeX: `pandoc content.md -o body.tex`.
3. Include `body.tex` in `main.tex`: `\input{body.tex}`.
4. Compile: `make build`.


## Mandatory Final Prose Detector Pass

Only for final documents submitted or presented to others, run the
detector-assisted pass from `rules/document-humanize.md`. Internal skill,
archive and read/classify tasks are exempt; ordinary build checks still apply.

```bash
pdftotext build/main.pdf /tmp/<project>-detector.txt
uncanny scan /tmp/<project>-detector.txt --format json
lynote-ai scan /tmp/<project>-detector.txt --json
houtini-ai scan --file /tmp/<project>-detector.txt --json
```

Capture all verdicts and wall times. Revise only genuine prose where signals
expose generic agent-like formulation: add concrete evidence, decisions,
limitations, and the operator's actual rhythm and vocabulary. Rebuild then
rerun after substantive changes. Never infer authorship from a score or add
obfuscation to defeat a detector. Prefer the prose-only `.tex` source when raw
PDF extraction would include equations, TOC, captions, bibliography, forms or
page debris.


## Insights & Lessons Learned

- **`pdfunite` over `\includepdf` for form PDFs**: `\includepdf` in pdflatex strips interactive PDF form fields (AcroForm data filled by tutors). `pdfunite` concatenates PDF streams at byte level, preserving form fields, signatures, and stamps.
- **`-output-directory=build` with `latexmk`**: Keeps repository root clean. Ensure `.gitignore` carries `build/*` + `!build/*.pdf`.
- 🔴 **Never add `|| true` to `make build`**: `nonstopmode` plus `|| true` hides truncation. A sub-file with an unclosed `{` makes LaTeX abort mid-file, so its environment is never closed and **everything after it is dropped**, while `make build` still returns 0 and the PDF looks normal. Proven 2026-09-17: a revision sheet lost 4 whole sections (516 words printed instead of 723) because of one missing brace in a `\textbf{`. The canonical Makefile now enforces a brace-balance gate in `make check` and `grep -q '^!' build/main.log` plus `test -s build/main.pdf` after `latexmk`.
- **`multicols*` and unbreakable `tcolorbox` are NOT the causes of a truncated sheet**: both were suspected and **cleared by test** on 2026-09-17 (three layout variants, the original starred layout, a `breakable` variant and an `mdframed` variant, all produced the identical truncated result, which pointed at the content instead of the layout). The original starred one-page layout with non-breakable boxes is correct for a dense sheet; do not "fix" the template for a symptom caused by malformed content.
- Full operational memory (recurring mistakes, validated fixes) → `references/insights.md`.


