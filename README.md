> *2026-11-29:* The one skill here, `skills/go-module-bump/`, and its
> freshness check were written for milestone M4's agent work. M4 was dropped
> before its first agent pull request on `svc-hello`. The skill was last verified against
> `svc-hello`'s `.github/workflows/validate.yml` at commit `cb6e4af` (tag
> `go-module-bump/v1.0.0`, its release 1; the earlier verification, in tag
> `go-module-bump/v0.1.0-rc.1`, was at `312b18d`). The skill will not be
> updated when that workflow changes, so it is left to go out of date, and
> the scheduled freshness check is turned off. The repository is kept as a
> record of the dropped agent work and is no longer developed. M4's closing
> entry is
> [m4-factory-slice.md](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/build-log/m4-factory-slice.md),
> and the decision is
> [ADR-0025](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/adr/0025-the-agent-layer-is-not-pursued.md).

# platform-knowledge

Knowledge gets the same lifecycle as code: born via pull request, owned via CODEOWNERS, and living in the repo whose approval boundary covers what it describes. This repo was designed to be the central part of that layer for the Platform Factory — `skills/`, `adr/` (architecture decision records), `standards/` and `questions/`. Of those folders, `skills/` holds the one skill written for the dropped agent work, and `adr/`, `standards/` and `questions/` were never created. The pattern's own decision records are the working example, in the design seed's [`docs/adr/`](https://github.com/platform-factory/platform-factory-concept/tree/main/docs/adr).

## Part of the Platform Factory

This repo belongs to the reference implementation of the
**Platform Factory** pattern. The design seed — pattern docs, ADRs, and the
build plan — lives at [https://github.com/platform-factory/platform-factory-concept](https://github.com/platform-factory/platform-factory-concept).

Platform Factory was designed and written by **Ronak Patel**
([thecloudgeek LLC](https://github.com/thecloudgeek)). Licensed Apache-2.0 —
the attribution to keep is in [NOTICE](NOTICE), and
[CITATION.cff](CITATION.cff) says how to cite it.

Its one skill was written in **M4**, which was dropped.

## Status

**Status, 2026-11-29:** a record of the dropped agent work, no longer developed (see the note at the top).
