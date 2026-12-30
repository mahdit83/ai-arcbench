# [Benchmark] batch | all-architectures | claude-code/claude-haiku-5-5 | 332ae88e-8322-427a-8ddf-82d39ef8888f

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
| 2a509acf-a5b8-4c6c-9f7a-689cdebe647f | T007 | modular-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 22 | 24327 | 256912 | 30434 | 311695 | 0 | 311695 | 100826 | 0.020821620000000002 | passed | passed / passed | 0 | [Summary](../../2a509acf-a5b8-4c6c-9f7a-689cdebe647f/summary.md) · [Patch](../../2a509acf-a5b8-4c6c-9f7a-689cdebe647f/changes.patch) |
| ab816718-f2fc-49e7-abff-882f7a02c9fc | T001 | layered | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 16 | 9575 | 107455 | 17402 | 134448 | 0 | 134448 | 43215 | 0.009344050000000001 | passed | passed / passed | 0 | [Summary](../../ab816718-f2fc-49e7-abff-882f7a02c9fc/summary.md) · [Patch](../../ab816718-f2fc-49e7-abff-882f7a02c9fc/changes.patch) |
| 6c61c016-b911-469e-a814-2d1e7a00afc8 | T001 | vertical-slice | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 14 | 10642 | 80985 | 14779 | 106420 | 0 | 106420 | 45576 | 0.00908805 | passed | passed / passed | 0 | [Summary](../../6c61c016-b911-469e-a814-2d1e7a00afc8/summary.md) · [Patch](../../6c61c016-b911-469e-a814-2d1e7a00afc8/changes.patch) |
| a2d734af-344b-4fea-9dd8-9f34ebc2c729 | T007 | clean | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 16 | 19335 | 141080 | 24315 | 184746 | 0 | 184746 | 77576 | 0.0159429 | passed | passed / passed | 0 | [Summary](../../a2d734af-344b-4fea-9dd8-9f34ebc2c729/summary.md) · [Patch](../../a2d734af-344b-4fea-9dd8-9f34ebc2c729/changes.patch) |
| e8136870-0009-414d-9857-23f51aaf856c | T001 | modular-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 16 | 9859 | 113779 | 19339 | 142993 | 0 | 142993 | 41191 | 0.00993669 | passed | passed / passed | 0 | [Summary](../../e8136870-0009-414d-9857-23f51aaf856c/summary.md) · [Patch](../../e8136870-0009-414d-9857-23f51aaf856c/changes.patch) |
| 2eaf6755-c398-4449-bd9e-af5deb9a64c9 | T015 | simple-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 12 | 5375 | 66285 | 11735 | 83407 | 0 | 83407 | 25049 | 0.00569855 | passed | passed / passed | 0 | [Summary](../../2eaf6755-c398-4449-bd9e-af5deb9a64c9/summary.md) · [Patch](../../2eaf6755-c398-4449-bd9e-af5deb9a64c9/changes.patch) |
| b95bd68f-4132-4446-bc90-31156e951102 | T001 | clean | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 14 | 11235 | 89825 | 17954 | 119028 | 0 | 119028 | 45894 | 0.010107950000000001 | passed | passed / passed | 0 | [Summary](../../b95bd68f-4132-4446-bc90-31156e951102/summary.md) · [Patch](../../b95bd68f-4132-4446-bc90-31156e951102/changes.patch) |
| ddb56ea9-50d3-41b7-975e-02268714d0a1 | T015 | clean | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 14 | 5544 | 79026 | 12999 | 97583 | 0 | 97583 | 25636 | 0.00616346 | passed | passed / passed | 0 | [Summary](../../ddb56ea9-50d3-41b7-975e-02268714d0a1/summary.md) · [Patch](../../ddb56ea9-50d3-41b7-975e-02268714d0a1/changes.patch) |
| 7fa97811-d097-4387-b408-bc4f2470b6df | T001 | layered | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 16 | 9996 | 108485 | 16782 | 135279 | 0 | 135279 | 43162 | 0.009440849999999999 | passed | passed / passed | 0 | [Summary](../../7fa97811-d097-4387-b408-bc4f2470b6df/summary.md) · [Patch](../../7fa97811-d097-4387-b408-bc4f2470b6df/changes.patch) |
| 0e1fb8ab-1bac-42fd-9ae5-c2f92b3a1e09 | T001 | simple-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 14 | 9704 | 93540 | 17020 | 120278 | 0 | 120278 | 41756 | 0.0091928 | passed | passed / passed | 0 | [Summary](../../0e1fb8ab-1bac-42fd-9ae5-c2f92b3a1e09/summary.md) · [Patch](../../0e1fb8ab-1bac-42fd-9ae5-c2f92b3a1e09/changes.patch) |
| 03d179cc-4728-4fef-a264-e50b1a044c58 | T001 | modular-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 14 | 8180 | 91899 | 18152 | 118245 | 0 | 118245 | 34592 | 0.008640789999999999 | passed | passed / passed | 0 | [Summary](../../03d179cc-4728-4fef-a264-e50b1a044c58/summary.md) · [Patch](../../03d179cc-4728-4fef-a264-e50b1a044c58/changes.patch) |
| d51e93ce-7d42-4808-be33-2420254560e2 | T015 | layered | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 10 | 4641 | 47218 | 9667 | 61536 | 0 | 61536 | 21227 | 0.00472708 | passed | passed / passed | 0 | [Summary](../../d51e93ce-7d42-4808-be33-2420254560e2/summary.md) · [Patch](../../d51e93ce-7d42-4808-be33-2420254560e2/changes.patch) |
| d6eb34f6-719a-4c03-bcf5-d7315a96c23b | T007 | modular-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 10 | 26524 | 75406 | 32270 | 134210 | 0 | 134210 | 105290 | 0.02047106 | passed | passed / passed | 0 | [Summary](../../d6eb34f6-719a-4c03-bcf5-d7315a96c23b/summary.md) · [Patch](../../d6eb34f6-719a-4c03-bcf5-d7315a96c23b/changes.patch) |
| d45382d1-0645-40a6-a585-07f5fe2afe45 | T001 | vertical-slice | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 16 | 10960 | 112077 | 19429 | 142482 | 0 | 142482 | 46367 | 0.010488170000000002 | passed | passed / passed | 0 | [Summary](../../d45382d1-0645-40a6-a585-07f5fe2afe45/summary.md) · [Patch](../../d45382d1-0645-40a6-a585-07f5fe2afe45/changes.patch) |
| 4e2381b8-a5a5-4029-b3e7-89ad1767c442 | T015 | hexagonal | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 14 | 5862 | 82334 | 12664 | 100874 | 0 | 100874 | 26980 | 0.0062885400000000004 | passed | passed / passed | 0 | [Summary](../../4e2381b8-a5a5-4029-b3e7-89ad1767c442/summary.md) · [Patch](../../4e2381b8-a5a5-4029-b3e7-89ad1767c442/changes.patch) |
| fc8bd9bc-2ec0-4f42-b395-ab49cc9d5ebd | T001 | hexagonal | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 14 | 9500 | 89522 | 15044 | 114080 | 0 | 114080 | 39774 | 0.00865542 | passed | passed / passed | 0 | [Summary](../../fc8bd9bc-2ec0-4f42-b395-ab49cc9d5ebd/summary.md) · [Patch](../../fc8bd9bc-2ec0-4f42-b395-ab49cc9d5ebd/changes.patch) |
| 94d236cb-5892-4a83-af23-6673bafc05ff | T015 | modular-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 14 | 3788 | 72659 | 9232 | 85693 | 0 | 85693 | 19787 | 0.00446839 | passed | passed / passed | 0 | [Summary](../../94d236cb-5892-4a83-af23-6673bafc05ff/summary.md) · [Patch](../../94d236cb-5892-4a83-af23-6673bafc05ff/changes.patch) |
| 537e5ab2-bb72-45fb-bae0-b39fff0914a8 | T015 | layered | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 16 | 5069 | 92264 | 11703 | 109052 | 0 | 109052 | 25079 | 0.00579934 | passed | passed / passed | 0 | [Summary](../../537e5ab2-bb72-45fb-bae0-b39fff0914a8/summary.md) · [Patch](../../537e5ab2-bb72-45fb-bae0-b39fff0914a8/changes.patch) |
| 1a9be8e4-219b-4dd1-a158-0f9483be914d | T015 | modular-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 16 | 4647 | 92902 | 11893 | 109458 | 0 | 109458 | 23982 | 0.005632720000000001 | passed | passed / passed | 0 | [Summary](../../1a9be8e4-219b-4dd1-a158-0f9483be914d/summary.md) · [Patch](../../1a9be8e4-219b-4dd1-a158-0f9483be914d/changes.patch) |
| 83f1c89d-2b27-479c-be38-691efbeb97bc | T001 | layered | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 18 | 10175 | 133723 | 19567 | 163483 | 0 | 163483 | 44015 | 0.01033993 | passed | passed / passed | 0 | [Summary](../../83f1c89d-2b27-479c-be38-691efbeb97bc/summary.md) · [Patch](../../83f1c89d-2b27-479c-be38-691efbeb97bc/changes.patch) |
| 2c5a0690-ab5c-41aa-a32a-844b6774d22f | T015 | vertical-slice | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 14 | 4562 | 72978 | 10299 | 87853 | 0 | 87853 | 22705 | 0.00507198 | passed | passed / passed | 0 | [Summary](../../2c5a0690-ab5c-41aa-a32a-844b6774d22f/summary.md) · [Patch](../../2c5a0690-ab5c-41aa-a32a-844b6774d22f/changes.patch) |
| 7d02ac9d-5ff8-4557-b994-d3c068160b34 | T015 | clean | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 12 | 6040 | 63545 | 12554 | 82151 | 0 | 82151 | 27160 | 0.00616745 | passed | passed / passed | 0 | [Summary](../../7d02ac9d-5ff8-4557-b994-d3c068160b34/summary.md) · [Patch](../../7d02ac9d-5ff8-4557-b994-d3c068160b34/changes.patch) |
| 9c62d389-4dd6-4760-a8b5-5cfb8660f578 | T007 | vertical-slice | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 24 | 22121 | 287817 | 28090 | 338052 | 0 | 338052 | 93432 | 0.019559069999999998 | passed | passed / passed | 0 | [Summary](../../9c62d389-4dd6-4760-a8b5-5cfb8660f578/summary.md) · [Patch](../../9c62d389-4dd6-4760-a8b5-5cfb8660f578/changes.patch) |
| 35a3460b-1494-4700-9392-e34c405b7889 | T007 | hexagonal | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 20 | 20684 | 195942 | 28469 | 245115 | 0 | 245115 | 81767 | 0.017997219999999998 | passed | passed / passed | 0 | [Summary](../../35a3460b-1494-4700-9392-e34c405b7889/summary.md) · [Patch](../../35a3460b-1494-4700-9392-e34c405b7889/changes.patch) |
| 8e423f60-ab79-4515-afba-83b09435adf0 | T007 | clean | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 18 | 23714 | 181443 | 31489 | 236664 | 0 | 236664 | 95487 | 0.01997103 | passed | passed / passed | 0 | [Summary](../../8e423f60-ab79-4515-afba-83b09435adf0/summary.md) · [Patch](../../8e423f60-ab79-4515-afba-83b09435adf0/changes.patch) |
| 4222d0a7-34aa-4e2c-a610-f36ad7ced585 | T015 | simple-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 14 | 5616 | 76295 | 11087 | 93012 | 0 | 93012 | 28112 | 0.00578975 | passed | passed / passed | 0 | [Summary](../../4222d0a7-34aa-4e2c-a610-f36ad7ced585/summary.md) · [Patch](../../4222d0a7-34aa-4e2c-a610-f36ad7ced585/changes.patch) |
| b6ef7fc8-9245-4565-936d-780f62a86cde | T015 | vertical-slice | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 14 | 5426 | 77687 | 12878 | 96005 | 0 | 96005 | 26356 | 0.00606687 | passed | passed / passed | 0 | [Summary](../../b6ef7fc8-9245-4565-936d-780f62a86cde/summary.md) · [Patch](../../b6ef7fc8-9245-4565-936d-780f62a86cde/changes.patch) |
| 4f173562-7185-4a18-bd5d-3b97fa34b184 | T015 | layered | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 14 | 4284 | 79556 | 10923 | 94777 | 0 | 94777 | 22047 | 0.00512356 | passed | passed / passed | 0 | [Summary](../../4f173562-7185-4a18-bd5d-3b97fa34b184/summary.md) · [Patch](../../4f173562-7185-4a18-bd5d-3b97fa34b184/changes.patch) |
| 13cf9130-281b-4012-9574-d39875015fad | T001 | simple-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 10 | 9175 | 51836 | 13780 | 74801 | 0 | 74801 | 36953 | 0.00786286 | passed | passed / passed | 0 | [Summary](../../13cf9130-281b-4012-9574-d39875015fad/summary.md) · [Patch](../../13cf9130-281b-4012-9574-d39875015fad/changes.patch) |
| 0077353c-fe2a-4f8b-bb69-52286ab412fd | T007 | layered | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 14 | 15181 | 107405 | 20519 | 143119 | 0 | 143119 | 59950 | 0.01276975 | passed | passed / passed | 0 | [Summary](../../0077353c-fe2a-4f8b-bb69-52286ab412fd/summary.md) · [Patch](../../0077353c-fe2a-4f8b-bb69-52286ab412fd/changes.patch) |
| bda90fa9-e401-4541-aa02-0d89738aa454 | T007 | clean | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 16 | 26368 | 149910 | 30919 | 207213 | 0 | 207213 | 105338 | 0.020868499999999998 | passed | passed / passed | 0 | [Summary](../../bda90fa9-e401-4541-aa02-0d89738aa454/summary.md) · [Patch](../../bda90fa9-e401-4541-aa02-0d89738aa454/changes.patch) |
| 4769fa65-886b-4a95-a6f1-6de9358a9f95 | T015 | hexagonal | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 16 | 5805 | 97813 | 12744 | 116378 | 0 | 116378 | 27598 | 0.006431029999999999 | passed | passed / passed | 0 | [Summary](../../4769fa65-886b-4a95-a6f1-6de9358a9f95/summary.md) · [Patch](../../4769fa65-886b-4a95-a6f1-6de9358a9f95/changes.patch) |
| 4a1d583c-0965-48f7-bafa-cbcb5a20bbfe | T015 | simple-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 12 | 5451 | 64884 | 11505 | 81852 | 0 | 81852 | 25479 | 0.00567654 | passed | passed / passed | 0 | [Summary](../../4a1d583c-0965-48f7-bafa-cbcb5a20bbfe/summary.md) · [Patch](../../4a1d583c-0965-48f7-bafa-cbcb5a20bbfe/changes.patch) |
| 0b2a4d9e-dd80-4b37-84d4-adc621d5ffea | T001 | modular-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 12 | 9621 | 69214 | 15619 | 94466 | 0 | 94466 | 39966 | 0.00862764 | passed | passed / passed | 0 | [Summary](../../0b2a4d9e-dd80-4b37-84d4-adc621d5ffea/summary.md) · [Patch](../../0b2a4d9e-dd80-4b37-84d4-adc621d5ffea/changes.patch) |
| 649f3092-b80e-400a-9c8a-2b74f8fc1e47 | T001 | clean | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 14 | 8892 | 81420 | 15295 | 105621 | 0 | 105621 | 38125 | 0.008320600000000001 | passed | passed / passed | 0 | [Summary](../../649f3092-b80e-400a-9c8a-2b74f8fc1e47/summary.md) · [Patch](../../649f3092-b80e-400a-9c8a-2b74f8fc1e47/changes.patch) |
| 5b9cf3f6-cdef-4404-a828-7eccaf740e15 | T007 | vertical-slice | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 22 | 24837 | 268906 | 29991 | 323756 | 0 | 323756 | 103856 | 0.02110796 | passed | passed / passed | 0 | [Summary](../../5b9cf3f6-cdef-4404-a828-7eccaf740e15/summary.md) · [Patch](../../5b9cf3f6-cdef-4404-a828-7eccaf740e15/changes.patch) |
| b58fc306-d1a1-4297-af35-c3a70c2d83f7 | T015 | clean | claude-code/2.1.358 | claude-haiku-5-5 | 3 | 12 | 5995 | 61510 | 11550 | 79067 | 0 | 79067 | 26315 | 0.0059238 | passed | passed / passed | 0 | [Summary](../../b58fc306-d1a1-4297-af35-c3a70c2d83f7/summary.md) · [Patch](../../b58fc306-d1a1-4297-af35-c3a70c2d83f7/changes.patch) |
| d57f36a7-d279-4dbd-b63a-e1bea9849144 | T015 | vertical-slice | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 14 | 5402 | 73026 | 11096 | 89538 | 0 | 89538 | 25351 | 0.00565186 | passed | passed / passed | 0 | [Summary](../../d57f36a7-d279-4dbd-b63a-e1bea9849144/summary.md) · [Patch](../../d57f36a7-d279-4dbd-b63a-e1bea9849144/changes.patch) |
| d080bae9-b2b1-471c-aa31-39d484e928a6 | T007 | simple-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 10 | 16650 | 58065 | 21214 | 95939 | 0 | 95939 | 66098 | 0.01314945 | passed | passed / passed | 0 | [Summary](../../d080bae9-b2b1-471c-aa31-39d484e928a6/summary.md) · [Patch](../../d080bae9-b2b1-471c-aa31-39d484e928a6/changes.patch) |
| db474bba-3f27-4780-9900-1b2684fabd45 | T015 | hexagonal | claude-code/2.1.358 | claude-haiku-5-5 | 2 | 18 | 6369 | 116688 | 13302 | 136377 | 0 | 136377 | 29382 | 0.00701358 | passed | passed / passed | 0 | [Summary](../../db474bba-3f27-4780-9900-1b2684fabd45/summary.md) · [Patch](../../db474bba-3f27-4780-9900-1b2684fabd45/changes.patch) |
| 5d2246af-82d5-45d2-9184-0637563d3649 | T001 | vertical-slice | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 18 | 9171 | 121508 | 16744 | 147441 | 0 | 147441 | 38500 | 0.009151180000000002 | passed | passed / passed | 0 | [Summary](../../5d2246af-82d5-45d2-9184-0637563d3649/summary.md) · [Patch](../../5d2246af-82d5-45d2-9184-0637563d3649/changes.patch) |
| 2aa10320-1fb3-4d94-97b8-0659716a82f4 | T007 | modular-monolith | claude-code/2.1.358 | claude-haiku-5-5 | 1 | 18 | 18145 | 160983 | 26434 | 205580 | 0 | 205580 | 74078 | 0.01597093 | passed | passed / passed | 0 | [Summary](../../2aa10320-1fb3-4d94-97b8-0659716a82f4/summary.md) · [Patch](../../2aa10320-1fb3-4d94-97b8-0659716a82f4/changes.patch) |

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
