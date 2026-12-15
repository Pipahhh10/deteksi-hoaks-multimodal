# Deteksi Hoaks Multimodal Berbahasa Indonesia

Pendeteksi berita hoaks multimodal menggunakan **IndoBERT** (teks dari OCR) dan **ResNet-18** (gambar) dengan **Cross-Attention Fusion**.

## Hasil
- Dataset: 2.400 gambar (1.200 Real, 1.200 Fake)
- Accuracy: **93,75%**
- F1-macro: **93,75%**

## Struktur
- `proyek_hoaks_final.ipynb` — notebook eksperimen lengkap
- `outputs/confusion_matrix.png` — confusion matrix
- `outputs/akurasi_subtipe.png` — akurasi per subtipe

## Cara Menjalankan
1. Install dependensi: `pip install torch torchvision transformers easyocr pillow scikit-learn pandas matplotlib`
2. Jalankan notebook dari atas ke bawah
3. Model tersimpan di `model_hoaks_siap_pakai.pt`

## Dataset
2.400 gambar (1.200 Real, 1.200 Fake): 600 `fake-find` (singularity) + 600 `fake-make` (copymove, coverage, inpainting, insertion, splicing).
