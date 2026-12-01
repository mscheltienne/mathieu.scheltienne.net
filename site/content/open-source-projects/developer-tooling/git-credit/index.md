+++
title = "git-credit"
description = "Precise per-author contribution statistics that see through squash merges."
date = "2026-04-01"
role = "Lead developer"
github = "https://github.com/mscheltienne/git-credit"
crates = "https://crates.io/crates/git-credit"
series = ["Developer tooling"]
+++

When a pull request is squash-merged, its commits collapse into one, and every line is credited to a single author, whoever else contributed to it. `git-credit` walks the history of a repository, detects squash merges, and splits each one among the authors of the pull request's commits, in proportion to the lines each of them changed. Generated or vendored files can be excluded from the count.

Written in Rust, it is distributed through [crates.io](https://crates.io/crates/git-credit), a [Homebrew tap](https://github.com/mscheltienne/homebrew-tap) and pre-built binaries for Linux, macOS and Windows.
