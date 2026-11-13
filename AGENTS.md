# AGENTS.md — assessment

Type: reference.

This independent repository owns the public TypeScript assessment and scoring
helpers. Global and workspace instructions apply. The safety owner for instrument
licensing is [Safety](../../safety/AGENTS.md).

## Ownership and layout

- `packages/assessment/` owns `@givecare/assessment`, instrument definitions,
  scoring and `InstrumentExport`.
- Root `src/` is `@givecare/tools`, the compatibility package. Its export surface
  remains compatible with 4.0.0 until a major release.
- `scripts/project-instruments.ts` is the only writer of
  `data/instruments-export.json`; consumers verify the exact owner commit.

## Proof

```bash
npm run check
npm run typecheck:tsc
npm run build
npm run project:instruments
```

TypeScript `7.1.0-beta` and `tsrs` are pinned. A missing checker is an error;
never silently switch tools. Project the export from the TypeScript owner,
inspect the diff and commit source and projection together. Consumers (`care-evals`
and Mira) bind the verified artifact.

## Safety and API boundary

Keep the package deterministic, dependency-free, I/O-free and framework-free.
This repository does not own benefits, eligibility, services, Mira runtime,
memory, identity, prompts, turn planning, crisis classification or clinical
decision support. Benefits owns BenefitEvidence and its admission process; add
packages only for demonstrated reuse.

Only GiveCare-owned GC-SDOH-6, GC-SDOH-30, EMA-3 and GiveCare Score definitions
ship under the public MIT license. Third-party instruments remain behind their
license walls; BSFC-s is free-assessment-only, CWBS is not current product
behavior, and negotiated instruments stay unavailable. Changes affecting
validity, scoring, comparability or permitted use require owner review. See the
[measurement principles](README.md#measurement-principles) for version binding,
privacy review and the unratified generic-schema proposal.
