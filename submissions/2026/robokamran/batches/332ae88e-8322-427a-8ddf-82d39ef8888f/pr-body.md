## Experiment objective

Compare token consumption on the same frozen features across the selected architectures.

- **T001 v0.3.0** Percentage-based expense splits. Prompt SHA-256 `faee2a798575f03382023a4872de980ac0091189abb592b98225f15cd6543f6d`. Baseline `57a6e000cbddd3575aac4b6ae3d1fc529c038907`. Scope is the target backend TypeScript. Shared input SHA-256 `11e2188c78bf3fdc6fdac229fd32ffa3b54f7297885015fa47e8fb0d242ec813`.
- **T007 v0.3.0** Expense editing and reversal. Prompt SHA-256 `cc70a3d4fa0a081816058f8cc1fc91ecc3c910f92e23edeb78d740282f2935bc`. Baseline `57a6e000cbddd3575aac4b6ae3d1fc529c038907`. Scope is the target backend TypeScript.
- **T015 v0.3.0** Duplicate expense prevention. Prompt SHA-256 `ecbc3d03c2e76f9e32f9590db6f55a81189fb3351302c688df5cb2fe2e3dc222`. Baseline `57a6e000cbddd3575aac4b6ae3d1fc529c038907`. Scope is the target backend TypeScript.

## Run configuration

Contributor robokamran. Started 2026-12-30T17:32:59.951Z. Repetitions 3. Seed `robokamran-20261231`.
Agent claude-code. Requested model `claude-haiku-5-5`. Isolation local-workspace.
TypeScript on Node.js. Shared prompt and acceptance suite. Documentation condition `none`.
- Runner `0.8.0`, agent `2.1.358`, evaluator `3153d5b2d650dfee639d5be754ed3a8dbda387f6`, platform `linux x64 6.6.87.2-microsoft-standard-WSL2 v22.23.5`, settings `2f12af5299079734cc3be77e973823f39309ae3422c49b47375bc56b4a95c987`.

## Attempts

| Run ID | Task | Architecture | Agent/version | Observed model | Repeat | Input | Output | Cache read | Cache write | Implementation tokens | Test tokens | Combined tokens | Wall ms | Cost USD | Outcome | Acceptance / baseline | Human interventions | Artifacts |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | ---: | --- |
| 047fa028-2d47-46ab-9ce7-f16dc8473631 | T001 | simple-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 14 | 10952 | 98162 | 19777 | 128905 | 0 | 128905 | 44589 | 0.01041442 | passed | passed / passed | 0 | [Summary](../../047fa028-2d47-46ab-9ce7-f16dc8473631/summary.md) · [Patch](../../047fa028-2d47-46ab-9ce7-f16dc8473631/changes.patch) |
| 75a4b164-3590-4894-bec1-0202520ae378 | T007 | simple-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 10 | 19360 | 62561 | 24332 | 106263 | 0 | 106263 | 75901 | 0.015173009999999999 | passed | passed / passed | 0 | [Summary](../../75a4b164-3590-4894-bec1-0202520ae378/summary.md) · [Patch](../../75a4b164-3590-4894-bec1-0202520ae378/changes.patch) |
| 8e146558-cc6a-4841-b1f0-93dfa0adbf44 | T015 | modular-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 14 | 4755 | 76881 | 11663 | 93313 | 0 | 93313 | 22680 | 0.005480309999999999 | passed | passed / passed | 0 | [Summary](../../8e146558-cc6a-4841-b1f0-93dfa0adbf44/summary.md) · [Patch](../../8e146558-cc6a-4841-b1f0-93dfa0adbf44/changes.patch) |
| 89897c4f-e7a6-4b06-b25f-dd6c9e5671ac | T007 | hexagonal | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 18 | 20023 | 163451 | 25154 | 208646 | 0 | 208646 | 81056 | 0.01667861 | passed | passed / passed | 0 | [Summary](../../89897c4f-e7a6-4b06-b25f-dd6c9e5671ac/summary.md) · [Patch](../../89897c4f-e7a6-4b06-b25f-dd6c9e5671ac/changes.patch) |
| c073165a-dcbf-4e6d-8457-48120ba2663f | T001 | hexagonal | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 18 | 10424 | 138750 | 18879 | 168071 | 0 | 168071 | 44968 | 0.010377100000000002 | passed | passed / passed | 0 | [Summary](../../c073165a-dcbf-4e6d-8457-48120ba2663f/summary.md) · [Patch](../../c073165a-dcbf-4e6d-8457-48120ba2663f/changes.patch) |
| 01e699dc-6492-439b-bf83-89766ae00b17 | T007 | layered | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 14 | 16223 | 111171 | 20633 | 148041 | 0 | 148041 | 64166 | 0.013351209999999999 | passed | passed / passed | 0 | [Summary](../../01e699dc-6492-439b-bf83-89766ae00b17/summary.md) · [Patch](../../01e699dc-6492-439b-bf83-89766ae00b17/changes.patch) |
| 7d5538c9-17e1-4de8-9f74-dd26a8a85918 | T007 | hexagonal | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 16 | 20634 | 152343 | 25675 | 198668 | 0 | 198668 | 83232 | 0.01697703 | passed | passed / passed | 0 | [Summary](../../7d5538c9-17e1-4de8-9f74-dd26a8a85918/summary.md) · [Patch](../../7d5538c9-17e1-4de8-9f74-dd26a8a85918/changes.patch) |
| 2f3b8f7e-b171-49ca-9333-5cef3698002d | T001 | clean | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 14 | 11636 | 93132 | 18291 | 123073 | 0 | 123073 | 49011 | 0.01040892 | passed | passed / passed | 0 | [Summary](../../2f3b8f7e-b171-49ca-9333-5cef3698002d/summary.md) · [Patch](../../2f3b8f7e-b171-49ca-9333-5cef3698002d/changes.patch) |
| 7735f7d1-7c99-4d4e-a770-c4d92d52764a | T001 | hexagonal | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 18 | 11316 | 146982 | 20806 | 179122 | 0 | 179122 | 48008 | 0.011290820000000002 | passed | passed / passed | 0 | [Summary](../../7735f7d1-7c99-4d4e-a770-c4d92d52764a/summary.md) · [Patch](../../7735f7d1-7c99-4d4e-a770-c4d92d52764a/changes.patch) |
| fbc07280-7b9f-4f58-b14c-afbadddfd6b9 | T007 | vertical-slice | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 28 | 23614 | 336607 | 29376 | 389625 | 0 | 389625 | 97004 | 0.021051069999999995 | passed | passed / passed | 0 | [Summary](../../fbc07280-7b9f-4f58-b14c-afbadddfd6b9/summary.md) · [Patch](../../fbc07280-7b9f-4f58-b14c-afbadddfd6b9/changes.patch) |
| 43b69a1d-9740-4a8f-a12f-87c417dc03cf | T007 | layered | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 18 | 18186 | 172115 | 25419 | 215738 | 0 | 215738 | 72039 | 0.01589975 | passed | passed / passed | 0 | [Summary](../../43b69a1d-9740-4a8f-a12f-87c417dc03cf/summary.md) · [Patch](../../43b69a1d-9740-4a8f-a12f-87c417dc03cf/changes.patch) |
| eebc9716-320f-41ab-baae-c914eb691bce | T007 | simple-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 10 | 18219 | 61808 | 21864 | 101901 | 0 | 101901 | 71333 | 0.014101379999999998 | passed | passed / passed | 0 | [Summary](../../eebc9716-320f-41ab-baae-c914eb691bce/summary.md) · [Patch](../../eebc9716-320f-41ab-baae-c914eb691bce/changes.patch) |

See the [full batch report](summary.md) for all 54 planned slots and their artifacts.

## Matched totals

Planned 54. Recorded 54. Omitted 0. Not run 0.
Verification level community-submitted. N/A indicates unavailable telemetry.
- Absent from agent telemetry or unavailable for this outcome.
Implementation token statistics cover submitted passing runs with complete usage.
The independent evaluator uses zero model tokens when it runs. A sum is N/A if any constituent count is unavailable.
- T001 / clean / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 119028 (n=3, Q1 112324.5, Q3 121050.5). Wall ms median 45894 (Q1 42009.5, Q3 47452.5).
  - Test tokens median 0 (n=3). Combined tokens median 119028 (n=3).
  - Token sums · implementation 347722, tests 0, combined 347722.
- T001 / hexagonal / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 168071 (n=3, Q1 141075.5, Q3 173596.5). Wall ms median 44968 (Q1 42371, Q3 46488).
  - Test tokens median 0 (n=3). Combined tokens median 168071 (n=3).
  - Token sums · implementation 461273, tests 0, combined 461273.
- T001 / layered / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 135279 (n=3, Q1 134863.5, Q3 149381). Wall ms median 43215 (Q1 43188.5, Q3 43615).
  - Test tokens median 0 (n=3). Combined tokens median 135279 (n=3).
  - Token sums · implementation 433210, tests 0, combined 433210.
- T001 / modular-monolith / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 118245 (n=3, Q1 106355.5, Q3 130619). Wall ms median 39966 (Q1 37279, Q3 40578.5).
  - Test tokens median 0 (n=3). Combined tokens median 118245 (n=3).
  - Token sums · implementation 355704, tests 0, combined 355704.
- T001 / simple-monolith / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 120278 (n=3, Q1 97539.5, Q3 124591.5). Wall ms median 41756 (Q1 39354.5, Q3 43172.5).
  - Test tokens median 0 (n=3). Combined tokens median 120278 (n=3).
  - Token sums · implementation 323984, tests 0, combined 323984.
- T001 / vertical-slice / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 142482 (n=3, Q1 124451, Q3 144961.5). Wall ms median 45576 (Q1 42038, Q3 45971.5).
  - Test tokens median 0 (n=3). Combined tokens median 142482 (n=3).
  - Token sums · implementation 396343, tests 0, combined 396343.
- T007 / clean / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 207213 (n=3, Q1 195979.5, Q3 221938.5). Wall ms median 95487 (Q1 86531.5, Q3 100412.5).
  - Test tokens median 0 (n=3). Combined tokens median 207213 (n=3).
  - Token sums · implementation 628623, tests 0, combined 628623.
- T007 / hexagonal / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 208646 (n=3, Q1 203657, Q3 226880.5). Wall ms median 81767 (Q1 81411.5, Q3 82499.5).
  - Test tokens median 0 (n=3). Combined tokens median 208646 (n=3).
  - Token sums · implementation 652429, tests 0, combined 652429.
- T007 / layered / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 148041 (n=3, Q1 145580, Q3 181889.5). Wall ms median 64166 (Q1 62058, Q3 68102.5).
  - Test tokens median 0 (n=3). Combined tokens median 148041 (n=3).
  - Token sums · implementation 506898, tests 0, combined 506898.
- T007 / modular-monolith / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 205580 (n=3, Q1 169895, Q3 258637.5). Wall ms median 100826 (Q1 87452, Q3 103058).
  - Test tokens median 0 (n=3). Combined tokens median 205580 (n=3).
  - Token sums · implementation 651485, tests 0, combined 651485.
- T007 / simple-monolith / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 101901 (n=3, Q1 98920, Q3 104082). Wall ms median 71333 (Q1 68715.5, Q3 73617).
  - Test tokens median 0 (n=3). Combined tokens median 101901 (n=3).
  - Token sums · implementation 304103, tests 0, combined 304103.
- T007 / vertical-slice / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 338052 (n=3, Q1 330904, Q3 363838.5). Wall ms median 97004 (Q1 95218, Q3 100430).
  - Test tokens median 0 (n=3). Combined tokens median 338052 (n=3).
  - Token sums · implementation 1051433, tests 0, combined 1051433.
- T015 / clean / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 82151 (n=3, Q1 80609, Q3 89867). Wall ms median 26315 (Q1 25975.5, Q3 26737.5).
  - Test tokens median 0 (n=3). Combined tokens median 82151 (n=3).
  - Token sums · implementation 258801, tests 0, combined 258801.
- T015 / hexagonal / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 116378 (n=3, Q1 108626, Q3 126377.5). Wall ms median 27598 (Q1 27289, Q3 28490).
  - Test tokens median 0 (n=3). Combined tokens median 116378 (n=3).
  - Token sums · implementation 353629, tests 0, combined 353629.
- T015 / layered / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 94777 (n=3, Q1 78156.5, Q3 101914.5). Wall ms median 22047 (Q1 21637, Q3 23563).
  - Test tokens median 0 (n=3). Combined tokens median 94777 (n=3).
  - Token sums · implementation 265365, tests 0, combined 265365.
- T015 / modular-monolith / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 93313 (n=3, Q1 89503, Q3 101385.5). Wall ms median 22680 (Q1 21233.5, Q3 23331).
  - Test tokens median 0 (n=3). Combined tokens median 93313 (n=3).
  - Token sums · implementation 288464, tests 0, combined 288464.
- T015 / simple-monolith / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 83407 (n=3, Q1 82629.5, Q3 88209.5). Wall ms median 25479 (Q1 25264, Q3 26795.5).
  - Test tokens median 0 (n=3). Combined tokens median 83407 (n=3).
  - Token sums · implementation 258271, tests 0, combined 258271.
- T015 / vertical-slice / claude-code / claude-haiku-5-5 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 89538 (n=3, Q1 88695.5, Q3 92771.5). Wall ms median 25351 (Q1 24028, Q3 25853.5).
  - Test tokens median 0 (n=3). Combined tokens median 89538 (n=3).
  - Token sums · implementation 273396, tests 0, combined 273396.

## Reproduction

```sh
npm ci
npm run benchmark -- --agent claude-code --live --model claude-haiku-5-5 --task all --task-version 0.3.0 --architecture all --repeat 3 --seed robokamran-20261231 --output .runs/reproduce-332ae88e-8322-427a-8ddf-82d39ef8888f
```

Use the [guide for claude-code in Agent adapters](../../../../../agents/README.md) for setup and authentication.
Local mode separates workspace files and uses the participant’s host permissions.
Passing test evidence covers the frozen checks. Provider telemetry is self-reported by the participant’s tooling.

## Contributor checklist

- [ ] Included all passing runs. Non-passing slots have no attached artifacts.
- [ ] Reviewed sanitized artifacts, patch scope and human assistance.
- [ ] Validated artifacts. Only submission paths changed.
- [ ] Used real participant telemetry for public evidence.
