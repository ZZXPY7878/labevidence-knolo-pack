---
name: lab-handover
description: Evidence-first handover for vocational and community makerspace digital deliverables. No machine-control instructions.
---
# Evidence-first digital lab handover

This original workflow is designed for a student handing CAD, spreadsheets, and explanatory artifacts to a reviewer. It deliberately addresses files and evidence, not operating physical equipment.

A passing download or export is not proof that a different application can edit a model.
For each artifact, record file type, relative path, byte size, SHA-256, producer tool/version, reader tool/version (if tested), validation performed, expected result, actual result, and outstanding checks.

Use these statuses consistently:
- VERIFIED: the named claim was directly tested and the evidence matched.
- REFERENCE_ONLY: a useful representation, but a required native feature, behavior, or precision remains unverified.
- NOT_TESTED: the named claim has not been exercised.
- MISMATCH: the actual result did not match the explicit expectation.

Never change NOT_TESTED into VERIFIED merely because the file opens. Never infer authorship from a filename. Do not send identity documents, credentials, licenses, or unrelated project files in a handover. Keep original files untouched, and produce a separate output artifact. For any reproducible check, retain the command, expected output, and actual output.

For a technical drawing, separately mark geometry validity, dimension accuracy, sheet view layout, editable feature history, and exact application compatibility. For a report, separately mark factual accuracy, source attribution, completeness and render quality.

Synthetic example: LAB-DEMO-17 received a neutral CAD file; the evidence demonstrates one solid on import but does not demonstrate editable native features. Therefore geometry is VERIFIED; native feature history is NOT_TESTED. The neutral file is REFERENCE_ONLY relative to a requirement for editable native features.

Chinese terms: 已验证 VERIFIED；仅供参考 REFERENCE_ONLY；未测试 NOT_TESTED；不一致 MISMATCH。
