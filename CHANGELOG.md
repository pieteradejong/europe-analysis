# Changelog

All notable changes to this project are documented here, in
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) shape.

## [Unreleased]

### Fixed

- CI is green again (red since 2026-10-22): CI's ruff (0.2.2) now matches pre-commit's
  (0.11.12), so they no longer disagree on a `noqa`; the backend requirements pinned exactly (`sqlalchemy>=2.0.0` pulled 2.1, which broke `mypy --strict`),
  five test call sites typed, and the Codecov upload no longer fails the build without a token.
