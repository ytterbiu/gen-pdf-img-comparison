# Notebook to compare images embedded in pdfs

Extracts images from a set of “reference” PDFs and from new PDFs, computes
wavelet hashes, and flags visually-similar images.

## Requirements

Install Python 3.8+ and then:

```bash
pip install -r requirements.txt
```

## Project Layout

```text
base/
├── pdf_image_comparison.ipynb    ← Main analysis notebook
├── requirements.txt              ← Python dependencies
├── README.md                     ← Project overview & instructions
├── LICENSE                       ← Project license (MIT)
├── .gitignore                    ← Files to ignore in Git
├── first_m0/
│   ├── pdf_folder_1/             ← Contains reference PDF 1 for hash bank
│   ├── pdf_folder_2/             ← Contains reference PDF 2 for hash bank
│   └── ...
└── resit_r1/
    ├── pdf_folder_A/             ← Contains test PDF 1
    ├── pdf_folder_B/             ← Contains test PDF 2
    └── ...
```
