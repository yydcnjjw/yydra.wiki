<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->
# Yydra research and validation

This Wiki holds Yydra's research notes and dated implementation-validation
records. New research and standalone validation records belong here. The code
repository retains current ADRs, domain definitions, agent workflows, and the
links needed to use them. Do not maintain a second copy or an automatic sync.

Research provides decision inputs; a recommendation is not an accepted rule.
Validation records describe the candidate, checks, outcomes, and limitations
actually observed. Neither kind of page establishes current conformance merely
by being present in this Wiki.

## Research

- [Historical research](https://github.com/yydcnjjw/yydra/wiki/Research-Index)
- [Pull request description conventions](https://github.com/yydcnjjw/yydra/wiki/Research-2026-09-09-PR-Description-Conventions)
- [Yydra Agent Skills and Eval contract research](https://github.com/yydcnjjw/yydra/wiki/Research-2026-09-01-Agent-Skills-and-Eval)
- [Yydra CLI and template-generation contract research](https://github.com/yydcnjjw/yydra/wiki/Research-2026-08-31-CLI-and-Template-Generation)
- [Distribution ownership patterns: Dioxus, Tauri, and close analogues](https://github.com/yydcnjjw/yydra/wiki/Research-2026-08-26-Distribution-Ownership)
- [Yydra V0 public API and client contract](https://github.com/yydcnjjw/yydra/wiki/Research-2026-08-27-Public-API-and-Client)
- [Yydra V0 mechanical quality tooling baseline](https://github.com/yydcnjjw/yydra/wiki/Research-2026-08-31-Mechanical-Quality-Tooling)

## Validation

- [API generation simplification validation](https://github.com/yydcnjjw/yydra/wiki/Validation-2026-09-08-API-Generation)
- [Supply-chain removal validation](https://github.com/yydcnjjw/yydra/wiki/Validation-2026-09-08-Supply-Chain-Removal)
- [Rolling Rust nightly acceptance](https://github.com/yydcnjjw/yydra/wiki/Validation-2026-09-09-Rust-Nightly)
- [yydra-build and application build acceptance](https://github.com/yydcnjjw/yydra/wiki/Validation-2026-09-09-Yydra-Build)

## Current rules

These links follow the code repository's default branch:

- [Context map](https://github.com/yydcnjjw/yydra/blob/main/CONTEXT-MAP.md)
- [Yydra Framework definitions](https://github.com/yydcnjjw/yydra/blob/main/CONTEXT.md)
- [Domain documentation workflow](https://github.com/yydcnjjw/yydra/blob/main/docs/agents/domain.md)
- [Local validation workflow](https://github.com/yydcnjjw/yydra/blob/main/docs/agents/development-workflow.md)
- [GitHub contribution workflow](https://github.com/yydcnjjw/yydra/blob/main/docs/agents/github-workflow.md)

## Maintaining records

Use dated research pages and date/version-specific validation pages. Each
validation record identifies its exact candidate and executor, checks actually
run, outcomes, evidence locations, and coverage limits. A routine task/PR report
can summarize its validation without creating a separate Wiki page for every
check; standalone detailed records live here.

Keep historical outcomes intact. Mark later corrections separately with a date
and reason; do not silently replace a past result. ADR evidence citations link
to the specific Wiki revision they relied on. A current-page link is suitable
for navigation, not a substitute for that fixed evidence citation.

Edit the Wiki through its own Git or web workflow. A Wiki edit is separate from
a code-repository PR and does not change the code repository's validation or
merge requirements. Prepare and review content locally before publication;
publication follows the task's authorization.

## Migration and source

The initial collection consists of the eleven files formerly under
`docs/research/` and `docs/validation/`, copied from repository commit
`05a66d0b463844a0082653fa9e7497320368df57`. Each migrated page identifies its original source.
The migration date/commit does not replace the dates and identities in a record.
Local evidence paths remain descriptions of locations on the original machine,
not publicly downloadable artifacts.

The material retains its SPDX notices and is available under
[MIT](https://github.com/yydcnjjw/yydra/blob/05a66d0b463844a0082653fa9e7497320368df57/LICENSE-MIT) or
[Apache-2.0](https://github.com/yydcnjjw/yydra/blob/05a66d0b463844a0082653fa9e7497320368df57/LICENSE-APACHE).
