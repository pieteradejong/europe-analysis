# Changelog

All notable changes to this project are documented here, in
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) shape.

## [Unreleased]

### Fixed

- CI is green again (red since 2026-10-22): CI's ruff (0.2.2) now matches pre-commit's
  (0.11.12), so they no longer disagree on a `noqa`; the backend requirements pinned exactly (`sqlalchemy>=2.0.0` pulled 2.1, which broke `mypy --strict`),
  five test call sites typed, the Codecov upload no longer fails the build without a token,
  a new `test-sh` job runs `./init.sh` and `./test.sh` on every push (D108), and every job
  pins `ubuntu-24.04` and Python 3.12 (`ubuntu-latest` is 26.04, with no 3.12.2 build).
