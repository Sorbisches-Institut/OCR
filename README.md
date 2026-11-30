# Sorbische OCR-Trainingsdaten und Modelle  
# Sorbian OCR Training Data and Models  
# Serbske OCR-treningowe daty a modele  

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)  
---

This repository provides **recognition models** for the Sorbian languages, supporting both **Latin script** and **Fraktur script**.
It will provide **training data** in the near future.

### Contents
- Pretrained models for different OCR frameworks (currently Tesseract only)
- soon: Training data for creating new OCR models  

### Current Status
- ✅ Models for **Tesseract** are available – **new: hsb.traineddata (v3, 2026.11)**  
- ⏳ Models for **Calamari** and **Kraken** will be added soon  

### Upper Sorbian Tesseract Models

This repository provides **Tesseract OCR models for Upper Sorbian**, trained and fine-tuned at the Sorbian Institute.  
Both Latin and Fraktur script variants are available.

---

## 📦 Models

- **hsb.traineddata** – *recommended*  
  Upper Sorbian (Latin script), **v3 – interim release 2026.11**  
  Fine-tuned from the official [Latin.traineddata](https://github.com/tesseract-ocr/tessdata_best/blob/main/script/Latin.traineddata) (tessdata_best)
  on 101,019 manually corrected text lines from Upper and Lower Sorbian prints 1843–2018 (books and newspapers).  
  Recommended for Sorbian texts printed in Latin script; Lower Sorbian is read well, too.  
  Character error rate on held-out test sets: newspaper 0.29 %, books 0.20 % (hsb2 on the same newspaper test: 0.79 %).  
  Usage: `tesseract page.png out -l hsb`

- **hsb2.traineddata**  
  Upper Sorbian (Latin script), **v2**  
  Fine-tuned from the official [Latin.traineddata](https://github.com/tesseract-ocr/tessdata/blob/main/script/Latin.traineddata) (tessdata).  
  Previous version, kept for comparison and reproducibility.

- **hsb_frak2.traineddata**  
  Upper Sorbian (Fraktur script), **v2**  
  Fine-tuned from the official [Fraktur.traineddata](https://github.com/tesseract-ocr/tessdata/blob/main/script/Fraktur.traineddata) (tessdata).  
  Recommended for historical Sorbian Fraktur prints. (A new Fraktur model is in preparation.)

---

## 🔧 Installation

### System tessdata folder

Copy the models into your Tesseract tessdata directory.

**Linux (Debian/Ubuntu):**
```bash
sudo cp traineddata/*.traineddata /usr/share/tesseract-ocr/4.00/tessdata/
```

Other programs that use Tesseract (e.g. OCRmyPDF, gImageReader, PDF24) work the same way: put
`hsb.traineddata` into their `tessdata` folder and choose the language **hsb**.

Check the installed version: `combine_tessdata -d hsb.traineddata` (first line shows "hsb 2026.11 | Serbski institut | …").

## Versions

See [CHANGELOG.md](CHANGELOG.md). From v1.1.0 on, every model version is also attached to a GitHub release.

## License & Origin

**hsb, hsb2 + hsb_frak2 OCR Models** © 2025–2026 [Sorbian Institute] – licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).  
Based on the official **Tesseract tessdata models Latin and Fraktur**,  
© Google et al., licensed under the [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0).


---
