## Experiment objective

Compare token consumption on the same frozen features across the selected architectures.

- **T001 v0.3.0** Percentage-based expense splits. Prompt SHA-256 `faee2a798575f03382023a4872de980ac0091189abb592b98225f15cd6543f6d`. Baseline `57a6e000cbddd3575aac4b6ae3d1fc529c038907`. Scope is the target backend TypeScript. Shared input SHA-256 `11e2188c78bf3fdc6fdac229fd32ffa3b54f7297885015fa47e8fb0d242ec813`.
- **T007 v0.3.0** Expense editing and reversal. Prompt SHA-256 `cc70a3d4fa0a081816058f8cc1fc91ecc3c910f92e23edeb78d740282f2935bc`. Baseline `57a6e000cbddd3575aac4b6ae3d1fc529c038907`. Scope is the target backend TypeScript.
- **T015 v0.3.0** Duplicate expense prevention. Prompt SHA-256 `ecbc3d03c2e76f9e32f9590db6f55a81189fb3351302c688df5cb2fe2e3dc222`. Baseline `57a6e000cbddd3575aac4b6ae3d1fc529c038907`. Scope is the target backend TypeScript.

## Run configuration

Contributor robokamran. Started 2026-12-30T05:47:09.119Z. Repetitions 3. Seed `robokamran-20261230`.
Agent claude-code. Requested model `claude-opus-5-6`. Isolation local-workspace.
TypeScript on Node.js. Shared prompt and acceptance suite. Documentation condition `none`.
- Runner `0.8.0`, agent `2.1.358`, evaluator `3153d5b2d650dfee639d5be754ed3a8dbda387f6`, platform `linux x64 6.6.87.2-microsoft-standard-WSL2 v22.23.5`, settings `2f12af5299079734cc3be77e973823f39309ae3422c49b47375bc56b4a95c987`.

## Attempts

| Run ID | Task | Architecture | Agent/version | Observed model | Repeat | Input | Output | Cache read | Cache write | Implementation tokens | Test tokens | Combined tokens | Wall ms | Cost USD | Outcome | Acceptance / baseline | Human interventions | Artifacts |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | ---: | --- |
| c054b968-e370-4412-92f9-668b88634b08 | T001 | vertical-slice | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 3778 | 32554 | 11129 | 47469 | 0 | 47469 | 29841 | 0.1711348 | passed | passed / passed | 0 | [Summary](../../c054b968-e370-4412-92f9-668b88634b08/summary.md) · [Patch](../../c054b968-e370-4412-92f9-668b88634b08/changes.patch) |
| 1f4607d9-840a-4d1d-acf4-3f4ef122c33c | T015 | modular-monolith | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 2245 | 34438 | 10298 | 46989 | 0 | 46989 | 18816 | 0.1342036 | passed | passed / passed | 0 | [Summary](../../1f4607d9-840a-4d1d-acf4-3f4ef122c33c/summary.md) · [Patch](../../1f4607d9-840a-4d1d-acf4-3f4ef122c33c/changes.patch) |
| d606415c-1021-420e-9644-f64d7427df21 | T007 | simple-monolith | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 4691 | 30937 | 14841 | 50477 | 0 | 50477 | 37627 | 0.2187674 | passed | passed / passed | 0 | [Summary](../../d606415c-1021-420e-9644-f64d7427df21/summary.md) · [Patch](../../d606415c-1021-420e-9644-f64d7427df21/changes.patch) |
| 3e955e6e-fb38-409e-a5f0-778fe7195a93 | T007 | simple-monolith | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 4452 | 31971 | 13432 | 49863 | 0 | 49863 | 36310 | 0.2029222 | passed | passed / passed | 0 | [Summary](../../3e955e6e-fb38-409e-a5f0-778fe7195a93/summary.md) · [Patch](../../3e955e6e-fb38-409e-a5f0-778fe7195a93/changes.patch) |
| ce5ab337-2140-4d46-9a5b-0115347cfa7f | T001 | hexagonal | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 4329 | 33880 | 11496 | 49713 | 0 | 49713 | 34856 | 0.18535600000000002 | passed | passed / passed | 0 | [Summary](../../ce5ab337-2140-4d46-9a5b-0115347cfa7f/summary.md) · [Patch](../../ce5ab337-2140-4d46-9a5b-0115347cfa7f/changes.patch) |
| 0b52b537-0153-4f06-b522-cc721dba2255 | T015 | simple-monolith | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 1848 | 31175 | 7397 | 40428 | 0 | 40428 | 18084 | 0.10240300000000001 | passed | passed / passed | 0 | [Summary](../../0b52b537-0153-4f06-b522-cc721dba2255/summary.md) · [Patch](../../0b52b537-0153-4f06-b522-cc721dba2255/changes.patch) |
| 26091d68-3842-4ed1-be69-e65ead2be889 | T001 | layered | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 3870 | 33731 | 11007 | 48616 | 0 | 48616 | 31459 | 0.1722342 | passed | passed / passed | 0 | [Summary](../../26091d68-3842-4ed1-be69-e65ead2be889/summary.md) · [Patch](../../26091d68-3842-4ed1-be69-e65ead2be889/changes.patch) |
| 482c62c1-d5cb-4ac2-82c6-d7109235e62c | T001 | clean | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 3475 | 33555 | 10596 | 47634 | 0 | 47634 | 29187 | 0.161011 | passed | passed / passed | 0 | [Summary](../../482c62c1-d5cb-4ac2-82c6-d7109235e62c/summary.md) · [Patch](../../482c62c1-d5cb-4ac2-82c6-d7109235e62c/changes.patch) |
| 760a416e-3685-4db7-93b7-03c0e88eb5d3 | T015 | hexagonal | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 2866 | 33262 | 10359 | 46495 | 0 | 46495 | 23907 | 0.1468764 | passed | passed / passed | 0 | [Summary](../../760a416e-3685-4db7-93b7-03c0e88eb5d3/summary.md) · [Patch](../../760a416e-3685-4db7-93b7-03c0e88eb5d3/changes.patch) |
| 1e804e34-be0e-46a0-8718-c0137c076a31 | T001 | modular-monolith | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 3968 | 34930 | 12274 | 51180 | 0 | 51180 | 31459 | 0.18456999999999998 | passed | passed / passed | 0 | [Summary](../../1e804e34-be0e-46a0-8718-c0137c076a31/summary.md) · [Patch](../../1e804e34-be0e-46a0-8718-c0137c076a31/changes.patch) |
| 4af9bd56-b3a6-4f8f-9481-fbdc3280f68d | T007 | hexagonal | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 7507 | 34125 | 15666 | 57306 | 0 | 57306 | 56835 | 0.282325 | passed | passed / passed | 0 | [Summary](../../4af9bd56-b3a6-4f8f-9481-fbdc3280f68d/summary.md) · [Patch](../../4af9bd56-b3a6-4f8f-9481-fbdc3280f68d/changes.patch) |
| 778f9308-f357-459f-be7b-80e44593ea95 | T015 | modular-monolith | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 2480 | 34454 | 10737 | 47679 | 0 | 47679 | 21683 | 0.1424188 | passed | passed / passed | 0 | [Summary](../../778f9308-f357-459f-be7b-80e44593ea95/summary.md) · [Patch](../../778f9308-f357-459f-be7b-80e44593ea95/changes.patch) |

See the [full batch report](summary.md) for all 54 planned slots and their artifacts.

## Matched totals

Planned 54. Recorded 53. Omitted 1. Not run 0.
Verification level community-submitted. N/A indicates unavailable telemetry.
- Absent from agent telemetry or unavailable for this outcome.
Implementation token statistics cover submitted passing runs with complete usage.
The independent evaluator uses zero model tokens when it runs. A sum is N/A if any constituent count is unavailable.
- T001 / clean / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 47634 (n=3, Q1 47148, Q3 47706). Wall ms median 28703 (Q1 28371.5, Q3 28945).
  - Test tokens median 0 (n=3). Combined tokens median 47634 (n=3).
  - Token sums · implementation 142074, tests 0, combined 142074.
- T001 / hexagonal / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 49713 (n=3, Q1 49676, Q3 49864). Wall ms median 34046 (Q1 33411.5, Q3 34451).
  - Test tokens median 0 (n=3). Combined tokens median 49713 (n=3).
  - Token sums · implementation 149367, tests 0, combined 149367.
- T001 / layered / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=2, passed=2, failed=0, timeouts=0. Implementation tokens median 47886.5 (n=2, Q1 47521.75, Q3 48251.25). Wall ms median 31033 (Q1 30820, Q3 31246).
  - Test tokens median 0 (n=2). Combined tokens median 47886.5 (n=2).
  - Token sums · implementation 95773, tests 0, combined 95773.
- T001 / modular-monolith / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 51662 (n=3, Q1 51421, Q3 51676). Wall ms median 31459 (Q1 31398.5, Q3 31528).
  - Test tokens median 0 (n=3). Combined tokens median 51662 (n=3).
  - Token sums · implementation 154532, tests 0, combined 154532.
- T001 / simple-monolith / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 45301 (n=3, Q1 44596.5, Q3 45460.5). Wall ms median 28928 (Q1 28489.5, Q3 28955.5).
  - Test tokens median 0 (n=3). Combined tokens median 45301 (n=3).
  - Token sums · implementation 134813, tests 0, combined 134813.
- T001 / vertical-slice / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 47469 (n=3, Q1 46933.5, Q3 47730.5). Wall ms median 29769 (Q1 29406, Q3 29805).
  - Test tokens median 0 (n=3). Combined tokens median 47469 (n=3).
  - Token sums · implementation 141859, tests 0, combined 141859.
- T007 / clean / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 53018 (n=3, Q1 52987.5, Q3 53558). Wall ms median 44668 (Q1 44445.5, Q3 46174).
  - Test tokens median 0 (n=3). Combined tokens median 53018 (n=3).
  - Token sums · implementation 160073, tests 0, combined 160073.
- T007 / hexagonal / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 57306 (n=3, Q1 57178, Q3 57411.5). Wall ms median 56835 (Q1 56634.5, Q3 57046.5).
  - Test tokens median 0 (n=3). Combined tokens median 57306 (n=3).
  - Token sums · implementation 171873, tests 0, combined 171873.
- T007 / layered / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 50222 (n=3, Q1 50035.5, Q3 50268.5). Wall ms median 38452 (Q1 38310, Q3 39603).
  - Test tokens median 0 (n=3). Combined tokens median 50222 (n=3).
  - Token sums · implementation 150386, tests 0, combined 150386.
- T007 / modular-monolith / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 56799 (n=3, Q1 56518.5, Q3 56843.5). Wall ms median 50823 (Q1 50104, Q3 51163.5).
  - Test tokens median 0 (n=3). Combined tokens median 56799 (n=3).
  - Token sums · implementation 169925, tests 0, combined 169925.
- T007 / simple-monolith / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 49863 (n=3, Q1 49798, Q3 50170). Wall ms median 36310 (Q1 35656, Q3 36968.5).
  - Test tokens median 0 (n=3). Combined tokens median 49863 (n=3).
  - Token sums · implementation 150073, tests 0, combined 150073.
- T007 / vertical-slice / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 57826 (n=3, Q1 57537, Q3 68567.5). Wall ms median 57958 (Q1 56922, Q3 59322).
  - Test tokens median 0 (n=3). Combined tokens median 57826 (n=3).
  - Token sums · implementation 194383, tests 0, combined 194383.
- T015 / clean / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 44940 (n=3, Q1 44887, Q3 50512). Wall ms median 20633 (Q1 20308, Q3 20807).
  - Test tokens median 0 (n=3). Combined tokens median 44940 (n=3).
  - Token sums · implementation 145858, tests 0, combined 145858.
- T015 / hexagonal / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 46495 (n=3, Q1 46421.5, Q3 46521.5). Wall ms median 23907 (Q1 23766, Q3 24126).
  - Test tokens median 0 (n=3). Combined tokens median 46495 (n=3).
  - Token sums · implementation 139391, tests 0, combined 139391.
- T015 / layered / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 43481 (n=3, Q1 43371, Q3 48666). Wall ms median 19331 (Q1 19184.5, Q3 19527.5).
  - Test tokens median 0 (n=3). Combined tokens median 43481 (n=3).
  - Token sums · implementation 140593, tests 0, combined 140593.
- T015 / modular-monolith / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 46989 (n=3, Q1 46975.5, Q3 47334). Wall ms median 19528 (Q1 19172, Q3 20605.5).
  - Test tokens median 0 (n=3). Combined tokens median 46989 (n=3).
  - Token sums · implementation 141630, tests 0, combined 141630.
- T015 / simple-monolith / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 40243 (n=3, Q1 40194.5, Q3 40335.5). Wall ms median 17190 (Q1 17056.5, Q3 17637).
  - Test tokens median 0 (n=3). Combined tokens median 40243 (n=3).
  - Token sums · implementation 120817, tests 0, combined 120817.
- T015 / vertical-slice / claude-code / claude-opus-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 44955 (n=3, Q1 44864.5, Q3 45453.5). Wall ms median 21781 (Q1 21691.5, Q3 22764).
  - Test tokens median 0 (n=3). Combined tokens median 44955 (n=3).
  - Token sums · implementation 135681, tests 0, combined 135681.

## Reproduction

```sh
npm ci
npm run benchmark -- --agent claude-code --live --model claude-opus-5-6 --task all --task-version 0.3.0 --architecture all --repeat 3 --seed robokamran-20261230 --output .runs/reproduce-015425d9-18bf-4f79-8ea1-ccffe0e99b3c
```

Use the [guide for claude-code in Agent adapters](../../../../../agents/README.md) for setup and authentication.
Local mode separates workspace files and uses the participant’s host permissions.
Passing test evidence covers the frozen checks. Provider telemetry is self-reported by the participant’s tooling.

## Contributor checklist

- [ ] Included all passing runs. Non-passing slots have no attached artifacts.
- [ ] Reviewed sanitized artifacts, patch scope and human assistance.
- [ ] Validated artifacts. Only submission paths changed.
- [ ] Used real participant telemetry for public evidence.
