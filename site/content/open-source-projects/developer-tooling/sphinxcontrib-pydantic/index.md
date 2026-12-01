+++
title = "sphinxcontrib-pydantic"
description = "Document Pydantic models and settings in your Sphinx documentation."
date = "2026-01-01"
role = "Lead developer"
github = "https://github.com/mscheltienne/sphinxcontrib-pydantic"
pypi = "https://pypi.org/project/sphinxcontrib-pydantic/"
series = ["Developer tooling"]
+++

[autodoc_pydantic](https://github.com/mansenfranzen/autodoc_pydantic) is widely used to document [Pydantic](https://docs.pydantic.dev/) models in [Sphinx](https://www.sphinx-doc.org/), but it is now unmaintained and incompatible with Sphinx 9.0.

`sphinxcontrib-pydantic` is its replacement, in the `sphinxcontrib` namespace. It is not a 1:1 match, but it documents Pydantic models and settings in a similar fashion, through `sphinx.ext.autodoc` or its own `pydantic-model` and `pydantic-settings` directives, and targets the modern stack only: Sphinx 9.0+ and Pydantic v2+.
