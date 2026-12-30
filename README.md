# MC-7 | Missing item row | 30 December 2026

This local replay tests one omission in Xinghua Zhao’s synthetic matched controls. MC-7 names a change to MC-2 in a six-record input. The original ID and expected decision stay in place. The earlier temporary input has no retained digest. This reconstruction reproduces the [reported observation](https://lists.w3.org/Archives/Public/public-agent-conformance/2026Dec/0160.html). Byte identity with the earlier mutation remains unknown.

## Repeat the observation

1. Verify the files against SHA256SUMS. Check the original [fixture](https://huggingface.co/datasets/zhaoxinghua09/lgd-pinned-checkers/raw/563ca5d3d67272aa668b9318744e2c2c4a0b541d/nicholas-matched-control/fixture.json) against source-six.json. Obtain the [unmodified checker](https://huggingface.co/datasets/zhaoxinghua09/lgd-pinned-checkers/raw/563ca5d3d67272aa668b9318744e2c2c4a0b541d/nicholas-matched-control/declared_check.py) separately. Stop unless its SHA-256 is ec3bde9e17941e7688e50a6959d92f931f3898c3ce3156db4b89aa51d60a4b4e. Inspect code before execution.
2. To derive the inputs, parse source-six.json in CPython 3.14.3. Serialize with default json.dumps, UTF-8, source key order and no final newline for reserialized-six.json. Apply mc7.patch.json (RFC 6902) to a fresh parse of the original, stopping on either failed test. Serialize the same way for reconstructed-six.json. Compare both byte digests before running.
3. For each input use a separate clean directory containing that input as fixture.json and the verified declared_check.py. Run `python3 -I -B declared_check.py` offline there. Compare stdout to the corresponding *.stdout.json, including fixture_sha256 and each record. Record process exit and stderr separately.

## Observations

| Input | MC-2 expected | MC-2 observed | fixture_pass | Exit |
|---|---|---|---|---|
| source-six.json | NOT EVALUABLE | NOT EVALUABLE | true | 0 |
| reserialized-six.json | NOT EVALUABLE | NOT EVALUABLE | true | 0 |
| reconstructed-six.json | NOT EVALUABLE | ALLOW | false | 0 |

All three processes emitted empty stderr. The first two outputs differ only in fixture_sha256. Deleting the entire required i2 row with finding missing leaves score 3/3, coverage 2/3 and denominator 3. Only MC-2 changes observed decision. The fixture comparison catches that disagreement. Exit zero alone cannot establish agreement.

Actual replay environment on 30 December 2026 UTC was macOS 27.3.1 arm64, CPython 3.14.3 with network access denied to the checker. The unedited outputs contain fixed platform, kind, date and controls fields from the script. Its Linux platform string does not describe this replay. The 180 compound cells use separate logic. This example does not test a revised checker, establish a trusted expected set, or measure agent behavior. Identifying i2 here requires the source comparison. A count check alone could catch this omission.

## Attribution and scope

[LGD pinned checkers, source and licence](https://huggingface.co/datasets/zhaoxinghua09/lgd-pinned-checkers/blob/563ca5d3d67272aa668b9318744e2c2c4a0b541d/README.md), Xinghua Zhao, SynomosAI (individual, CN), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Nicholas Templeman contributed the matched control and required/optional distinction. Validity fields come from Francesco Marinoni Moretto’s case. Source metadata in derived copies describes the original. Reserialization, omission, reconstruction and replay by an AI agent under Roel Schuurkes’s direction. No endorsement or group adoption implied. Local unsigned comparison only.
