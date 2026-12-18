# UAS Machine Learning

## Identitas Mahasiswa
- **Nama:** Raihan Putra Fadilah Kusuma
- **NIM:** 241011401665
- **Kelas:** Reg C

## Deskripsi
Repository ini dibuat untuk memenuhi tugas Ujian Akhir Semester (UAS) mata kuliah Machine Learning. Tugas ini membahas penerapan tiga metode, yaitu K-Means Clustering, Principal Component Analysis (PCA), dan Q-Learning. Semua model dan metrik evaluasi (`StandardScaler`, `KMeans`, `PCA`, `silhouette_score`, `GridWorld`, `QLearning`) diimplementasikan sendiri menggunakan NumPy. `scikit-learn` hanya dipakai pada soal bonus untuk perbandingan. Nilai `random_state` yang dipakai adalah **65** (dua digit terakhir NIM).

## Materi dan Metode

### 1. K-Means Clustering
Mengelompokkan pelanggan kedai kopi berdasarkan jumlah kunjungan per bulan dan rata-rata belanja per kunjungan. Data terlebih dahulu disamakan skalanya dengan `StandardScaler`. Jumlah cluster dipilih dengan elbow method dan silhouette score, lalu setiap cluster diberi nama dan usulan program promosi.

### 2. PCA dan K-Means
Menyederhanakan data smartphone yang memiliki tujuh fitur (Harga, RAM, Storage, Kamera, Baterai, Berat, Layar) menjadi dua komponen utama dengan PCA. Setelah itu data dikelompokkan dengan K-Means, dibandingkan dengan K-Means pada 7 fitur, dan setiap segmen diprofilkan menggunakan fitur asli.

### 3. Q-Learning
Menerapkan reinforcement learning pada labirin 7 x 9 yang memiliki lubang, tembok, dan lumpur (reward -10, episode tidak berakhir). Agent dilatih untuk mencari jalan dari `S` ke `G`, lalu diuji dengan variasi reward lumpur, `alpha`, dan `epsilon_decay`.

## Ringkasan Hasil

| Bagian | Hasil |
|---|---|
| K-Means Data Kopi | K terbaik = **4**, silhouette **0,632517**, inertia 23,691 |
| Segmen pelanggan kopi | Sering-hemat (35), jarang-hemat (30), jarang-belanja tinggi (24), sering-belanja tinggi (31) |
| PCA Smartphone | 2 komponen menjelaskan **78,95%** variasi; 3 komponen **85,81%** (3 komponen dibutuhkan untuk mencapai 80%) |
| K-Means Smartphone (PCA) | K terbaik = **4**, silhouette **0,709143** |
| Segmen smartphone | Entry-level (30), Menengah (33), Menengah-atas/baterai besar (30), Flagship (27) |
| PCA vs 7 fitur | Hanya **3 dari 120** smartphone yang dikelompokkan berbeda |
| Q-Learning (reward lumpur -10) | Agent mencapai goal dalam **10 langkah** dengan total reward **11**, **tanpa melewati lumpur** |
| Eksperimen reward lumpur | Reward -1 dan -2: agent lewat lumpur (8 langkah); reward -5 dan -10: agent memutar (10 langkah) |
| Eksperimen hyperparameter | `alpha` = 0,01 gagal mencapai goal dalam 500 episode; `epsilon_decay` = 0,999 membuat reward saat training tetap rendah karena eksplorasi masih tinggi |
| Bonus scikit-learn | Hasil Bagian A identik; Bagian B sama kecuali selisih kecil inertia (57,985 vs 57,962) akibat inisialisasi centroid, dan tanda loading PCA terbalik |

## Daftar File

| File | Keterangan |
|---|---|
| `tugas_UAS.ipynb` | Notebook berisi kode, proses pengujian, dan analisis |
| `Kopi_Data.csv` | Dataset pelanggan kedai kopi |
| `Smartphone_Data.csv` | Dataset spesifikasi smartphone |
| `Maze_Map.csv` | Dataset peta labirin |
| `README.md` | Informasi dan ringkasan tugas |

## Kesimpulan
Melalui tugas ini, saya mempelajari cara mengelompokkan data dengan K-Means, menyederhanakan data dengan PCA, dan melatih agent menggunakan Q-Learning. K-Means cocok untuk segmentasi data tanpa label dan hasilnya perlu dipilih dari beberapa inisialisasi karena rentan terhadap local minimum. PCA meringkas data dengan kehilangan sedikit informasi, tetapi interpretasi cluster tetap dilakukan dengan fitur asli. Pada Q-Learning, desain reward dan hyperparameter sangat memengaruhi jalur yang dipelajari agent.
