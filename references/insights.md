# k-tex  -  insights

- 2026-09-05: skill renamed `k-latex` → `k-tex` (all refs updated, frozen
  k-context history untouched); canonical live example `cv` registered
  (local + github + gitlab); `scripts/check-dashes.sh` created as the single
  canonical em-dash gate (symlinked into k-presentation, FIRST in every
  `make check`); renders rule fixed (`build/*` + `!build/*.pdf`  -  bare
  `build/` cannot be re-included by `!` negations, renders always committed).
- 2026-12-31: wired the k-ui / pi-ui canonical LaTeX color bridge into both
  shipped templates with `\kuiTheme{light|dark}` and active `kui*` aliases.
  Avoid `@` in macro names defined in the preamble (needs `\makeatletter`),
  otherwise `Command \@ already defined` aborts.
- 2026-12-31: removed fatal `|| true` from all Makefile copies. The check
  target now verifies brace balance per `.tex` file (stripping `%` comments)
  and the build target fails on `^!` in `build/main.log` or an empty PDF.
  Tested against an intentional unclosed `\textbf{`: fails loudly.
