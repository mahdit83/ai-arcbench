# [Benchmark] batch | all-architectures | claude-code/claude-sonnet-5-6 | e22e90c4-6d7f-42ed-970a-6a7a4c1550b7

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
| 1c4c850c-d815-4650-bff6-097605dcb3ef | T001 | clean | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 3872 | 36233 | 10868 | 50981 | 0 | 50981 | 25392 | 0.0858313 | passed | passed / passed | 0 | [Summary](../../1c4c850c-d815-4650-bff6-097605dcb3ef/summary.md) · [Patch](../../1c4c850c-d815-4650-bff6-097605dcb3ef/changes.patch) |
| 1eeeda59-6d0a-405f-8562-b22dbea5ae45 | T015 | vertical-slice | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 10 | 2098 | 47617 | 8005 | 57730 | 0 | 57730 | 16994 | 0.0577817 | passed | passed / passed | 0 | [Summary](../../1eeeda59-6d0a-405f-8562-b22dbea5ae45/summary.md) · [Patch](../../1eeeda59-6d0a-405f-8562-b22dbea5ae45/changes.patch) |
| 033f4d36-aa5e-41fd-b20d-d1971120d81f | T007 | layered | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 5537 | 35988 | 12491 | 54024 | 0 | 54024 | 33281 | 0.1089488 | passed | passed / passed | 0 | [Summary](../../033f4d36-aa5e-41fd-b20d-d1971120d81f/summary.md) · [Patch](../../033f4d36-aa5e-41fd-b20d-d1971120d81f/changes.patch) |
| 31daaf8b-221f-450b-a39a-2ff647b26e09 | T001 | simple-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 4031 | 34367 | 9803 | 48209 | 0 | 48209 | 26844 | 0.0829747 | passed | passed / passed | 0 | [Summary](../../31daaf8b-221f-450b-a39a-2ff647b26e09/summary.md) · [Patch](../../31daaf8b-221f-450b-a39a-2ff647b26e09/changes.patch) |
| dbcdf02e-d2c9-420f-b971-64631252f7ff | T015 | simple-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 1872 | 33787 | 7552 | 43219 | 0 | 43219 | 15066 | 0.0523227 | passed | passed / passed | 0 | [Summary](../../dbcdf02e-d2c9-420f-b971-64631252f7ff/summary.md) · [Patch](../../dbcdf02e-d2c9-420f-b971-64631252f7ff/changes.patch) |
| 8fe7ea59-784b-4911-b569-f862fcaf15a3 | T007 | hexagonal | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 7262 | 36773 | 15294 | 59337 | 0 | 59337 | 41968 | 0.1374893 | passed | passed / passed | 0 | [Summary](../../8fe7ea59-784b-4911-b569-f862fcaf15a3/summary.md) · [Patch](../../8fe7ea59-784b-4911-b569-f862fcaf15a3/changes.patch) |
| 4b4ab219-ec1b-4dfe-9e84-b7a160c3fa0c | T001 | modular-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 4067 | 37320 | 12233 | 53628 | 0 | 53628 | 26290 | 0.09334999999999999 | passed | passed / passed | 0 | [Summary](../../4b4ab219-ec1b-4dfe-9e84-b7a160c3fa0c/summary.md) · [Patch](../../4b4ab219-ec1b-4dfe-9e84-b7a160c3fa0c/changes.patch) |
| fc3877d7-9714-4f7c-be0c-099f18674c90 | T015 | vertical-slice | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 10 | 2277 | 47622 | 8216 | 58125 | 0 | 58125 | 17512 | 0.0604162 | passed | passed / passed | 0 | [Summary](../../fc3877d7-9714-4f7c-be0c-099f18674c90/summary.md) · [Patch](../../fc3877d7-9714-4f7c-be0c-099f18674c90/changes.patch) |
| 4f5e06fa-6e65-4ddf-9153-c03d81f440cb | T007 | hexagonal | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 6859 | 36743 | 14801 | 58411 | 0 | 58411 | 39361 | 0.1314843 | passed | passed / passed | 0 | [Summary](../../4f5e06fa-6e65-4ddf-9153-c03d81f440cb/summary.md) · [Patch](../../4f5e06fa-6e65-4ddf-9153-c03d81f440cb/changes.patch) |
| df83dd3f-c15d-4642-b342-cde0d0f9b735 | T007 | clean | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 6194 | 36479 | 13919 | 56600 | 0 | 56600 | 37400 | 0.1212799 | passed | passed / passed | 0 | [Summary](../../df83dd3f-c15d-4642-b342-cde0d0f9b735/summary.md) · [Patch](../../df83dd3f-c15d-4642-b342-cde0d0f9b735/changes.patch) |
| 19ed66fd-7dc9-42e7-be9b-420ee1a153b1 | T001 | layered | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 3971 | 35742 | 10667 | 50388 | 0 | 50388 | 26479 | 0.0859682 | passed | passed / passed | 0 | [Summary](../../19ed66fd-7dc9-42e7-be9b-420ee1a153b1/summary.md) · [Patch](../../19ed66fd-7dc9-42e7-be9b-420ee1a153b1/changes.patch) |
| 39f9bd11-0eca-4f83-a9f6-ea5677150c51 | T015 | modular-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 2070 | 36245 | 9746 | 48069 | 0 | 48069 | 15723 | 0.0633245 | passed | passed / passed | 0 | [Summary](../../39f9bd11-0eca-4f83-a9f6-ea5677150c51/summary.md) · [Patch](../../39f9bd11-0eca-4f83-a9f6-ea5677150c51/changes.patch) |
| f870482f-5eb3-403a-b72c-b33ddf16ffbc | T015 | layered | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 2172 | 35159 | 9035 | 46374 | 0 | 46374 | 15912 | 0.0613919 | passed | passed / passed | 0 | [Summary](../../f870482f-5eb3-403a-b72c-b33ddf16ffbc/summary.md) · [Patch](../../f870482f-5eb3-403a-b72c-b33ddf16ffbc/changes.patch) |
| c542ce14-f8ba-401d-adec-4b780e285baf | T015 | clean | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 10 | 2718 | 50534 | 9970 | 63232 | 0 | 63232 | 21243 | 0.0721334 | passed | passed / passed | 0 | [Summary](../../c542ce14-f8ba-401d-adec-4b780e285baf/summary.md) · [Patch](../../c542ce14-f8ba-401d-adec-4b780e285baf/changes.patch) |
| e9a6223b-94b4-4b5a-8b86-f472b25ed1b1 | T007 | hexagonal | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 7726 | 36743 | 15581 | 60058 | 0 | 60058 | 45330 | 0.14327430000000002 | passed | passed / passed | 0 | [Summary](../../e9a6223b-94b4-4b5a-8b86-f472b25ed1b1/summary.md) · [Patch](../../e9a6223b-94b4-4b5a-8b86-f472b25ed1b1/changes.patch) |
| 65119be2-beec-4e37-89d5-705d15a77640 | T007 | simple-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 5892 | 34613 | 11235 | 51748 | 0 | 51748 | 37339 | 0.1073373 | passed | passed / passed | 0 | [Summary](../../65119be2-beec-4e37-89d5-705d15a77640/summary.md) · [Patch](../../65119be2-beec-4e37-89d5-705d15a77640/changes.patch) |
| 61a3c8c6-92a2-4580-8464-47747ce24b89 | T001 | layered | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 3601 | 35729 | 10464 | 49802 | 0 | 49802 | 23543 | 0.0814549 | passed | passed / passed | 0 | [Summary](../../61a3c8c6-92a2-4580-8464-47747ce24b89/summary.md) · [Patch](../../61a3c8c6-92a2-4580-8464-47747ce24b89/changes.patch) |
| 4f46f674-5df3-4beb-96f8-1dc288ed172f | T015 | vertical-slice | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 2481 | 34923 | 8764 | 46176 | 0 | 46176 | 19039 | 0.06337430000000001 | passed | passed / passed | 0 | [Summary](../../4f46f674-5df3-4beb-96f8-1dc288ed172f/summary.md) · [Patch](../../4f46f674-5df3-4beb-96f8-1dc288ed172f/changes.patch) |
| e0f47321-4590-49ec-a5f8-1e9226b42a03 | T001 | vertical-slice | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 4062 | 35752 | 10775 | 50597 | 0 | 50597 | 26400 | 0.08731119999999999 | passed | passed / passed | 0 | [Summary](../../e0f47321-4590-49ec-a5f8-1e9226b42a03/summary.md) · [Patch](../../e0f47321-4590-49ec-a5f8-1e9226b42a03/changes.patch) |
| 58248c45-026e-4761-bf48-c861f6fbe6ff | T001 | vertical-slice | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 3918 | 34810 | 9811 | 48547 | 0 | 48547 | 26001 | 0.081921 | passed | passed / passed | 0 | [Summary](../../58248c45-026e-4761-bf48-c861f6fbe6ff/summary.md) · [Patch](../../58248c45-026e-4761-bf48-c861f6fbe6ff/changes.patch) |
| 9fdb802b-cbc0-4758-870e-8211fac47b19 | T001 | modular-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 3862 | 37350 | 11971 | 53191 | 0 | 53191 | 25384 | 0.090255 | passed | passed / passed | 0 | [Summary](../../9fdb802b-cbc0-4758-870e-8211fac47b19/summary.md) · [Patch](../../9fdb802b-cbc0-4758-870e-8211fac47b19/changes.patch) |
| c56a34e4-53e0-4773-a407-5ff2240cb34b | T001 | hexagonal | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 4798 | 36334 | 12176 | 53316 | 0 | 53316 | 29497 | 0.10033339999999998 | passed | passed / passed | 0 | [Summary](../../c56a34e4-53e0-4773-a407-5ff2240cb34b/summary.md) · [Patch](../../c56a34e4-53e0-4773-a407-5ff2240cb34b/changes.patch) |
| 06960eae-0329-4b8b-b3e9-adc27a1a89e5 | T001 | hexagonal | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 4300 | 36497 | 11544 | 52349 | 0 | 52349 | 27727 | 0.0928417 | passed | passed / passed | 0 | [Summary](../../06960eae-0329-4b8b-b3e9-adc27a1a89e5/summary.md) · [Patch](../../06960eae-0329-4b8b-b3e9-adc27a1a89e5/changes.patch) |
| a8998ef6-1b46-4c80-9992-6b9d8be395fd | T015 | hexagonal | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 10 | 2848 | 50641 | 10360 | 63859 | 0 | 63859 | 20395 | 0.0750041 | passed | passed / passed | 0 | [Summary](../../a8998ef6-1b46-4c80-9992-6b9d8be395fd/summary.md) · [Patch](../../a8998ef6-1b46-4c80-9992-6b9d8be395fd/changes.patch) |
| e7d11c93-24bd-49fe-9135-76f6d44b1364 | T007 | clean | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 5988 | 36479 | 13673 | 56148 | 0 | 56148 | 36779 | 0.1182359 | passed | passed / passed | 0 | [Summary](../../e7d11c93-24bd-49fe-9135-76f6d44b1364/summary.md) · [Patch](../../e7d11c93-24bd-49fe-9135-76f6d44b1364/changes.patch) |
| 5cada10b-2310-4037-a4a2-f8e33338b863 | T001 | hexagonal | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 10 | 5216 | 52417 | 12361 | 70004 | 0 | 70004 | 34168 | 0.10686570000000001 | passed | passed / passed | 0 | [Summary](../../5cada10b-2310-4037-a4a2-f8e33338b863/summary.md) · [Patch](../../5cada10b-2310-4037-a4a2-f8e33338b863/changes.patch) |
| 90f788cc-7145-46cb-8457-82f4848b6a45 | T001 | simple-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 3248 | 34367 | 9014 | 46637 | 0 | 46637 | 23136 | 0.07198869999999999 | passed | passed / passed | 0 | [Summary](../../90f788cc-7145-46cb-8457-82f4848b6a45/summary.md) · [Patch](../../90f788cc-7145-46cb-8457-82f4848b6a45/changes.patch) |
| a73cf27c-8373-4bb8-a8c7-21a39ceb6494 | T015 | modular-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 2367 | 36245 | 10412 | 49032 | 0 | 49032 | 17639 | 0.0689585 | passed | passed / passed | 0 | [Summary](../../a73cf27c-8373-4bb8-a8c7-21a39ceb6494/summary.md) · [Patch](../../a73cf27c-8373-4bb8-a8c7-21a39ceb6494/changes.patch) |
| bbb99041-c178-4bd9-b9f9-7ca9659db4ba | T015 | hexagonal | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 2887 | 35273 | 9943 | 48111 | 0 | 48111 | 20310 | 0.07218530000000001 | passed | passed / passed | 0 | [Summary](../../bbb99041-c178-4bd9-b9f9-7ca9659db4ba/summary.md) · [Patch](../../bbb99041-c178-4bd9-b9f9-7ca9659db4ba/changes.patch) |
| 9ea9f664-6969-4f1b-bf28-676f6297f821 | T015 | clean | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 2622 | 35012 | 9889 | 47531 | 0 | 47531 | 18940 | 0.0692932 | passed | passed / passed | 0 | [Summary](../../9ea9f664-6969-4f1b-bf28-676f6297f821/summary.md) · [Patch](../../9ea9f664-6969-4f1b-bf28-676f6297f821/changes.patch) |
| 882b8d65-fc7e-4443-ae76-61b32e48bc60 | T007 | vertical-slice | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 8273 | 37014 | 16248 | 61543 | 0 | 61543 | 48256 | 0.1514394 | passed | passed / passed | 0 | [Summary](../../882b8d65-fc7e-4443-ae76-61b32e48bc60/summary.md) · [Patch](../../882b8d65-fc7e-4443-ae76-61b32e48bc60/changes.patch) |
| 066b0398-bd66-435f-a57b-5b53530b832c | T007 | modular-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 6889 | 37716 | 14964 | 59577 | 0 | 59577 | 42109 | 0.1325336 | passed | passed / passed | 0 | [Summary](../../066b0398-bd66-435f-a57b-5b53530b832c/summary.md) · [Patch](../../066b0398-bd66-435f-a57b-5b53530b832c/changes.patch) |
| 2b12312a-4c4d-4ed0-8893-61ff7e91e06f | T015 | modular-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 2191 | 36231 | 9883 | 48313 | 0 | 48313 | 16890 | 0.0650811 | passed | passed / passed | 0 | [Summary](../../2b12312a-4c4d-4ed0-8893-61ff7e91e06f/summary.md) · [Patch](../../2b12312a-4c4d-4ed0-8893-61ff7e91e06f/changes.patch) |
| 9905a3c2-013e-4a3a-b59a-2e0a6b793fee | T007 | layered | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 5786 | 35975 | 12950 | 54719 | 0 | 54719 | 35953 | 0.1132735 | passed | passed / passed | 0 | [Summary](../../9905a3c2-013e-4a3a-b59a-2e0a6b793fee/summary.md) · [Patch](../../9905a3c2-013e-4a3a-b59a-2e0a6b793fee/changes.patch) |
| 9d156fa2-9e76-4814-bfaa-47eac2dcb51c | T015 | layered | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 2072 | 35172 | 8954 | 46206 | 0 | 46206 | 15954 | 0.0600692 | passed | passed / passed | 0 | [Summary](../../9d156fa2-9e76-4814-bfaa-47eac2dcb51c/summary.md) · [Patch](../../9d156fa2-9e76-4814-bfaa-47eac2dcb51c/changes.patch) |
| 33428d39-715c-4fba-87b8-46b2cc603ae0 | T015 | simple-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 1808 | 33807 | 7509 | 43132 | 0 | 43132 | 14486 | 0.051512699999999995 | passed | passed / passed | 0 | [Summary](../../33428d39-715c-4fba-87b8-46b2cc603ae0/summary.md) · [Patch](../../33428d39-715c-4fba-87b8-46b2cc603ae0/changes.patch) |
| 8ba5c8d9-fe2c-4358-ad0a-ef8afc1128bd | T007 | clean | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 6102 | 36479 | 13907 | 56496 | 0 | 56496 | 37296 | 0.1203119 | passed | passed / passed | 0 | [Summary](../../8ba5c8d9-fe2c-4358-ad0a-ef8afc1128bd/summary.md) · [Patch](../../8ba5c8d9-fe2c-4358-ad0a-ef8afc1128bd/changes.patch) |
| 8a128e7c-faf2-466b-83d9-91184310a23f | T007 | vertical-slice | claude-code/2.1.358 | claude-sonnet-5-6 | 2 | 8 | 8374 | 37014 | 16271 | 61667 | 0 | 61667 | 52305 | 0.15254140000000002 | passed | passed / passed | 0 | [Summary](../../8a128e7c-faf2-466b-83d9-91184310a23f/summary.md) · [Patch](../../8a128e7c-faf2-466b-83d9-91184310a23f/changes.patch) |
| 35b88bb5-9ce1-439e-bc1a-2af0994bb80a | T015 | hexagonal | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 3201 | 35874 | 10636 | 49719 | 0 | 49719 | 23222 | 0.0781574 | passed | passed / passed | 0 | [Summary](../../35b88bb5-9ce1-439e-bc1a-2af0994bb80a/summary.md) · [Patch](../../35b88bb5-9ce1-439e-bc1a-2af0994bb80a/changes.patch) |
| 20e28310-f45f-4bb5-858d-391512b42c36 | T015 | simple-monolith | claude-code/2.1.358 | claude-sonnet-5-6 | 3 | 8 | 2018 | 33797 | 7682 | 43505 | 0 | 43505 | 17023 | 0.054303699999999996 | passed | passed / passed | 0 | [Summary](../../20e28310-f45f-4bb5-858d-391512b42c36/summary.md) · [Patch](../../20e28310-f45f-4bb5-858d-391512b42c36/changes.patch) |
| 23888a79-252c-4040-aa0f-bfe73c933887 | T015 | clean | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 2503 | 35518 | 9521 | 47550 | 0 | 47550 | 19012 | 0.06668180000000001 | passed | passed / passed | 0 | [Summary](../../23888a79-252c-4040-aa0f-bfe73c933887/summary.md) · [Patch](../../23888a79-252c-4040-aa0f-bfe73c933887/changes.patch) |
| 5d67e42e-cd0e-48d9-b6ef-313983876cfc | T001 | layered | claude-code/2.1.358 | claude-sonnet-5-6 | 1 | 8 | 3626 | 35584 | 10339 | 49557 | 0 | 49557 | 25585 | 0.0811904 | passed | passed / passed | 0 | [Summary](../../5d67e42e-cd0e-48d9-b6ef-313983876cfc/summary.md) · [Patch](../../5d67e42e-cd0e-48d9-b6ef-313983876cfc/changes.patch) |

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
