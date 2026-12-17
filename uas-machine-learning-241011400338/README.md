# UAS Machine Learning: K-Means, PCA, & Q-Learning

- **Nama  :** Muhammad Rifqi Ubaidillah
- **NIM   :** 241011400338
- **Kelas :** Reg C (C Sabtu)
- **random_state :** 38 (2 digit terakhir NIM)

Semua model dan metrik (`StandardScaler`, `KMeans`, `PCA`, `silhouette_score`, `GridWorld`, `QLearning`, `draw_grid`) diimplementasikan sendiri dengan NumPy. scikit-learn hanya dipakai pada soal bonus. Notebook `tugas_UAS.ipynb` sudah dijalankan lengkap dengan output dan grafik.

## Ringkasan Hasil

### Bagian A: K-Means (Kopi_Data.csv)
| Item | Hasil |
|---|---|
| K terpilih | **4** (elbow dan silhouette sama-sama menunjuk K=4) |
| Silhouette K=4 | 0,6325 (K=3: 0,5891; K=5: 0,5627) |
| Inertia K=4 | 23,69 (inertia terburuk dari 10 inisialisasi: 105,15) |
| Cluster | Rutin Hemat (35), Jarang & Hemat (30), Reguler Menengah (31), Premium Santai (24) |
| Pelanggan baru | P1 Rutin Hemat, P2 Jarang & Hemat, P3 Premium Santai, P4 Reguler Menengah, P5 Premium Santai (**paling meragukan**, rasio jarak 0,83) |

### Bagian B: PCA + K-Means (Smartphone_Data.csv)
| Item | Hasil |
|---|---|
| Explained variance | PC1 44,52%, PC2 34,43% (2 komponen = **78,95%**), 3 komponen = 85,81% |
| Komponen untuk >= 80% | 3 |
| K terpilih (data PCA) | **4**, silhouette 0,7101 |
| PCA vs 7 fitur | hanya **2 dari 120** HP yang dikelompokkan berbeda (1,7%) |
| Segmen | Entry-level (30), Mid-range Kamera Ringkas (32), Baterai Jumbo / Gaming (30), Flagship Kamera (28) |
| HP baru | H1 Entry-level, H2 Flagship Kamera, H3 Baterai Jumbo / Gaming, H4 Mid-range Kamera Ringkas |

### Bagian C: Q-Learning (Maze_Map.csv)
| Item | Hasil |
|---|---|
| Jalur manual | lewat lumpur 8 langkah (reward **+4**), tanpa lumpur 10 langkah (reward **+11**) |
| Random agent (1000 eps) | goal 54, hole 915, time out 31, rata-rata reward -54,68 |
| Training (500 eps) | rata-rata reward 50 eps pertama **-47,56**, 50 eps terakhir **+10,26** |
| Jalur yang dipelajari | (0,0)→(1,0)→(2,0)→(2,1)→(2,2)→(3,2)→(4,2)→(4,1)→(4,0)→(5,0)→(6,0): **10 langkah, reward +11, tidak lewat lumpur** |
| Reward lumpur | -1 dan -2: lewat lumpur; -5 dan -10: jalur memutar (sesuai prediksi). Titik impas **-3** |
| Hyperparameter | alpha = 0,01 gagal mencapai goal; epsilon_decay = 0,999 membuat reward training rendah (-20,46) |

### Bagian D dan Bonus
Jawaban konsep ada di notebook. Pada bonus, implementasi NumPy memberi hasil identik dengan scikit-learn untuk scaler, silhouette, explained variance, loading, dan cluster pada K=4. Perbedaan kecil hanya muncul pada inertia untuk K besar karena perbedaan inisialisasi (`k-means++` vs acak).

