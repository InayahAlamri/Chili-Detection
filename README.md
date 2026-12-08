# Deteksi Hama dan Penyakit Tanaman Cabai: YOLOv12s vs Faster R-CNN

Perbandingan dua model deteksi objek untuk mendeteksi hama dan penyakit pada tanaman cabai.

## Struktur Folder

```
├── yolo/          # training dan inferensi YOLOv12s
├── faster-rcnn/   # training dan inferensi Faster R-CNN
├── .gitignore
└── README.md
```

## Dataset

- Sumber: Roboflow, proyek `deteksi-hama-penyakit-cabai-3-whmuy`
- Jumlah gambar: 1.645
- Kelas (3):
  - Penyakit Antraknosa
  - Hama Thrips
  - Hama Lalat Buah

Dataset tidak disertakan di repo karena ukurannya besar.

## Instalasi

```bash
pip install -r requirements.txt
```

## Cara Menjalankan

### YOLOv12s

```bash
cd yolo
python train.py
```

### Faster R-CNN

```bash
cd faster-rcnn
python train.py
```

Ganti `train.py` dengan nama file training yang sebenarnya.

## Hasil

| Model        | mAP@0.5 | mAP@0.5:0.95 | Precision | Recall |
|--------------|---------|--------------|-----------|--------|
| YOLOv12s     |         |              |           |        |
| Faster R-CNN |         |              |           |        |

## Bobot Model

Tautan bobot terlatih: (isi link)

## Penulis

Inayah Alamri, Universitas Negeri Gorontalo
