+++
title = "antio"
description = "Read EEG recordings in the CNT format from ANT Neuro in Python."
date = "2024-08-01"
role = "Lead developer"
github = "https://github.com/mscheltienne/antio"
pypi = "https://pypi.org/project/antio/"
series = ["Neuroscience"]
+++

ANT Neuro amplifiers record EEG in the CNT format, read by the open-source LIBEEP C library provided by [ANT Neuro](https://www.ant-neuro.com/). `antio` packages LIBEEP and its Python bindings into an installable Python package, with pre-built wheels for Linux, macOS and Windows and a [conda-forge](https://anaconda.org/conda-forge/antio) recipe, so no compiler is needed to install it.

Since version 1.9, [MNE-Python](https://mne.tools) reads CNT files with `mne.io.read_raw_ant`, built on top of `antio`.
