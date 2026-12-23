# GiveCare Tools

Type: reference.

> Open-source TypeScript packages for caregiver support: the GC-SDOH
> assessment standard.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

| Package | Standard | What it lets you do |
|---|---|---|
| [`@givecare/assessment`](./packages/assessment/) | **GC-SDOH** | Score a caregiver's six social-determinant domains with GC-SDOH-6, EMA-3 and the GC-SDOH-30 bank, compute the GiveCare Score, and route to the domain that needs attention. [Specification](./packages/assessment/GC-SDOH.md). |

It is small, deterministic, dependency-free, I/O-free, and MIT licensed.
What is deliberately **not** here: a benefits catalog or the BenefitEvidence
profile (both live in GiveCare's benefits repository), a rule language (see
[RuleSpec](https://github.com/TheAxiomFoundation/axiom-rules-engine)), or a
services standard.

## 30-second example

```typescript
import { scoreInstrument, computeGiveCareScoreFromInstruments, flaggedDomains } from '@givecare/assessment'

const sdoh6 = scoreInstrument('gc_sdoh6', 'v2', { financial: 3, social: 2, health: 1, housing: 0, navigation: 2, burnout: 3 })
const score = computeGiveCareScoreFromInstruments([{ instrument: 'gc_sdoh6', subscores: sdoh6.subscores }])
if (score.status === 'measured') console.log(score.score, flaggedDomains(score.domains)) // 0-100 (higher = more capacity), e.g. ['GC4', 'GC6']
```

Each package README has the full API.

## `@givecare/tools`: the compatibility package

This root package is `@givecare/tools`. It re-exports `@givecare/assessment` on
the same entry points it always had — `@givecare/tools`,
`@givecare/tools/assessments`, `@givecare/tools/scoring` — and is built
self-contained, so a Git or npm install of it needs nothing else. A test pins
its export surface to what 4.0.0 shipped. New code should import
`@givecare/assessment` directly.

## Working on the collection

```bash
npm ci                   # installs and links every workspace package
npm run check            # the one gate: type check every package, then every test
npm run typecheck:tsc    # the same type check with tsc instead of tsrs
npm run build            # builds the compatibility package and every workspace package
```

Instrument definitions are owned by `packages/assessment/src/assessments/instruments.ts`.
The committed projection `data/instruments-export.json` is written only by
`scripts/project-instruments.ts` (`npm run project:instruments`); downstream
copies sync the exact committed bytes.

## Measurement principles

One verified `InstrumentExport` definition serves SMS, Bench and web assessment;
historical measurements remain bound to the exact instrument version and scoring
that produced them. GiveCare-owned instruments are open for the field to adopt;
third-party instruments remain inside their licenses, are never presented as
GiveCare-owned, and stay unavailable here until redistribution is separately
approved. BSFC-s is free-assessment-only and CWBS is not current product
behavior. A verified privacy or validity failure goes to human review, never
straight to public data. An organization-agnostic schema for arbitrary caregiver
assessments remains a proposal, not a supported export contract.

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) and
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Citation

Originally created by Ali Madad (@amadad).

```bibtex
@misc{madad_givecare_tools_2026,
  author       = {Ali Madad},
  title        = {{GiveCare Tools}: Open-source frameworks for caregiving support and social determinants of health assessment},
  howpublished = {\url{https://github.com/givecareapp/assessment}},
  year         = {2026}
}
```

## License

MIT. Attribution is requested, not required: credit "GiveCare Tools" and link
to this repository when practical.
