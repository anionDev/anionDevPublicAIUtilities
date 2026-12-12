---
name: fix-typos
description: Fix typos.
metadata:
  purpose: "Maintenance for repositories."
  tags: maintenance
  version: 1.1.0
---

# Fix typos

## General

Find typos in the given files.
If no file is given: The entire repository is considered.
If no repository is given: Ask the user which files should be considered.
Wrong case sensitivity and wrong punctuation is a typo as well.
List-entries must have a dot in the end only if they are complete sentences.
Consider only files which are not git-ignored and do not have binary content.

## Documents

Fix all typos you find.

## Sourcecode

For typos which can be fixed without breaking anything (for example in documentation, doc-comments, strings, private functions, private class variables, local variables): Fix them.
For typos which cannot be fixed safely (for example in public APIs, names of public classes or functions): Report them for manual review.
Consider case-sensitivity.
For all English words, use American English.
Follow the "Chicago Manual of Style" to use the preferred standard form when multiple spellings are valid.
