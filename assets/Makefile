SHELL := /bin/zsh

.PHONY: help check build push

help:  ## Show this help
	@grep -E '^[a-z-]+:.*?## ' $(MAKEFILE_LIST) | awk 'BEGIN {FS = ":.*?## "}; {printf "  %-10s %s\n", $$1, $$2}'

check:  ## Dashes + brace-balance gates (must pass before build)
	sh scripts/check-dashes.sh
	@for f in *.tex; do \
		o=$$(sed '/^[[:space:]]*%/d' "$$f" | tr -cd '{' | wc -c); \
		c=$$(sed '/^[[:space:]]*%/d' "$$f" | tr -cd '}' | wc -c); \
		if [ "$$o" -ne "$$c" ]; then echo "BRACE MISMATCH in $$f: { $$o vs } $$c"; exit 1; fi; \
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
