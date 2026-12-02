---
name: k-tex
description: >
  KπX LaTeX architecture & compilation workflows — latexmk multi-pass, pdfunite merging,
  two canonical report archetypes (envision-copilot-rapport & culling-rapport),
  and a dense revision-sheet template (template_revisions/).
  Load when creating, editing, structuring, or building any LaTeX project or report —
  and ALWAYS when the task is making revision sheets (fiches de révision).
metadata:
  author: KpihX
  scope: templates-workflow
  target-agent: all
allowed-tools: Bash, Read, Write, Edit
---

# KπX — LaTeX Architecture & Workflows

> **Mandatory Agent Reflex:** Before creating, editing, or configuring ANY LaTeX project, agents MUST inspect the reference structures of KπX's canonical LaTeX repos (`Makefile`, `main.tex`, `assets/`, `polytechnique.sty`, `build/`). If absent on disk, clone temporarily to `/tmp/` to inspect structure and build patterns.

---

## Tooling & Core Commands

| Tool | Role | Command / Usage |
|------|------|-----------------|
| **`latexmk`** | Automated multi-pass build (handles `pdflatex`, `bibtex`, cross-refs, and ToC until convergence) | `latexmk -pdf -f -interaction=nonstopmode -output-directory=build main.tex \|\| true` |
| **`pdflatex`** | Underlying TeX compiler (called by `latexmk`) | Driven via `latexmk`; standalone only for single-pass dry runs |
| **`pdfunite`** | Lossless PDF concatenation (`poppler-utils`) — appends external PDFs (form fields, signatures) without re-encoding | `pdfunite build/main.pdf assets/Fiche_Evaluation.pdf build/main_final.pdf && mv build/main_final.pdf build/main.pdf` |
| **`pdfminer.six`** | Font audit (family, size, occurrences) via `k-pdf` | `uv run --with pdfminer.six python $HOME/.agents/skills/k-pdf/scripts/pdf-fonts.py build/main.pdf output.txt` |
| **`libs/humanize`** | Centralized PROSE dash gate (single source of truth) — `libs/humanize/humanize_lib.sh` / `.js` / `.py` twins + `scripts/check-dashes.sh` + `skills/k-opencode/scripts/plugins/opencode-hooks/modules/guards/humanize.ts` (currently disabled in `guards.ts`) | Sourced by `scripts/check-dashes.sh`; JS twin used by `humanize.ts` |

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
│   ├── figures/               ← Diagrams, PNG/JPG figures
│   └── x/                     ← Official logo PDFs (polytechnique-*.pdf)
└── build/                     ← Build outputs & LaTeX debris (tracked: build/main.pdf)
```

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

- **Use Case**: Short to medium reports (15–20 pages), single-file prose, in-page reference footers, external PDF attachment.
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

- **Use Case**: General-purpose modular report template (10–30 pages) — works for any institution, project type, or language. Use as-is for generic reports.
- **Structure**:
  - `main.tex` entry point with `\include{}` for each sub-file.
  - `preambule.tex` — packages, geometry, graphics path (`assets/bgs/`), bibliography.
  - `titlepage.tex` — wallpaper background + title block.
  - `introduction.tex`, `conclusion.tex` — content placeholders.
  - `biblio.tex` / `biblio.bib` — bibliography.
  - `assets/bgs/` — background images (Bg.png … Bg9.webp + Enspy.png).
- **Compilation**: `latexmk` via `make build` → `build/main.pdf`.
- **Asset**: `skills/k-tex/assets/template-report/`
- **Polytechnique X adaptation**: for École Polytechnique projects/reports, do NOT use this template directly. Instead, adapt `culling-rapport` (Archetype 2) as the starting point — it carries `polytechnique.sty`, the official Poly logo paths (`assets/x/`), and the X typography stack (Arial via `helvet`, specific spacing). See `culling-rapport` for the Poly-specific Preambule, geometry, and `\subtitle` pattern.

---

## Canonical Live Example: `cv` (CI/CD reference project)

The single-file CV is the live reference for a LaTeX project with full CI/CD —
read its `AGENTS.md` (style guide + tag/release lessons) before scaffolding:

- **Local**: `$HOME/Labs/KpihX-Labs/cv`
- **GitHub**: `https://github.com/KpihX/cv` (default: `master`)
- **GitLab**: `https://gitlab.com/kpihx/cv` (default: `master`)
- **CI/CD**: GitHub Actions (build + preview commit + Release on date tag
  `YYYY-MM-DD`) + GitLab CI (PDF + preview artifacts, 1 year).
- **Checks**: `make check` = `check-dashes` (em-dash gate, FIRST — never build
  on failure) → build → 1-page gate; `check` gates `make push`.

---

## Revision Sheets (`assets/template_revisions/`)

Dense fiches de révision that pack a whole course onto minimal pages: 8pt
landscape, page split in **3 columns** (`multicol`), 0.5cm margins, compact
lists, grayscale `mybox` highlights — every square centimeter earns its place.

- **Asset**: `skills/k-tex/assets/template_revisions/`
  (`main.tex` + lesson files + `Makefile` + `.gitignore` + `AGENTS.md`).
- **Full rules live in the asset**: `assets/template_revisions/AGENTS.md` is the source of
  truth for file naming (`1_<title>_lecon1.tex`, `pc1_<title>_pc1.tex`), the mandatory
  `\section{LECON 1 : TITRE EN MAJUSCULES}` markers, the PC interleaving in `main.tex`,
  the **900 to 1200 pure words** budget per sub-file, measured on the rendered PDF, the
  intuitio-formel style, and the
  language policy. Read it before writing a sheet.
- **Copy, never symlink**: at course setup, **copy** the whole folder into the course
  directory (for example `revisions/`). Google Drive FUSE mounts cannot create symlinks at
  all (`ln -s` and `cp -a` of a link fail with `Input/output error`), and a template edited
  in one place must not change in twenty others. The shipped `Makefile` and
  `scripts/check-dashes.sh` are **real self-contained copies of the canonical gate**, kept in sync with `$HOME/.agents/scripts/check-dashes.sh`.
- **Build**: `make build` runs the dash gate then `latexmk`. The artifact is
  **`build/main.pdf`**: there is no copy to the folder root.
- **Where the sheets live**: in
  `~/Labs/KpihX-Labs/Academic/X/<Year>/<Period>/<Course_Folder>/revisions/`, alongside a course
  folder of the same name, and **never on the Google Drive**. An rclone/FUSE mount cannot
  create symlinks (`Input/output error`) and loses writes in silence, so **no project**
  (LaTeX, git, code, `build/`) belongs there. Only the produced documents may be copied
  back to the Drive: the course notes `.md`, the syllabus `.md`, the final `.pdf`.

---

## Mandatory `check-dashes` (NEVER forget)
Canonical copy now lives at `scripts/check-dashes.sh` (global, single source
of truth, sources `libs/humanize/humanize_lib.sh`). Every KπX TeX-family
project MUST wire `scripts/check-dashes.sh` as the FIRST step of `make build`
(via `check:` target, before any compilation) — it scans tracked
`*.tex` + `*.md` + `*.txt` + `*.rst` + `*.adoc` for 4 blocked patterns:
`---`, `—` (U+2014), ` -- `, and any `–` (U+2013 — no interval exemption; use ASCII `2024-2025`). Exemptions: TeX
`%` comments (full-line `^[[:space:]]*%` in `.tex`) and `^---$` HR/frontmatter
(standalone `---` line). The shipped `scripts/check-dashes.sh` in each template is a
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

**Makefile** — `check` gates `build` (calls copied central script FIRST, must pass before build), `push` is standalone:
```makefile
SHELL := /bin/zsh
.PHONY: check build push

check:  ## Dashes gate — real self-contained copy of the canonical gate scripts/check-dashes.sh (must pass before build)
	sh scripts/check-dashes.sh

build: check  ## Build (runs dashes check first) → build/main.pdf
	latexmk -pdf -f -interaction=nonstopmode -output-directory=build main.tex || true

push:  ## Push to remotes
	git push github main
	git push gitlab main
```

For projects requiring external PDF appending (e.g. `culling-rapport` style),
extend `build:` with `pdfunite` + `mv` after `latexmk`.

**`.gitignore`** — build debris ignored, final PDF always committed:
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

---

## Mandatory Final Prose Detector Pass

Only when the final document is to be submitted, handed in or presented to
others in an academic/professional setting, perform the detector-assisted pass
from `rules/document-humanize.md` before shipping. Internal skill/Drive/repository
documents, private revision notes and read/classify tasks are exempt unless
explicitly requested; ordinary build/accuracy checks still apply.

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

---

## Insights & Lessons Learned

- **`pdfunite` over `\includepdf` for form PDFs**: `\includepdf` in pdflatex strips interactive PDF form fields (AcroForm data filled by tutors). `pdfunite` concatenates PDF streams at byte level, preserving form fields, signatures, and stamps.
- **`-output-directory=build` with `latexmk`**: Keeps repository root clean. Ensure `.gitignore` carries `build/*` + `!build/*.pdf`.
- **`latexmk` error handling**: Add `|| true` to `make build` if minor warnings occur, ensuring `build/main.pdf` is output cleanly.
- 🔴 **`|| true` plus `nonstopmode` hides truncation**: a sub-file with an unclosed `{` makes LaTeX abort mid-file, so its environment is never closed and **everything after it is dropped**, while `make build` still returns **0** and the PDF looks normal. Proven 2026-09-17: a revision sheet lost 4 whole sections (516 words printed instead of 723) because of one missing brace in a `\textbf{`. Reflex before declaring a sheet good: count braces per sub-file (`tr -cd '{' < f | wc -c` against `tr -cd '}' < f | wc -c`) and grep the build log for `^!`.
- **`multicols*` and unbreakable `tcolorbox` are NOT the causes of a truncated sheet**: both were suspected and **cleared by test** on 2026-09-17 (three layout variants, the original starred layout, a `breakable` variant and an `mdframed` variant, all produced the identical truncated result, which pointed at the content instead of the layout). The original starred one-page layout with non-breakable boxes is correct for a dense sheet; do not "fix" the template for a symptom caused by malformed content.
- Full operational memory (recurring mistakes, validated fixes) → `references/insights.md`.

---


