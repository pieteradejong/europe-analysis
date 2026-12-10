# Changelog

All notable changes to this project are documented here, in
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) shape.

## [Unreleased]

### Changed

- `API_HOST` defaults to `127.0.0.1` instead of `0.0.0.0` (Bandit B104); set it in `.env` to
  listen on other interfaces.
- Dependencies bumped past `safety` advisories: pydantic 2.14.4, pytest 9.2.0, python-dotenv 1.2.4,
  black 26.12.0, and to stay compatible FastAPI 0.166.0, httpx 0.28.1 and the pytest plugins.

### Fixed

- The CI security job: Bandit and safety pinned, every action pinned by SHA.
- pre-commit: black alone formats (the `ruff-format` hook fought black 26 over the same lines).

- CI is green again (red since 2026-10-22): CI's ruff (0.2.2) now matches pre-commit's
  (0.11.12), so they no longer disagree on a `noqa`; the backend requirements pinned exactly (`sqlalchemy>=2.0.0` pulled 2.1, which broke `mypy --strict`),
  five test call sites typed, the Codecov upload no longer fails the build without a token,
  a new `test-sh` job runs `./init.sh` and `./test.sh` on every push (D108), and every job
  pins `ubuntu-24.04` and Python 3.12 (`ubuntu-latest` is 26.04, with no 3.12.2 build).
