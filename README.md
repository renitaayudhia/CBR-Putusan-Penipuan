# CBR Putusan Penipuan

Project ini merupakan implementasi sederhana Case-Based Reasoning (CBR) pada putusan pengadilan dengan domain perkara penipuan.

## Struktur Folder

```text
cbr-putusan-penipuan/
├── data/
│   ├── raw/
│   ├── text/
│   ├── processed/
│   ├── eval/
│   └── results/
├── notebooks/
│   ├── 01_build_case_base.ipynb
│   ├── 02_case_representation.ipynb
│   ├── 03_case_retrieval.ipynb
│   ├── 04_solution_reuse.ipynb
│   └── 05_model_evaluation.ipynb
├── README.md
└── requirements.txt
```

## Metode

- PDF extraction menggunakan PyMuPDF
- Case representation melalui metadata dan ringkasan fakta
- Retrieval menggunakan TF-IDF dan Cosine Similarity
- Solution reuse menggunakan amar putusan
- Evaluasi menggunakan Accuracy, Precision, Recall, F1-score, dan MRR

## Cara Menjalankan

Jalankan notebook secara berurutan dari tahap 1 sampai tahap 5. Setiap tahap akan membuat file ZIP output yang digunakan sebagai input tahap berikutnya.
