# Klasifikasi Tumor Otak

Proyek berbasis kerja tim untuk mengklasifikasikan kategori tumor otak dari citra MRI

Repository ini berisi kode sumber, notebook, konfigurasi, hasil eksperimen, dan dokumentasi yang digunakan selama proses penelitian dan pengembangan model.

---

## 1. Gambaran Umum Proyek

Proyek ini berfokus pada klasifikasi multikelas citra MRI otak ke dalam empat kategori:

- Glioma
- Meningioma
- Pituitary (Tumor Hipofisis)
- No Tumor (Tidak Ada Tumor)

Tujuan utama proyek ini adalah mengimplementasikan dan mengevaluasi berbagai arsitektur model berdasarkan konfigurasi eksperimen yang dijelaskan dalam artikel penelitian referensi dan menemukan model terbaik diantaranya.

**Dataset:** [Brain Tumor MRI Dataset – Masoud Nickparvar](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset)

**Lingkungan Pengembangan:**
- Kaggle Notebook 
- Python
- PyTorch
- timm
- Git & GitHub

---

## 2. Struktur Repository

```text
brain-tumor-classification/
│
├── README.md
├── .gitignore
│
├── configs/
│   └── efficientnetv2b0.yaml
│
├── notebooks/
├── src/
├── results/
│   ├── metrics/
│   └── figures/
└── docs/
```

### Penjelasan Folder dan Contoh File

| Folder/File | Fungsi |
|---|---|
| `README.md` | Dokumentasi utama proyek dan panduan kolaborasi tim. |
| `requirements.txt` | Daftar library Python dan dependensi yang diperlukan oleh proyek. |
| `.gitignore` | Menentukan file dan folder yang tidak perlu diunggah ke GitHub. |
| `configs/` | Menyimpan konfigurasi model dan eksperimen. |
| `efficientnetv2b0.yaml` | Menyimpan hyperparameter seperti learning rate, batch size, jumlah epoch, dan ukuran gambar. |
| `notebooks/` | Berisi Jupyter Notebook untuk setiap tahapan eksperimen. |
| `00_dataset_exploration.ipynb` | Eksplorasi dataset, distribusi kelas, dimensi gambar, dan visualisasi. |
| `01_data_preprocessing.ipynb` | Persiapan data, pembagian dataset, resizing, normalisasi, dan augmentasi. |
| `02_efficientnetv2b0_baseline.ipynb` | Implementasi dan pelatihan model baseline EfficientNetV2-B0. |
| `03_model_evaluation.ipynb` | Evaluasi model menggunakan metrik klasifikasi dan visualisasi. |
| `04_model_improvement.ipynb` | Eksperimen tambahan untuk meningkatkan performa model. |
| `src/` | Modul Python yang dapat digunakan kembali dalam pengembangan model. |
| `dataset.py` | Fungsi untuk memuat dataset dan melakukan preprocessing. |
| `model.py` | Arsitektur model dan inisialisasi model. |
| `train.py` | Fungsi dan prosedur pelatihan model. |
| `evaluate.py` | Fungsi evaluasi dan perhitungan metrik. |
| `results/` | Menyimpan keluaran eksperimen dan hasil evaluasi. |
| `results/metrics/` | Menyimpan hasil numerik seperti accuracy, precision, recall, F1-score, dan loss. |
| `results/figures/` | Menyimpan confusion matrix, kurva pelatihan, dan gambar visualisasi lainnya. |
| `docs/` | Menyimpan dokumentasi penelitian dan catatan tim. |
| `methodology.md` | Menjelaskan metodologi penelitian dan prosedur eksperimen. |
| `experiment_log.md` | Mencatat konfigurasi eksperimen, perubahan, dan hasil pengamatan. |
| `team_contribution.md` | Mendokumentasikan tanggung jawab dan kontribusi setiap anggota tim. |

---

## 3. Menghubungkan GitHub dengan Kaggle Notebook

Setiap anggota tim harus menghubungkan akun GitHub masing-masing ke Kaggle agar dapat bekerja menggunakan repository ini.

### Langkah 1. Membuka Kaggle Notebook

1. Buka [Kaggle](https://www.kaggle.com/).
2. Buat notebook baru.
3. Aktifkan Internet pada pengaturan Notebook jika diperlukan untuk mengakses GitHub.
4. Buka editor notebook.

### Langkah 2. Clone Repository

Jalankan perintah berikut:

```python
%cd /kaggle/working

!git clone https://github.com/nabilaam00/brain-tumor-classification.git
```

Masuk ke direktori repository:

```python
%cd /kaggle/working/brain-tumor-classification
```

Periksa status repository:

```python
!git status
```

### Langkah 3. Mengatur Identitas Git

Atur username dan email Git masing-masing anggota.

```python
!git config --global user.name "YOUR_GITHUB_USERNAME"
!git config --global user.email "YOUR_GITHUB_EMAIL"
```

Gunakan email yang terhubung dengan akun GitHub atau email noreply GitHub.

Pengaturan ini digunakan untuk mengidentifikasi pembuat setiap commit. Pengaturan tersebut berbeda dengan kredensial autentikasi GitHub.

### Langkah 4. Mengatur Autentikasi GitHub

Untuk mengirimkan perubahan dari Kaggle ke GitHub (push), setiap anggota memerlukan GitHub Personal Access Token (PAT) masing-masing.

**Membuat Fine-grained Personal Access Token:**

1. Buka GitHub.
2. Masuk ke Settings → Developer settings.
3. Pilih Personal access tokens → Fine-grained tokens.
4. Klik Generate new token.
5. Atur nama token, masa berlaku, dan resource owner.
6. Pilih `Only select repositories`.
7. Pilih repository `brain-tumor-classification`.
8. Pada bagian Repository permissions, atur:
   - Contents: Read and write
   - Metadata: Read-only (diaktifkan secara otomatis).

Buat token dan salin token tersebut. Simpan dengan aman.

**Menyimpan Token di Kaggle Secrets:**

1. Buka Kaggle Notebook.
2. Buka bagian Secrets.
3. Tambahkan secret baru:
   - Label: `GITHUB_TOKEN`
   - Value: GitHub Personal Access Token milik masing-masing anggota.
4. Aktifkan akses terhadap secret tersebut untuk notebook.

**Mengambil Token di Kaggle:**

```python
from kaggle_secrets import UserSecretsClient

user_secrets = UserSecretsClient()
github_token = user_secrets.get_secret("GITHUB_TOKEN")
```

**Mengatur Git Credential Cache:**

```python
import subprocess

github_username = "YOUR_GITHUB_USERNAME"

subprocess.run(
    [
        "git",
        "config",
        "--global",
        "credential.helper",
        "cache --timeout=3600"
    ],
    check=True
)

credential = (
    "protocol=https\n"
    "host=github.com\n"
    f"username={github_username}\n"
    f"password={github_token}\n\n"
)

subprocess.run(
    ["git", "credential", "approve"],
    input=credential,
    text=True,
    check=True
)

del github_token
del credential
```

Konfigurasi ini menyimpan kredensial GitHub sementara di dalam memori untuk keperluan operasi Git. Durasi cache diatur selama 3600 detik (1 jam).

Jika masa berlaku cache berakhir dan Git meminta autentikasi kembali, ambil token dan ulangi langkah autentikasi.

**Penting:**
- Jangan pernah membagikan PAT kepada anggota tim lainnya.
- Jangan menuliskan token secara langsung di dalam cell notebook.
- Jangan mengunggah token, kredensial, atau file `kaggle.json` ke GitHub.
- Setiap anggota tim harus menggunakan akun GitHub dan PAT miliknya sendiri.

---

## 4. Alur Kerja Kolaborasi Tim

Seluruh anggota tim harus mengikuti alur kerja berbasis branch untuk menghindari konflik ketika mengerjakan repository yang sama.

### Struktur Branch

Branch `main` merupakan branch utama yang berisi versi proyek yang stabil.

Setiap anggota harus membuat branch terpisah sesuai dengan tugas yang dikerjakan.

Contoh:

```text
main
│
├── feat/dataset-exploration
├── feat/efficientnetv2b0-baseline
├── feat/model-evaluation
└── feat/model-improvement
```

### Langkah 1. Memperbarui Branch Main

Sebelum memulai tugas baru, pastikan repository lokal sudah menggunakan versi terbaru dari branch utama.

```bash
!git switch main
!git pull origin main
```

### Langkah 2. Membuat Branch Baru

Buat branch berdasarkan tugas yang akan dikerjakan.

Contoh:

```bash
!git switch -c feature/efficientnetv2b0-baseline
```

Ketentuan penamaan branch:

- `feature/` digunakan untuk implementasi atau eksperimen baru.
- `fix/` digunakan untuk perbaikan kesalahan atau bug.
- `docs/` digunakan untuk perubahan dokumentasi.

Contoh:

```text
feature/data-preprocessing
feature/model-training
feature/model-evaluation
fix/dataloader-error
docs/update-readme
```

**Jangan mengerjakan tugas secara langsung pada branch `main`.**

### Langkah 3. Mengerjakan Tugas yang Telah Ditentukan

Lakukan pekerjaan pada notebook atau file kode sumber yang sesuai dengan tugas masing-masing.

Contoh:

- Eksplorasi data → `notebooks/00_dataset_exploration.ipynb`
- Preprocessing → `notebooks/01_data_preprocessing.ipynb`
- Pelatihan baseline → `notebooks/02_efficientnetv2b0_baseline.ipynb`
- Evaluasi model → `notebooks/03_model_evaluation.ipynb`
- Peningkatan model → `notebooks/04_model_improvement.ipynb`

Hindari mengubah notebook milik anggota lain kecuali perubahan tersebut telah dikoordinasikan bersama.

### Langkah 4. Memeriksa Perubahan

Sebelum melakukan commit, periksa file yang telah dimodifikasi:

```bash
!git status
```

Tinjau kembali perubahan dan pastikan tidak ada file berikut yang ikut disertakan secara tidak sengaja:

- File dataset.
- File model checkpoint.
- Kredensial pribadi.
- File sementara.
- Output notebook yang tidak diperlukan.

### Langkah 5. Menambahkan dan Melakukan Commit

Tambahkan file yang relevan:

```bash
!git add notebooks/02_efficientnetv2b0_baseline.ipynb
```

Buat commit:

```bash
!git commit -m "Add EfficientNetV2-B0 baseline implementation"
```

Contoh pesan commit:

```text
Add dataset exploration notebook
Implement data preprocessing pipeline
Add EfficientNetV2-B0 baseline model
Add model evaluation metrics
Update experimental results
Improve model augmentation strategy
```

### Langkah 6. Push Branch ke GitHub

Unggah branch yang telah dikerjakan:

```bash
!git push -u origin feature/efficientnetv2b0-baseline
```

Untuk perubahan berikutnya pada branch yang sama, gunakan:

```bash
!git add .
!git commit -m "Update baseline training configuration"
!git push
```

### Langkah 7. Membuat Pull Request

Setelah berhasil melakukan push branch:

1. Buka repository GitHub.
2. Pilih tab Pull requests.
3. Klik New pull request.
4. Atur base branch menjadi `main`.
5. Atur compare branch menjadi branch fitur yang telah dibuat.
6. Periksa perubahan yang diajukan.
7. Buat Pull Request.
8. Minta anggota tim lain untuk melakukan review.
9. Lakukan merge Pull Request setelah mendapatkan persetujuan.

Pull Request memungkinkan anggota tim untuk meninjau dan mendiskusikan perubahan sebelum perubahan tersebut digabungkan ke dalam branch utama.

### Langkah 8. Menyinkronkan Repository Lokal

Setelah Pull Request berhasil di-merge, perbarui repository lokal:

```bash
!git switch main
!git pull origin main
```

Setelah itu, anggota tim dapat membuat branch baru untuk mengerjakan tugas berikutnya.

---

## 5. Dataset dan Model Checkpoint

Dataset dan file model checkpoint berukuran besar tidak boleh diunggah secara langsung ke repository GitHub ini.

Gunakan Kaggle Datasets atau Google Drive untuk menyimpan dataset dan file model berukuran besar.

Repository ini sebaiknya hanya berisi:

- Kode sumber.
- Notebook.
- File konfigurasi.
- Dokumentasi.
- Metrik evaluasi.
- Gambar dan visualisasi.

Dengan demikian, ukuran repository tetap ringan dan proses kolaborasi menjadi lebih mudah.

---

## 7. Panduan Kolaborasi Tim

1. Selalu buat branch baru sebelum memulai suatu tugas.
2. Jangan melakukan push secara langsung ke branch `main`.
3. Lakukan commit secara berkala dengan pesan yang jelas.
4. Pastikan notebook tersusun dengan rapi dan hapus output yang tidak diperlukan sebelum melakukan commit.
5. Jangan mengunggah dataset, model checkpoint, atau kredensial.
6. Berkomunikasilah dengan anggota tim lain sebelum mengubah file yang digunakan bersama.
7. Buat Pull Request untuk setiap tugas yang telah selesai.
8. Lakukan review dan pengujian terhadap perubahan sebelum menggabungkannya ke branch `main`.
9. Catat konfigurasi eksperimen dan hasil penting pada `docs/experiment_log.md`.
10. Perbarui `docs/team_contribution.md` untuk mendokumentasikan kontribusi setiap anggota tim.

---
