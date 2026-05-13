<div align="center">

# 🖼️ Pengolahan Citra Digital
### Ujian Tengah Semester (UTS)

---

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Image%20Processing-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Array%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge)

---

| 👤 **Nama**   | Dzaky Rahman Ikhsan |
|:---:|:---:|
| 🆔 **NIM**    | 202431004           |
| 🏫 **Kelas**  | A                   |
| 📚 **Mata Kuliah** | Pengolahan Citra Digital (PCD) |

</div>

---

## 📋 Deskripsi Proyek

Repository ini berisi jawaban **Ujian Tengah Semester (UTS)** mata kuliah **Pengolahan Citra Digital**. Proyek ini mengimplementasikan berbagai teknik fundamental dalam pengolahan citra menggunakan Python, mencakup analisis kanal warna, pembuatan histogram, operasi thresholding, serta koreksi citra backlight.

---

## 📁 Struktur Repository

```
UTS-PCD-202431004_Dzaky-Rahman-Ikhsan-A/
│
├── 📓 Soal1.ipynb                          # Notebook Soal 1
├── 📓 Soal2.ipynb                          # Notebook Soal 2
│
├── 📄 UTS_PCD_202431004_Dzaky Rahman       # Laporan UTS (PDF)
│      Ikhsan_A.pdf
│
├── 🖼️ warna.jpeg                           # Citra input (berwarna)
├── 🖼️ backlight.jpeg                       # Citra input (backlight)
│
├── 📊 hasil_a_kanal_warna.png              # Output: Pemisahan Kanal Warna (R, G, B)
├── 📊 hasil_c_histogram.png               # Output: Histogram Citra
├── 📊 hasil_f_threshold.png               # Output: Thresholding
└── 📊 hasil_operasi_backlight.png         # Output: Operasi Citra Backlight
```

---

## 🧪 Topik yang Dikerjakan

### 📓 Soal 1 — Analisis Citra Berwarna

Menggunakan citra **`warna.jpeg`** sebagai input, soal ini mencakup:

#### 🎨 (a) Pemisahan Kanal Warna (RGB)
Memisahkan citra berwarna menjadi tiga komponen kanal:
- **Red Channel (R)** — komponen merah
- **Green Channel (G)** — komponen hijau
- **Blue Channel (B)** — komponen biru

> Output: `hasil_a_kanal_warna.png`

```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread('warna.jpeg')
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

R, G, B = img_rgb[:,:,0], img_rgb[:,:,1], img_rgb[:,:,2]
```

---

#### 📊 (c) Histogram Citra
Membuat dan menganalisis distribusi intensitas piksel pada setiap kanal warna untuk memahami kontras dan kecerahan citra.

> Output: `hasil_c_histogram.png`

```python
plt.hist(R.ravel(), bins=256, color='red', alpha=0.7, label='Red')
plt.hist(G.ravel(), bins=256, color='green', alpha=0.7, label='Green')
plt.hist(B.ravel(), bins=256, color='blue', alpha=0.7, label='Blue')
```

---

#### ⬛ (f) Thresholding
Mengkonversi citra grayscale menjadi citra biner menggunakan nilai ambang batas (threshold) tertentu untuk segmentasi objek.

> Output: `hasil_f_threshold.png`

```python
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
_, thresh = cv2.threshold(gray, 127, 255, cv2.THRESH_BINARY)
```

---

### 📓 Soal 2 — Operasi pada Citra Backlight

Menggunakan citra **`backlight.jpeg`** sebagai input, soal ini menangani permasalahan umum dalam fotografi, yaitu efek **backlight** (pencahayaan dari belakang), yang menyebabkan objek utama menjadi terlalu gelap.

#### 💡 Operasi Perbaikan Citra Backlight
Menerapkan teknik-teknik seperti:
- **Peningkatan kecerahan (Brightness Enhancement)**
- **Koreksi gamma**
- **Histogram Equalization** untuk menyeimbangkan distribusi intensitas

> Output: `hasil_operasi_backlight.png`

---

## 🛠️ Teknologi yang Digunakan

| Library | Fungsi |
|---|---|
| `OpenCV (cv2)` | Membaca, memproses, dan menyimpan citra |
| `NumPy` | Operasi array dan matriks citra |
| `Matplotlib` | Visualisasi citra dan histogram |
| `PIL / Pillow` | Manipulasi tambahan citra |

---

## 🚀 Cara Menjalankan

### 1. Clone Repository
```bash
git clone https://github.com/Dzakyraa/UTS-PCD-202431004_Dzaky-Rahman-Ikhsan-A.git
cd UTS-PCD-202431004_Dzaky-Rahman-Ikhsan-A
```

### 2. Install Dependencies
```bash
pip install opencv-python numpy matplotlib pillow
```

### 3. Jalankan Jupyter Notebook
```bash
jupyter notebook
```
Kemudian buka file `Soal1.ipynb` atau `Soal2.ipynb` dan jalankan semua sel secara berurutan.

---

## 📊 Hasil Output

| Output File | Deskripsi |
|---|---|
| `hasil_a_kanal_warna.png` | Visualisasi pemisahan kanal R, G, B dari citra berwarna |
| `hasil_c_histogram.png` | Grafik histogram distribusi intensitas piksel |
| `hasil_f_threshold.png` | Hasil segmentasi biner menggunakan thresholding |
| `hasil_operasi_backlight.png` | Citra hasil koreksi efek backlight |

---

## 📖 Konsep Dasar

> **Pengolahan Citra Digital (PCD)** adalah bidang ilmu yang berhubungan dengan pemrosesan gambar digital menggunakan komputer untuk meningkatkan kualitas citra atau mengekstrak informasi penting dari citra tersebut.

Beberapa konsep kunci yang diterapkan dalam UTS ini:

- **Ruang Warna RGB** → Model warna yang merepresentasikan warna sebagai kombinasi tiga komponen: Merah, Hijau, dan Biru.
- **Histogram** → Representasi grafis distribusi intensitas piksel dalam sebuah citra.
- **Thresholding** → Teknik segmentasi yang mengkonversi citra grayscale menjadi citra biner berdasarkan nilai ambang batas.
- **Backlight Correction** → Teknik untuk memperbaiki citra yang mengalami masalah pencahayaan dari belakang.

---

## 📄 Laporan

Laporan lengkap UTS tersedia dalam format PDF:

📥 [`UTS_PCD_202431004_Dzaky Rahman Ikhsan_A.pdf`](./UTS_PCD_202431004_Dzaky%20Rahman%20Ikhsan_A.pdf)

---

<div align="center">

**© 2024 · Dzaky Rahman Ikhsan · NIM 202431004 · Kelas A**

*Mata Kuliah Pengolahan Citra Digital*

</div>
