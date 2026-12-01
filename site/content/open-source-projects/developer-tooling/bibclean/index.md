+++
title = "bibclean"
description = "A linter and formatter for BibTeX files, as a command-line tool and pre-commit hooks."
date = "2022-10-01"
role = "Lead developer"
github = "https://github.com/mscheltienne/bibclean"
documentation = "https://mscheltienne.github.io/bibclean/"
pypi = "https://pypi.org/project/bibclean/"
series = ["Developer tooling"]
+++

`bibclean` rewrites a `.bib` file into a canonical style and reports what it cannot rewrite, so that a bibliography stays readable in review and builds without surprises with [pybtex](https://pybtex.org/) and [sphinxcontrib-bibtex](https://github.com/mcmtroffaes/sphinxcontrib-bibtex). Comments, `@string` macros, `@preamble` blocks and unknown entry types are preserved, and a file with a block that cannot be parsed is reported and never rewritten.

It started as a small cleaner for the bibliographies fed to Sphinx documentation builds, and reached version 1.0 in October 2026.
