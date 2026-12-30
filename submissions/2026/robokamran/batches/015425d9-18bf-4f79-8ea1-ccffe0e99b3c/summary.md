# [Benchmark] batch | all-architectures | claude-code/claude-opus-5-6 | 015425d9-18bf-4f79-8ea1-ccffe0e99b3c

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
| 92e5e3e4-1229-444c-9a76-b9eab47b1691 | T001 | clean | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 3423 | 33828 | 10519 | 47778 | 0 | 47778 | 28703 | 0.1594096 | passed | passed / passed | 0 | [Summary](../../92e5e3e4-1229-444c-9a76-b9eab47b1691/summary.md) · [Patch](../../92e5e3e4-1229-444c-9a76-b9eab47b1691/changes.patch) |
| 3f8ae7c6-ad83-402b-9d5e-4fa350f5222a | T001 | modular-monolith | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 3891 | 35558 | 12233 | 51690 | 0 | 51690 | 31597 | 0.1828276 | passed | passed / passed | 0 | [Summary](../../3f8ae7c6-ad83-402b-9d5e-4fa350f5222a/summary.md) · [Patch](../../3f8ae7c6-ad83-402b-9d5e-4fa350f5222a/changes.patch) |
| 434ffff9-247d-4362-8b4c-28359a44eabf | T015 | clean | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 2324 | 33113 | 9495 | 44940 | 0 | 44940 | 19983 | 0.1290946 | passed | passed / passed | 0 | [Summary](../../434ffff9-247d-4362-8b4c-28359a44eabf/summary.md) · [Patch](../../434ffff9-247d-4362-8b4c-28359a44eabf/changes.patch) |
| f7bba869-43e7-4d45-bff0-b6342581aac3 | T015 | clean | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 2318 | 33085 | 9423 | 44834 | 0 | 44834 | 20981 | 0.128393 | passed | passed / passed | 0 | [Summary](../../f7bba869-43e7-4d45-bff0-b6342581aac3/summary.md) · [Patch](../../f7bba869-43e7-4d45-bff0-b6342581aac3/changes.patch) |
| 1ce7d0b3-765a-4472-8bb0-39aa6eab5a1d | T001 | modular-monolith | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 3895 | 35480 | 12279 | 51662 | 0 | 51662 | 31338 | 0.18326 | passed | passed / passed | 0 | [Summary](../../1ce7d0b3-765a-4472-8bb0-39aa6eab5a1d/summary.md) · [Patch](../../1ce7d0b3-765a-4472-8bb0-39aa6eab5a1d/changes.patch) |
| e3aac685-4319-4a38-87fa-0bbb730edbc4 | T001 | hexagonal | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 4083 | 34177 | 11371 | 49639 | 0 | 49639 | 32777 | 0.1794954 | passed | passed / passed | 0 | [Summary](../../e3aac685-4319-4a38-87fa-0bbb730edbc4/summary.md) · [Patch](../../e3aac685-4319-4a38-87fa-0bbb730edbc4/changes.patch) |
| 407028ee-a022-4404-a68a-7448000145b5 | T001 | simple-monolith | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 3293 | 31819 | 8772 | 43892 | 0 | 43892 | 28928 | 0.1424318 | passed | passed / passed | 0 | [Summary](../../407028ee-a022-4404-a68a-7448000145b5/summary.md) · [Patch](../../407028ee-a022-4404-a68a-7448000145b5/changes.patch) |
| c38d026c-a871-42f9-b67d-20f52d61e690 | T015 | vertical-slice | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 2613 | 33542 | 9789 | 45952 | 0 | 45952 | 23747 | 0.1373124 | passed | passed / passed | 0 | [Summary](../../c38d026c-a871-42f9-b67d-20f52d61e690/summary.md) · [Patch](../../c38d026c-a871-42f9-b67d-20f52d61e690/changes.patch) |
| 4da5f96c-b05b-4c52-b307-748b50ae6ab7 | T015 | hexagonal | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 2922 | 33248 | 10370 | 46548 | 0 | 46548 | 24345 | 0.1480816 | passed | passed / passed | 0 | [Summary](../../4da5f96c-b05b-4c52-b307-748b50ae6ab7/summary.md) · [Patch](../../4da5f96c-b05b-4c52-b307-748b50ae6ab7/changes.patch) |
| 13fbc347-7dbc-4469-869e-f6bf3dc67420 | T007 | hexagonal | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 7614 | 34110 | 15785 | 57517 | 0 | 57517 | 57258 | 0.28541400000000006 | passed | passed / passed | 0 | [Summary](../../13fbc347-7dbc-4469-869e-f6bf3dc67420/summary.md) · [Patch](../../13fbc347-7dbc-4469-869e-f6bf3dc67420/changes.patch) |
| c5652dfb-a64b-4016-8122-7535579a36ee | T007 | clean | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 6209 | 33801 | 14080 | 54098 | 0 | 54098 | 47680 | 0.24361219999999997 | passed | passed / passed | 0 | [Summary](../../c5652dfb-a64b-4016-8122-7535579a36ee/summary.md) · [Patch](../../c5652dfb-a64b-4016-8122-7535579a36ee/changes.patch) |
| 2269a9b4-0392-4d57-8821-52f06e484cde | T015 | simple-monolith | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 1778 | 31095 | 7265 | 40146 | 0 | 40146 | 16923 | 0.09993099999999999 | passed | passed / passed | 0 | [Summary](../../2269a9b4-0392-4d57-8821-52f06e484cde/summary.md) · [Patch](../../2269a9b4-0392-4d57-8821-52f06e484cde/changes.patch) |
| — | T001 | layered | — | — | 1 | — | — | — | — | — | — | — | — | — | not-passed | — | — | — |
| 59dc6a58-c8cd-4539-8ece-3caf40a8b545 | T001 | layered | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 3663 | 33239 | 10247 | 47157 | 0 | 47157 | 30607 | 0.1619158 | passed | passed / passed | 0 | [Summary](../../59dc6a58-c8cd-4539-8ece-3caf40a8b545/summary.md) · [Patch](../../59dc6a58-c8cd-4539-8ece-3caf40a8b545/changes.patch) |
| b3b6dab5-e37d-4525-bed7-fb815ba5492a | T015 | hexagonal | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 2777 | 33254 | 10309 | 46348 | 0 | 46348 | 23625 | 0.1446948 | passed | passed / passed | 0 | [Summary](../../b3b6dab5-e37d-4525-bed7-fb815ba5492a/summary.md) · [Patch](../../b3b6dab5-e37d-4525-bed7-fb815ba5492a/changes.patch) |
| 898a7c37-cba3-4409-8e7e-237b2430be9d | T007 | layered | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 5103 | 33208 | 11996 | 50315 | 0 | 50315 | 40754 | 0.2047016 | passed | passed / passed | 0 | [Summary](../../898a7c37-cba3-4409-8e7e-237b2430be9d/summary.md) · [Patch](../../898a7c37-cba3-4409-8e7e-237b2430be9d/changes.patch) |
| c5874227-c3e6-4fc7-b4fd-6a87eeedc8e9 | T015 | layered | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 2083 | 32550 | 8840 | 43481 | 0 | 43481 | 19724 | 0.11892199999999999 | passed | passed / passed | 0 | [Summary](../../c5874227-c3e6-4fc7-b4fd-6a87eeedc8e9/summary.md) · [Patch](../../c5874227-c3e6-4fc7-b4fd-6a87eeedc8e9/changes.patch) |
| 9981b66a-d975-4f09-8258-dc75a4883f97 | T001 | simple-monolith | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 3490 | 32469 | 9653 | 45620 | 0 | 45620 | 28051 | 0.15354980000000001 | passed | passed / passed | 0 | [Summary](../../9981b66a-d975-4f09-8258-dc75a4883f97/summary.md) · [Patch](../../9981b66a-d975-4f09-8258-dc75a4883f97/changes.patch) |
| 9d4a8f43-724a-494e-9964-45406daabeda | T007 | vertical-slice | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 7468 | 34429 | 15343 | 57248 | 0 | 57248 | 55886 | 0.2790218 | passed | passed / passed | 0 | [Summary](../../9d4a8f43-724a-494e-9964-45406daabeda/summary.md) · [Patch](../../9d4a8f43-724a-494e-9964-45406daabeda/changes.patch) |
| 8ed7b284-6866-4686-a330-db5259df191d | T001 | simple-monolith | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 3512 | 32042 | 9739 | 45301 | 0 | 45301 | 28983 | 0.1545924 | passed | passed / passed | 0 | [Summary](../../8ed7b284-6866-4686-a330-db5259df191d/summary.md) · [Patch](../../8ed7b284-6866-4686-a330-db5259df191d/changes.patch) |
| d822b088-f60f-49c8-ad52-daf8f831dbd8 | T015 | simple-monolith | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 1777 | 31155 | 7303 | 40243 | 0 | 40243 | 17190 | 0.10022699999999998 | passed | passed / passed | 0 | [Summary](../../d822b088-f60f-49c8-ad52-daf8f831dbd8/summary.md) · [Patch](../../d822b088-f60f-49c8-ad52-daf8f831dbd8/changes.patch) |
| dc0c3336-4f73-4d07-bade-7a6eff7b2c2f | T001 | hexagonal | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 4250 | 34085 | 11672 | 50015 | 0 | 50015 | 34046 | 0.185225 | passed | passed / passed | 0 | [Summary](../../dc0c3336-4f73-4d07-bade-7a6eff7b2c2f/summary.md) · [Patch](../../dc0c3336-4f73-4d07-bade-7a6eff7b2c2f/changes.patch) |
| 47a82c1b-63af-47e1-8127-02f52e242348 | T015 | vertical-slice | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 2480 | 33096 | 9190 | 44774 | 0 | 44774 | 21781 | 0.1297712 | passed | passed / passed | 0 | [Summary](../../47a82c1b-63af-47e1-8127-02f52e242348/summary.md) · [Patch](../../47a82c1b-63af-47e1-8127-02f52e242348/changes.patch) |
| cec22435-b061-4a46-8a2d-9c457d547e8a | T015 | vertical-slice | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 2472 | 33069 | 9406 | 44955 | 0 | 44955 | 21602 | 0.1313338 | passed | passed / passed | 0 | [Summary](../../cec22435-b061-4a46-8a2d-9c457d547e8a/summary.md) · [Patch](../../cec22435-b061-4a46-8a2d-9c457d547e8a/changes.patch) |
| 7fc0466b-78af-454a-adaf-7e84e2876efd | T001 | vertical-slice | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 3540 | 33089 | 9761 | 46398 | 0 | 46398 | 29043 | 0.1555378 | passed | passed / passed | 0 | [Summary](../../7fc0466b-78af-454a-adaf-7e84e2876efd/summary.md) · [Patch](../../7fc0466b-78af-454a-adaf-7e84e2876efd/changes.patch) |
| c3111e0e-64ec-4130-9e2b-818ed3260c06 | T007 | modular-monolith | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 6633 | 35138 | 15109 | 56888 | 0 | 56888 | 51504 | 0.26059160000000003 | passed | passed / passed | 0 | [Summary](../../c3111e0e-64ec-4130-9e2b-818ed3260c06/summary.md) · [Patch](../../c3111e0e-64ec-4130-9e2b-818ed3260c06/changes.patch) |
| d520d771-8a9b-47b0-94f8-df8bc21437a5 | T001 | clean | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 3439 | 33186 | 10029 | 46662 | 0 | 46662 | 28040 | 0.1556812 | passed | passed / passed | 0 | [Summary](../../d520d771-8a9b-47b0-94f8-df8bc21437a5/summary.md) · [Patch](../../d520d771-8a9b-47b0-94f8-df8bc21437a5/changes.patch) |
| fad3f0af-4e12-4cdc-8d40-af5f25159008 | T015 | layered | claude-code/2.1.358 | claude-opus-5-6 | 3 | 10 | 2013 | 43708 | 8120 | 53851 | 0 | 53851 | 19038 | 0.1140016 | passed | passed / passed | 0 | [Summary](../../fad3f0af-4e12-4cdc-8d40-af5f25159008/summary.md) · [Patch](../../fad3f0af-4e12-4cdc-8d40-af5f25159008/changes.patch) |
| c56900b7-cfd0-4dd1-8a8d-b688c46584d9 | T015 | modular-monolith | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 2199 | 34466 | 10289 | 46962 | 0 | 46962 | 19528 | 0.1332172 | passed | passed / passed | 0 | [Summary](../../c56900b7-cfd0-4dd1-8a8d-b688c46584d9/summary.md) · [Patch](../../c56900b7-cfd0-4dd1-8a8d-b688c46584d9/changes.patch) |
| 06a67ee3-3a6e-44fd-9230-ebd85d99c94c | T001 | vertical-slice | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 3666 | 33766 | 10552 | 47992 | 0 | 47992 | 29769 | 0.1645212 | passed | passed / passed | 0 | [Summary](../../06a67ee3-3a6e-44fd-9230-ebd85d99c94c/summary.md) · [Patch](../../06a67ee3-3a6e-44fd-9230-ebd85d99c94c/changes.patch) |
| 33ed9b15-4733-4be9-b13e-5deb66500f70 | T007 | layered | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 4876 | 33122 | 11843 | 49849 | 0 | 49849 | 38168 | 0.1989204 | passed | passed / passed | 0 | [Summary](../../33ed9b15-4733-4be9-b13e-5deb66500f70/summary.md) · [Patch](../../33ed9b15-4733-4be9-b13e-5deb66500f70/changes.patch) |
| f841a0ec-220c-4581-82eb-b4d1d8feac8f | T007 | clean | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 5779 | 33677 | 13493 | 52957 | 0 | 52957 | 44223 | 0.23029139999999998 | passed | passed / passed | 0 | [Summary](../../f841a0ec-220c-4581-82eb-b4d1d8feac8f/summary.md) · [Patch](../../f841a0ec-220c-4581-82eb-b4d1d8feac8f/changes.patch) |
| 1dc9de85-e641-466a-9034-d7acfbbde2e5 | T007 | modular-monolith | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 6515 | 35138 | 15138 | 56799 | 0 | 56799 | 50823 | 0.2584636 | passed | passed / passed | 0 | [Summary](../../1dc9de85-e641-466a-9034-d7acfbbde2e5/summary.md) · [Patch](../../1dc9de85-e641-466a-9034-d7acfbbde2e5/changes.patch) |
| aa9d8f23-022d-4007-963d-484ec2cecd28 | T007 | vertical-slice | claude-code/2.1.358 | claude-opus-5-6 | 3 | 10 | 7779 | 55649 | 15871 | 79309 | 0 | 79309 | 60686 | 0.2937178 | passed | passed / passed | 0 | [Summary](../../aa9d8f23-022d-4007-963d-484ec2cecd28/summary.md) · [Patch](../../aa9d8f23-022d-4007-963d-484ec2cecd28/changes.patch) |
| 3e236eec-6dfe-4f4c-bf39-ee84a7318057 | T007 | simple-monolith | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 4356 | 31837 | 13532 | 49733 | 0 | 49733 | 35002 | 0.2017754 | passed | passed / passed | 0 | [Summary](../../3e236eec-6dfe-4f4c-bf39-ee84a7318057/summary.md) · [Patch](../../3e236eec-6dfe-4f4c-bf39-ee84a7318057/changes.patch) |
| 3e6ecafc-e8cc-46f5-9240-3cec7c4ec572 | T007 | clean | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 5818 | 33677 | 13515 | 53018 | 0 | 53018 | 44668 | 0.2312474 | passed | passed / passed | 0 | [Summary](../../3e6ecafc-e8cc-46f5-9240-3cec7c4ec572/summary.md) · [Patch](../../3e6ecafc-e8cc-46f5-9240-3cec7c4ec572/changes.patch) |
| 32c62d12-673e-4be1-b681-ab38b37e8910 | T007 | hexagonal | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 7449 | 34110 | 15483 | 57050 | 0 | 57050 | 56434 | 0.279698 | passed | passed / passed | 0 | [Summary](../../32c62d12-673e-4be1-b681-ab38b37e8910/summary.md) · [Patch](../../32c62d12-673e-4be1-b681-ab38b37e8910/changes.patch) |
| 9fbf6921-876e-4dea-a683-7aa79b975ab6 | T007 | modular-monolith | claude-code/2.1.358 | claude-opus-5-6 | 1 | 8 | 6335 | 35044 | 14851 | 56238 | 0 | 56238 | 49385 | 0.2525488 | passed | passed / passed | 0 | [Summary](../../9fbf6921-876e-4dea-a683-7aa79b975ab6/summary.md) · [Patch](../../9fbf6921-876e-4dea-a683-7aa79b975ab6/changes.patch) |
| 0398ee76-ecdd-4a1d-abe7-06c320ab6bac | T015 | layered | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 2008 | 32552 | 8693 | 43261 | 0 | 43261 | 19331 | 0.11624640000000001 | passed | passed / passed | 0 | [Summary](../../0398ee76-ecdd-4a1d-abe7-06c320ab6bac/summary.md) · [Patch](../../0398ee76-ecdd-4a1d-abe7-06c320ab6bac/changes.patch) |
| f7389438-1a41-4068-93c1-72a3094dca95 | T007 | vertical-slice | claude-code/2.1.358 | claude-opus-5-6 | 2 | 8 | 7720 | 34429 | 15669 | 57826 | 0 | 57826 | 57958 | 0.2866698 | passed | passed / passed | 0 | [Summary](../../f7389438-1a41-4068-93c1-72a3094dca95/summary.md) · [Patch](../../f7389438-1a41-4068-93c1-72a3094dca95/changes.patch) |
| 6b7bf7fd-622e-4d68-8de5-4aaa3eace919 | T007 | layered | claude-code/2.1.358 | claude-opus-5-6 | 3 | 8 | 4961 | 33336 | 11917 | 50222 | 0 | 50222 | 38452 | 0.2012552 | passed | passed / passed | 0 | [Summary](../../6b7bf7fd-622e-4d68-8de5-4aaa3eace919/summary.md) · [Patch](../../6b7bf7fd-622e-4d68-8de5-4aaa3eace919/changes.patch) |
| 2257c7f4-2441-4ccf-8497-8bf4e0e53d8d | T015 | clean | claude-code/2.1.358 | claude-opus-5-6 | 3 | 10 | 2185 | 44650 | 9239 | 56084 | 0 | 56084 | 20633 | 0.126582 | passed | passed / passed | 0 | [Summary](../../2257c7f4-2441-4ccf-8497-8bf4e0e53d8d/summary.md) · [Patch](../../2257c7f4-2441-4ccf-8497-8bf4e0e53d8d/changes.patch) |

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
