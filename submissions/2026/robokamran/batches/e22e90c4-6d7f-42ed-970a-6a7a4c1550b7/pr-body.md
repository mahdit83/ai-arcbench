## Experiment objective

Compare token consumption on the same frozen features across the selected architectures.

- **T001 v0.3.0** Percentage-based expense splits. Prompt SHA-256 `faee2a798575f03382023a4872de980ac0091189abb592b98225f15cd6543f6d`. Baseline `57a6e000cbddd3575aac4b6ae3d1fc529c038907`. Scope is the target backend TypeScript. Shared input SHA-256 `11e2188c78bf3fdc6fdac229fd32ffa3b54f7297885015fa47e8fb0d242ec813`.
- **T007 v0.3.0** Expense editing and reversal. Prompt SHA-256 `cc70a3d4fa0a081816058f8cc1fc91ecc3c910f92e23edeb78d740282f2935bc`. Baseline `57a6e000cbddd3575aac4b6ae3d1fc529c038907`. Scope is the target backend TypeScript.
- **T015 v0.3.0** Duplicate expense prevention. Prompt SHA-256 `ecbc3d03c2e76f9e32f9590db6f55a81189fb3351302c688df5cb2fe2e3dc222`. Baseline `57a6e000cbddd3575aac4b6ae3d1fc529c038907`. Scope is the target backend TypeScript.

## Run configuration

Contributor robokamran. Started 2026-12-29T05:22:44.397Z. Repetitions 3. Seed `robokamran-20261229`.
Agent claude-code. Requested model `claude-sonnet-5-6`. Isolation local-workspace.
TypeScript on Node.js. Shared prompt and acceptance suite. Documentation condition `none`.
- Runner `0.8.0`, agent `2.1.358`, evaluator `3153d5b2d650dfee639d5be754ed3a8dbda387f6`, platform `linux x64 6.18.44-fc-v5796 v22.23.5`, settings `a76423f164c42e889de87946c2444656db6252e3d9e5874d10a7b9065d0fb4d6`.

## Attempts

| Run ID | Task | Architecture | Agent/version | Observed model | Repeat | Input | Output | Cache read | Cache write | Implementation tokens | Test tokens | Combined tokens | Wall ms | Cost USD | Outcome | Acceptance / baseline | Human interventions | Artifacts |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | ---: | --- |
| b72e719f-b92d-4d5e-85e3-b0437b8248cb | T007 | layered | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 5394 | 34812 | 13717 | 53931 | 0 | 53931 | 32172 | 0.11230519999999998 | passed | passed / passed | 0 | [Summary](../../b72e719f-b92d-4d5e-85e3-b0437b8248cb/summary.md) · [Patch](../../b72e719f-b92d-4d5e-85e3-b0437b8248cb/changes.patch) |
| 02ecc60f-d918-4f39-bd7a-2f50cc423a68 | T001 | clean | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 3670 | 36075 | 10641 | 50394 | 0 | 50394 | 24392 | 0.0828875 | passed | passed / passed | 0 | [Summary](../../02ecc60f-d918-4f39-bd7a-2f50cc423a68/summary.md) · [Patch](../../02ecc60f-d918-4f39-bd7a-2f50cc423a68/changes.patch) |
| ca36407d-3ce4-4865-9bf1-f47491af0b6f | T001 | vertical-slice | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 3713 | 35447 | 10134 | 49302 | 0 | 49302 | 24043 | 0.08122670000000001 | passed | passed / passed | 0 | [Summary](../../ca36407d-3ce4-4865-9bf1-f47491af0b6f/summary.md) · [Patch](../../ca36407d-3ce4-4865-9bf1-f47491af0b6f/changes.patch) |
| f43f9729-becb-4eec-afd0-8719db53e70c | T007 | vertical-slice | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 8128 | 37014 | 16002 | 61152 | 0 | 61152 | 47242 | 0.1490054 | passed | passed / passed | 0 | [Summary](../../f43f9729-becb-4eec-afd0-8719db53e70c/summary.md) · [Patch](../../f43f9729-becb-4eec-afd0-8719db53e70c/changes.patch) |
| 354e3357-1cd6-4f37-ab77-8ada3aacab13 | T007 | simple-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 5021 | 34613 | 10882 | 50524 | 0 | 50524 | 32105 | 0.09721529999999999 | passed | passed / passed | 0 | [Summary](../../354e3357-1cd6-4f37-ab77-8ada3aacab13/summary.md) · [Patch](../../354e3357-1cd6-4f37-ab77-8ada3aacab13/changes.patch) |
| cca86e14-93d4-4b6d-987b-4567ac05ee7a | T001 | clean | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 3621 | 36075 | 10760 | 50464 | 0 | 50464 | 24043 | 0.0828735 | passed | passed / passed | 0 | [Summary](../../cca86e14-93d4-4b6d-987b-4567ac05ee7a/summary.md) · [Patch](../../cca86e14-93d4-4b6d-987b-4567ac05ee7a/changes.patch) |
| 25d8ad9b-6bde-486a-a65f-dc04228aab85 | T007 | modular-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 6480 | 37732 | 14705 | 58925 | 0 | 58925 | 39630 | 0.1274092 | passed | passed / passed | 0 | [Summary](../../25d8ad9b-6bde-486a-a65f-dc04228aab85/summary.md) · [Patch](../../25d8ad9b-6bde-486a-a65f-dc04228aab85/changes.patch) |
| a9fbf802-0fb8-48c9-b25b-c03f8a0368db | T007 | modular-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 6963 | 37732 | 15383 | 60086 | 0 | 60086 | 41882 | 0.1349512 | passed | passed / passed | 0 | [Summary](../../a9fbf802-0fb8-48c9-b25b-c03f8a0368db/summary.md) · [Patch](../../a9fbf802-0fb8-48c9-b25b-c03f8a0368db/changes.patch) |
| 30843b14-5eb7-4db8-8a48-22a019faa970 | T015 | layered | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 2225 | 34174 | 10132 | 46539 | 0 | 46539 | 16602 | 0.0662114 | passed | passed / passed | 0 | [Summary](../../30843b14-5eb7-4db8-8a48-22a019faa970/summary.md) · [Patch](../../30843b14-5eb7-4db8-8a48-22a019faa970/changes.patch) |
| 1d6cd50b-57b0-47e2-944a-cdc75d91488a | T007 | simple-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 4940 | 34613 | 10888 | 50449 | 0 | 50449 | 30585 | 0.0964293 | passed | passed / passed | 0 | [Summary](../../1d6cd50b-57b0-47e2-944a-cdc75d91488a/summary.md) · [Patch](../../1d6cd50b-57b0-47e2-944a-cdc75d91488a/changes.patch) |
| 8ae29ff1-22cd-4243-9081-18884d924f46 | T001 | modular-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 3655 | 37305 | 11825 | 52793 | 0 | 52793 | 23508 | 0.0875965 | passed | passed / passed | 0 | [Summary](../../8ae29ff1-22cd-4243-9081-18884d924f46/summary.md) · [Patch](../../8ae29ff1-22cd-4243-9081-18884d924f46/changes.patch) |
| 16604c70-f666-4914-92cd-ac079b1be521 | T001 | simple-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 3558 | 34357 | 9355 | 47278 | 0 | 47278 | 23309 | 0.0764517 | passed | passed / passed | 0 | [Summary](../../16604c70-f666-4914-92cd-ac079b1be521/summary.md) · [Patch](../../16604c70-f666-4914-92cd-ac079b1be521/changes.patch) |

See the [full batch report](summary.md) for all 54 planned slots and their artifacts.

## Matched totals

Planned 54. Recorded 54. Omitted 0. Not run 0.
Verification level community-submitted. N/A indicates unavailable telemetry.
- Absent from agent telemetry or unavailable for this outcome.
Implementation token statistics cover submitted passing runs with complete usage.
The independent evaluator uses zero model tokens when it runs. A sum is N/A if any constituent count is unavailable.
- T001 / clean / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 50464 (n=3, Q1 50429, Q3 50722.5). Wall ms median 24392 (Q1 24217.5, Q3 24892).
  - Test tokens median 0 (n=3). Combined tokens median 50464 (n=3).
  - Token sums · implementation 151839, tests 0, combined 151839.
- T001 / hexagonal / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 53316 (n=3, Q1 52832.5, Q3 61660). Wall ms median 29497 (Q1 28612, Q3 31832.5).
  - Test tokens median 0 (n=3). Combined tokens median 53316 (n=3).
  - Token sums · implementation 175669, tests 0, combined 175669.
- T001 / layered / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 49802 (n=3, Q1 49679.5, Q3 50095). Wall ms median 25585 (Q1 24564, Q3 26032).
  - Test tokens median 0 (n=3). Combined tokens median 49802 (n=3).
  - Token sums · implementation 149747, tests 0, combined 149747.
- T001 / modular-monolith / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 53191 (n=3, Q1 52992, Q3 53409.5). Wall ms median 25384 (Q1 24446, Q3 25837).
  - Test tokens median 0 (n=3). Combined tokens median 53191 (n=3).
  - Token sums · implementation 159612, tests 0, combined 159612.
- T001 / simple-monolith / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 47278 (n=3, Q1 46957.5, Q3 47743.5). Wall ms median 23309 (Q1 23222.5, Q3 25076.5).
  - Test tokens median 0 (n=3). Combined tokens median 47278 (n=3).
  - Token sums · implementation 142124, tests 0, combined 142124.
- T001 / vertical-slice / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 49302 (n=3, Q1 48924.5, Q3 49949.5). Wall ms median 26001 (Q1 25022, Q3 26200.5).
  - Test tokens median 0 (n=3). Combined tokens median 49302 (n=3).
  - Token sums · implementation 148446, tests 0, combined 148446.
- T007 / clean / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 56496 (n=3, Q1 56322, Q3 56548). Wall ms median 37296 (Q1 37037.5, Q3 37348).
  - Test tokens median 0 (n=3). Combined tokens median 56496 (n=3).
  - Token sums · implementation 169244, tests 0, combined 169244.
- T007 / hexagonal / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 59337 (n=3, Q1 58874, Q3 59697.5). Wall ms median 41968 (Q1 40664.5, Q3 43649).
  - Test tokens median 0 (n=3). Combined tokens median 59337 (n=3).
  - Token sums · implementation 177806, tests 0, combined 177806.
- T007 / layered / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 54024 (n=3, Q1 53977.5, Q3 54371.5). Wall ms median 33281 (Q1 32726.5, Q3 34617).
  - Test tokens median 0 (n=3). Combined tokens median 54024 (n=3).
  - Token sums · implementation 162674, tests 0, combined 162674.
- T007 / modular-monolith / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 59577 (n=3, Q1 59251, Q3 59831.5). Wall ms median 41882 (Q1 40756, Q3 41995.5).
  - Test tokens median 0 (n=3). Combined tokens median 59577 (n=3).
  - Token sums · implementation 178588, tests 0, combined 178588.
- T007 / simple-monolith / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 50524 (n=3, Q1 50486.5, Q3 51136). Wall ms median 32105 (Q1 31345, Q3 34722).
  - Test tokens median 0 (n=3). Combined tokens median 50524 (n=3).
  - Token sums · implementation 152721, tests 0, combined 152721.
- T007 / vertical-slice / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 61543 (n=3, Q1 61347.5, Q3 61605). Wall ms median 48256 (Q1 47749, Q3 50280.5).
  - Test tokens median 0 (n=3). Combined tokens median 61543 (n=3).
  - Token sums · implementation 184362, tests 0, combined 184362.
- T015 / clean / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 47550 (n=3, Q1 47540.5, Q3 55391). Wall ms median 19012 (Q1 18976, Q3 20127.5).
  - Test tokens median 0 (n=3). Combined tokens median 47550 (n=3).
  - Token sums · implementation 158313, tests 0, combined 158313.
- T015 / hexagonal / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 49719 (n=3, Q1 48915, Q3 56789). Wall ms median 20395 (Q1 20352.5, Q3 21808.5).
  - Test tokens median 0 (n=3). Combined tokens median 49719 (n=3).
  - Token sums · implementation 161689, tests 0, combined 161689.
- T015 / layered / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 46374 (n=3, Q1 46290, Q3 46456.5). Wall ms median 15954 (Q1 15933, Q3 16278).
  - Test tokens median 0 (n=3). Combined tokens median 46374 (n=3).
  - Token sums · implementation 139119, tests 0, combined 139119.
- T015 / modular-monolith / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 48313 (n=3, Q1 48191, Q3 48672.5). Wall ms median 16890 (Q1 16306.5, Q3 17264.5).
  - Test tokens median 0 (n=3). Combined tokens median 48313 (n=3).
  - Token sums · implementation 145414, tests 0, combined 145414.
- T015 / simple-monolith / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 43219 (n=3, Q1 43175.5, Q3 43362). Wall ms median 15066 (Q1 14776, Q3 16044.5).
  - Test tokens median 0 (n=3). Combined tokens median 43219 (n=3).
  - Token sums · implementation 129856, tests 0, combined 129856.
- T015 / vertical-slice / claude-code / claude-sonnet-5-6 / permission mode acceptEdits. n=3, passed=3, failed=0, timeouts=0. Implementation tokens median 57730 (n=3, Q1 51953, Q3 57927.5). Wall ms median 17512 (Q1 17253, Q3 18275.5).
  - Test tokens median 0 (n=3). Combined tokens median 57730 (n=3).
  - Token sums · implementation 162031, tests 0, combined 162031.

## Reproduction

```sh
npm ci
npm run benchmark -- --agent claude-code --live --model claude-sonnet-5-6 --task all --task-version 0.3.0 --architecture all --repeat 3 --seed robokamran-20261229 --output .runs/reproduce-e22e90c4-6d7f-42ed-970a-6a7a4c1550b7
```

Use the [guide for claude-code in Agent adapters](../../../../../agents/README.md) for setup and authentication.
Local mode separates workspace files and uses the participant’s host permissions.
Passing test evidence covers the frozen checks. Provider telemetry is self-reported by the participant’s tooling.

## Contributor checklist

- [ ] Included all passing runs. Non-passing slots have no attached artifacts.
- [ ] Reviewed sanitized artifacts, patch scope and human assistance.
- [ ] Validated artifacts. Only submission paths changed.
- [ ] Used real participant telemetry for public evidence.
