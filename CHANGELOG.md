# Changelog

## v1.1.0 – 2026-11-30

- **New: `hsb.traineddata` (Upper Sorbian, Latin script), model version v3 – interim release 2026.11**
  - fine-tuned from tessdata_best `Latin.traineddata` (Apache 2.0), 400,000 iterations, best checkpoint by validation set
  - training data: 101,019 manually corrected text lines, Upper and Lower Sorbian prints 1843–2018
  - character error rate (held-out tests): newspaper 0.29 %, books 0.20 % (hsb2: 0.79 % on the newspaper test)
  - version string inside the file: `hsb 2026.11 | Serbski institut | …`
  - SHA-256: `0060f196e5fb3b40b1dd68b3d7508cedba8a5083b4981909d76e5356ba18aa87`
- `hsb2.traineddata` and `hsb_frak2.traineddata` unchanged (v2).

## v1.0.0 – 2025-09-25

- First release: `hsb2.traineddata` (Latin script, v2) and `hsb_frak2.traineddata` (Fraktur, v2).
