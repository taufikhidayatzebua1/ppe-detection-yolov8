# PPE Detection Using YOLOv8

## 📋 Deskripsi Proyek

Proyek ini menggunakan YOLOv8 (You Only Look Once versi 8) untuk mendeteksi Personal Protective Equipment (PPE) atau Alat Pelindung Diri (APD) di area konstruksi. Model ini dilatih untuk mendeteksi berbagai jenis APD seperti helm, rompi keselamatan, dan peralatan keselamatan lainnya yang digunakan di lokasi konstruksi.

## 🎯 Tujuan

- Meningkatkan keselamatan kerja di area konstruksi
- Otomasi monitoring penggunaan APD
- Deteksi real-time pelanggaran protokol keselamatan

## 📂 Struktur Proyek

```
PPE-DETECTON/Train/
│
├── Train-Yolov8-PPE.ipynb          # Notebook utama untuk training model
├── dataset.txt                      # Link sumber dataset dari Roboflow
├── requirements.txt                 # Dependencies Python yang dibutuhkan
├── .gitignore                       # File yang diabaikan oleh Git
├── README.md                        # Dokumentasi proyek
│
├── .YoloNanoConstructionSafety-20250611T005025Z-1-001/
│   └── YoloNanoConstructionSafety/  # Hasil training model YOLOv8n
│       ├── weights/                 # Model weights (best.pt, last.pt)
│       ├── results.csv              # Metrik training
│       ├── results.png              # Grafik hasil training
│       ├── confusion_matrix.png     # Confusion matrix
│       ├── PR_curve.png            # Precision-Recall curve
│       ├── F1_curve.png            # F1 score curve
│       └── ...                     # File visualisasi lainnya
│
└── .YoloLargeConstructionSafety-20250611T004951Z-1-001/
    └── YoloLargeConstructionSafety/ # Hasil training model YOLOv8l
        ├── weights/                 # Model weights (best.pt, last.pt)
        ├── results.csv              # Metrik training
        └── ...                     # File visualisasi dan metrics
```

## 📊 Dataset

Dataset berasal dari Roboflow Universe:

1. **Construction E5CCX Dataset**
   - Link: https://universe.roboflow.com/liza-obgua/construction-e5ccx

2. **Construction Site Safety Dataset**
   - Link: https://universe.roboflow.com/roboflow-universe-projects/construction-site-safety

Dataset ini berisi gambar dari lokasi konstruksi dengan anotasi untuk berbagai kelas APD dan objek terkait keselamatan.

## 🛠️ Teknologi yang Digunakan

- **Python 3.x**
- **YOLOv8 (Ultralytics 8.1.2)** - Framework deteksi objek
- **PyTorch** - Deep learning framework
- **OpenCV** - Computer vision library
- **TensorBoard** - Monitoring training process

## 🚀 Model yang Dilatih

Proyek ini melatih tiga varian model YOLOv8:

1. **YOLOv8n (Nano)** - Model paling ringan, cocok untuk edge devices
2. **YOLOv8l (Large)** - Model berukuran sedang dengan akurasi lebih tinggi
3. **YOLOv8x (Extra Large)** - Model terbesar dengan akurasi tertinggi

## 📋 Requirements

### Hardware
- **GPU**: NVIDIA GPU dengan CUDA support (disarankan minimal 8GB VRAM)
- **RAM**: Minimal 16GB
- **Storage**: Minimal 50GB ruang kosong

### Software
- Python 3.8 atau lebih baru
- CUDA Toolkit (untuk training dengan GPU)
- cuDNN (untuk training dengan GPU)

## 🔧 Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/[username]/[repository-name].git
cd [repository-name]
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Verifikasi GPU (Opsional tapi Disarankan)

```bash
nvidia-smi
```

## 💻 Cara Menggunakan

### Training di Local

1. **Persiapkan Dataset**
   - Download dataset dari link yang tersedia di `dataset.txt`
   - Pastikan struktur folder sesuai dengan format YOLO
   - Update path `data.yaml` sesuai lokasi dataset Anda

2. **Modifikasi Path Dataset**
   
   Edit path di notebook atau buat file `data.yaml`:
   ```yaml
   path: /path/to/your/dataset
   train: images/train
   val: images/valid
   test: images/test

   names:
     0: class_name_1
     1: class_name_2
     # ... dst
   ```

3. **Jalankan Training**

   Untuk YOLOv8 Nano:
   ```python
   from ultralytics import YOLO
   
   model = YOLO('yolov8n.pt')
   results = model.train(
       data='path/to/data.yaml',
       epochs=50,
       imgsz=640,
       batch=16,
       name='ppe_detection_nano'
   )
   ```

   Untuk YOLOv8 Large:
   ```python
   model = YOLO('yolov8l.pt')
   results = model.train(
       data='path/to/data.yaml',
       epochs=50,
       imgsz=640,
       batch=8,
       name='ppe_detection_large'
   )
   ```

### Training di Google Colab

1. Upload notebook `Train-Yolov8-PPE.ipynb` ke Google Colab
2. Mount Google Drive
3. Update path dataset di cells yang relevan
4. Jalankan cells secara berurutan

### Inference/Prediksi

```python
from ultralytics import YOLO

# Load model
model = YOLO('path/to/best.pt')

# Prediksi pada gambar
results = model.predict(
    source='path/to/image.jpg',
    conf=0.25,
    save=True
)

# Prediksi pada video
results = model.predict(
    source='path/to/video.mp4',
    conf=0.25,
    save=True
)

# Prediksi real-time dari webcam
results = model.predict(
    source=0,  # 0 untuk default webcam
    conf=0.25,
    show=True
)
```

## 📈 Monitoring Training

### Menggunakan TensorBoard

```bash
tensorboard --logdir runs/detect/
```

Kemudian buka browser dan akses: `http://localhost:6006`

## 📊 Evaluasi Model

Setelah training selesai, Anda dapat menemukan:

- **Metrics**: `results.csv` - berisi loss, precision, recall, mAP
- **Graphs**: `results.png` - visualisasi metrik training
- **Confusion Matrix**: `confusion_matrix.png`
- **PR Curve**: `PR_curve.png`
- **F1 Curve**: `F1_curve.png`
- **Model Weights**: `weights/best.pt` dan `weights/last.pt`

## 🎯 Hyperparameter Tuning

Untuk meningkatkan performa model:

```python
model.train(
    data='data.yaml',
    epochs=100,          # Tambah epoch
    imgsz=640,
    batch=16,
    lr0=0.01,           # Learning rate awal
    lrf=0.01,           # Learning rate akhir
    momentum=0.937,
    weight_decay=0.0005,
    warmup_epochs=3.0,
    warmup_momentum=0.8,
    box=7.5,            # Box loss gain
    cls=0.5,            # Class loss gain
    dfl=1.5,            # DFL loss gain
    augment=True,       # Data augmentation
    mosaic=1.0,
    mixup=0.0,
    degrees=0.0,
    translate=0.1,
    scale=0.5,
    shear=0.0,
    perspective=0.0,
    flipud=0.0,
    fliplr=0.5,
    hsv_h=0.015,
    hsv_s=0.7,
    hsv_v=0.4
)
```

## 🐛 Troubleshooting

### CUDA Out of Memory
- Kurangi batch size
- Kurangi ukuran gambar (imgsz)
- Gunakan model yang lebih kecil (nano atau small)

### Model Tidak Konvergen
- Periksa dataset dan anotasi
- Coba learning rate yang berbeda
- Tambah epoch
- Gunakan data augmentation

### Low mAP
- Tambah data training
- Balance dataset classes
- Gunakan model yang lebih besar
- Lakukan hyperparameter tuning

## 📝 Tips dan Best Practices

1. **Mulai dengan model kecil** (YOLOv8n) untuk prototyping cepat
2. **Monitor training** menggunakan TensorBoard
3. **Simpan checkpoint** secara berkala
4. **Validasi dengan data berbeda** untuk menghindari overfitting
5. **Dokumentasikan hyperparameters** yang digunakan
6. **Test dengan berbagai kondisi pencahayaan** dan sudut kamera

## 📄 Lisensi

[Tentukan lisensi Anda di sini, misalnya MIT, Apache 2.0, dll]

## 👥 Kontributor

[Nama Anda atau Tim Anda]

## 📧 Kontak

Untuk pertanyaan atau kolaborasi, hubungi:
- Email: [your-email@example.com]
- GitHub: [github.com/your-username]

## 🙏 Acknowledgments

- Dataset dari Roboflow Universe
- Ultralytics team untuk YOLOv8
- Community yang telah berkontribusi

## 📚 Referensi

- [YOLOv8 Documentation](https://docs.ultralytics.com/)
- [Roboflow Universe](https://universe.roboflow.com/)
- [YOLO Paper](https://arxiv.org/abs/2305.09972)

---

**⚠️ Catatan**: Pastikan Anda mematuhi lisensi dataset dan tidak menggunakan model untuk tujuan yang melanggar hukum atau etika.
