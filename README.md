# Deteksi Komponen Elektronik pada PCB Menggunakan YOLO26

Project object detection untuk mendeteksi enam jenis komponen elektronik pada citra papan sirkuit cetak (PCB) menggunakan YOLO26n. Project ini mencakup persiapan dataset, training transfer learning, pemilihan checkpoint dengan validation set, pengujian pada test set, dan dokumentasi hasil.

## Ringkasan hasil

Training yang dilaporkan memakai YOLO26n pretrained selama 100 epoch, ukuran input 640 × 640, batch 2, dan CPU. Model diuji pada 292 gambar test.

| Metrik | Validation | Test |
|---|---:|---:|
| Precision | 0,5008 | 0,4304 |
| Recall | 0,5404 | 0,5142 |
| mAP@50 | 0,4942 | 0,3957 |
| mAP@50–95 | 0,2824 | 0,2102 |

mAP@50–95 test per kelas: Resistor 0,1086; Capacitor 0,1657; IC 0,4957; Diode 0,0608; LED 0,2279; Connector 0,2024. Angka ini berasal dari artefak eksperimen yang disertakan pada folder `evaluasi/`.

![Grafik training asli](evaluasi/pcb_transfer_learning/results.svg)

![Confusion matrix test asli](evaluasi/pcb_transfer_learning/confusion_matrix.svg)

## Kelas yang dideteksi

1. Resistor
2. Capacitor
3. IC
4. Diode
5. LED
6. Connector

Model menghasilkan label kelas, bounding box, dan confidence. Model ini tidak mengukur nilai komponen, menguji fungsi kelistrikan, atau menilai kualitas penyolderan.

## Struktur repository

```text
.
├── dataset/
│   └── data.yaml
├── evaluasi/
│   ├── hasil_evaluasi.json
│   ├── results.csv
│   ├── hasil_ultralytics_training/
│   └── hasil_ultralytics_test/
├── hasil_deteksi_test/
├── model/
│   └── best.pt
├── notebook/
    ├── 01_Training_YOLO26_PCB_AKBAR_0925140154.ipynb
    └── 02_Testing_YOLO26_PCB_AKBAR_0925140154.ipynb

```

File pada `evaluasi/hasil_ultralytics_training/` dan `evaluasi/hasil_ultralytics_test/` adalah keluaran asli Ultralytics. `results.svg` dan `confusion_matrix.svg` dipakai sebagai visual pada laporan/presentasi.

## Dataset

Dataset yang menjadi sumber project adalah [PCB Component Detection Dataset (High-Resolution)](https://huggingface.co/datasets/ParsaVictor/pcb-component-detection) dari ParsaVictor. Dataset sumber memiliki 13 kelas; project ini menggunakan enam kelas yang tercantum di atas.

Pembagian dataset yang digunakan:

| Split | Gambar | Objek beranotasi |
|---|---:|---:|
| Train | 3.005 | 71.388 |
| Validation | 321 | 7.579 |
| Test | 292 | 8.656 |
| **Total** | **3.618** | **87.623** |

Dataset mentah tidak disimpan di repository.

### Struktur dataset lokal

Notebook Training memakai folder lokal Windows berikut secara default:

```text
C:\yolo26\pcb_components\datasets\pcb_components_6class\
├── data.yaml
├── images\
│   ├── train\
│   ├── val\
│   └── test\
└── labels\
    ├── train\
    ├── val\
    └── test\
```

Jika dataset berada di folder lain, ubah `PROJECT_ROOT` atau `PREPARED_DATA_ROOT` pada Notebook Training. `data.yaml` harus menunjuk ke lokasi split yang benar, dengan urutan kelas yang sesuai. Untuk menjalankan script dari repository, ubah nilai `path` pada `dataset/data.yaml`, misalnya menjadi `C:/yolo26/pcb_components/datasets/pcb_components_6class`. Notebook Training memakai dataset terproses yang valid secara langsung; jika belum tersedia, notebook dapat mengunduh arsip sumber dan memetakan kelas.

## Instalasi pada Windows

Gunakan Python 3.12. Dari PowerShell pada root repository:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r source/requirements.txt
```

Untuk notebook, buka folder `notebook/` di Jupyter atau VS Code. Notebook Training memasang dependensi yang diperlukan di cell setup.

## Menjalankan training melalui source code

Pastikan dataset enam kelas sudah siap dan `data.yaml` menunjuk ke folder dataset yang benar. Lalu jalankan dari root repository:

```powershell
python source/train_yolo26_pcb_akbar.py --data "C:/yolo26/pcb_components/datasets/pcb_components_6class/data.yaml"
```

Training menggunakan YOLO26n pretrained, 100 epoch, input 640, batch 2, seed 42, dan CPU. Checkpoint terbaik akan tersimpan di:

```text
runs/pcb_transfer_learning/weights/best.pt
```

Jika mengubah path atau konfigurasi, catat perubahan tersebut dan jangan menyamakan hasil run baru dengan angka pada bagian Ringkasan Hasil.

## Menjalankan testing melalui source code

Gunakan checkpoint terbaik dan file konfigurasi dataset yang sama:

```powershell
python source/test_yolo26_pcb_akbar.py `
  --data "C:/yolo26/pcb_components/datasets/pcb_components_6class/data.yaml" `
  --weights "model/best.pt"
```

Script menguji seluruh test split, menyimpan metrik JSON dan artefak evaluasi ke `runs/pcb_final_test/`, lalu menyimpan hingga 10 gambar prediksi dengan confidence threshold 0,25 ke `runs/pcb_test_predictions/`.

## Notebook

- `01_Training_...ipynb`: persiapan dataset, pemeriksaan label, training transfer learning, dan pemilihan checkpoint berdasarkan validation set. Cell training from-scratch tidak disertakan karena bukan bagian dari run yang dilaporkan.
- `02_Testing_...ipynb`: memuat checkpoint `best.pt`, mengukur metrik test, menampilkan prediksi, dan mengekspor hasil. Siapkan dataset enam kelas dan checkpoint sebelum menjalankannya.

## Lingkungan eksperimen yang dilaporkan

- Windows 10
- Intel Core i7-12700
- Python 3.12.10
- Ultralytics 8.4.255
- PyTorch 2.16.0+cpu
- Perangkat training: CPU
- Durasi tercatat pada `results.csv`: sekitar 31,66 jam

Durasi dan metrik adalah catatan run yang disertakan, bukan jaminan untuk perangkat atau run lain.

## Referensi

- ParsaVictor, [PCB Component Detection Dataset (High-Resolution)](https://huggingface.co/datasets/ParsaVictor/pcb-component-detection)
- Ultralytics, [YOLO26 Models](https://docs.ultralytics.com/models/yolo26/)
