# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository state

This repository (`nrees77/test`) currently contains no application code, build tooling, package manifest, or test suite — only a single placeholder file (`test_file`) and git history. There is no README, no `.cursorrules`/`.cursor/rules/`, and no `.github/copilot-instructions.md` to source conventions from.

Because there is no established architecture, language, or toolchain yet, this file intentionally does not prescribe build/lint/test commands or a code structure — none exist to describe, and inventing them would misdirect future work.

## Working in this repo

- Before assuming any framework, build system, or test runner, check the current file tree — do not assume conventions from a previous session.
- Once real code is added (a package manifest, source tree, etc.), update this file with the actual commands (build/lint/test/run) and the resulting architecture so future sessions don't need to rediscover them.
