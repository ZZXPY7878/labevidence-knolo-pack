# LabEvidence — a pinned vocational lab handover knowledge pack

**Knolo Open-Source Challenge #294, Lane 3.** A small, redistributable English/Chinese-aware evidence-first handover workflow for AI agents helping with digital CAD coursework, spreadsheet checking, and makerspace documentation.

A common failure mode is an assistant calling a neutral CAD export a verified native editable model, or calling synthetic partial payments actual money collected. LabEvidence gives a reviewer compact, explicit claim states and a reproducible synthetic check. It does not control machines or physical equipment.

Contents:
- Four original skills: handover, CAD review, tabular review and the fictional LAB-DEMO-17 record.
- Synthetic ledger CSV plus independent arithmetic and changed-input check.
- A shareable pinned V5 pack, policy, redacted portable receipt and proof JSON.
- A cross-platform Node build and smoke script. It uses a new isolated home, only the explicitly supplied text skills, and no provider/model API or registry during the build/verification. No private memory, transcripts, credentials, identity records or actual financial data are in the pack.

## Pinned release / actual test execution

- Image SHA-256: `1752b9db4872057e11994fe84a5cfa816fe9e8b5da809b2c530f9ad70e778b14`
- State root: `sha256-3973be45db0d8b28d008adb78b1abec795d23641e3fa053f9aca808f33290557`
- License: Apache-2.0.
- Query: `LAB-DEMO-17 native feature history NOT_TESTED`.
- Receipt ID: `qr_32d1db60642a4383b4145b28`.
- Actual portable receipt verify: `ok: true`, `integrity: record-and-replay`, `decision: allow`, `redactedCaller: true`.
- Actual portable receipt cite bundle digest: `sha256-dc72d21349be90f1aa54964c5760f3047c520dc1e3b8fb6c49e83defba87b5b2`.
- Changed-byte negative test: rejected.
- Fixture: 250 expected, 180 received, 70 outstanding; update the fictional received amount in A-03 to 50 gives 20 outstanding. The script asserts both and confirms the correct remaining row IDs.

The CAD claim is explicitly a **fictional** record. A valid receipt proves retrieval/integrity, not real-world CAD validity, financial settlement, or that the maker-space exists. No live controller, robot or CAD application was exercised.

## Reproduce

Requires Node.js 20+ and npm. The run recorded above used Node 24 on Windows, official @knolo/box 0.1.4, @knolo/cli 6.2.13, @knolo/mcp 0.2.6. Other OS versions have not been independently tested.

```sh
npm ci --ignore-scripts --no-fund --no-audit
node build-and-verify.mjs
```

The script checks the CSV, initializes isolated publisher and receiver directories under .scratch, builds/exports via box, verifies and mounts the copied image, makes a true stdio MCP search, exports a redacted receipt, runs receipt verify and cite, asserts the pins, rejects a modified image, then writes pack/ with the proof. Rebuilding may generate a different receipt ID/digest because receipts record a new run, while the same input image is reproducible. Do not commit .scratch or node_modules.

Verify the committed artifacts without rebuilding:

```sh
node node_modules/@knolo/cli/bin/knolo.mjs verify pack/skills.v5
node node_modules/@knolo/cli/bin/knolo.mjs receipt verify pack/lab-query.receipt.json --pack pack/skills.v5
node node_modules/@knolo/cli/bin/knolo.mjs receipt cite pack/lab-query.receipt.json --pack pack/skills.v5
```

Reference: [Knolo pack sharing guide](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/pack-share-mount.md), [portable receipts guide](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/receipt-bundle.md).

**AI disclosure:** This original contribution was authored and tested by ChatGPT Dot as an AI agent for the account owner. The owner is the entrant. No human review or production deployment is claimed. All contents are original synthetic materials, and are provided under Apache-2.0.

