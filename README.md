# PROJEK-AKSO-KEL.8
Projek eksperimen untuk memenuhi Ujian Akhir Semester pada mata kuliah Arsitektur Komputer dan Sistem Operasi Prodi Sains Data Semester Ganjil 2026/2027
**Kelompok 8 :** 
-Riski Aprilia Yuswandari (26031554159)
-Ilham Maulana Putra (26031554054)
-Maulida Salma (26031554101)

## **Thread vs Process vs Async: Perbandingan Kinerja Konkurensi pada Python**

Eksperimen ini membandingkan empat model eksekusi Python (sekuensial, threading, multiprocessing, asyncio) pada dua beban kerja:
- W1 (I/O-bound): mengunduh 300 berkas dari peladen HTTP lokal
- W2 (CPU-bound): mengolah 400 citra 128×128 dengan Python murni (grayscale, blur 3×3, thresholding
  Setiap varian diuji pada 1 sampai 64 worker dengan 5 ulangan. Yang diukur: waktu, speedup, utilisasi CPU per core, memori puncak, dan context switch.
  
## **Hasil Singkat** 
- I/O-bound: threading dan asyncio mendekati speedup ideal (sekitar 4× pada 4 worker, 49× pada 64 worker). Asyncio jauh lebih hemat context switch.
- CPU-bound: GIL membuat threading dan asyncio biasa tidak mempercepat (sekitar 1×). Hanya multiprocessing dan asyncio + process pool yang mempercepat, maksimal sekitar 2,8× pada mesin 4 core fisik.
- Hipotesis: 6 dari 7 prediksi awal tepat.

## **Cara Menjalankan** 

Butuh Linux atau WSL2 Ubuntu (notebook memakai resource dan /proc), minimal Python 3.12+.

git clone (https://github.com/salmaulida/PROJEK-AKSO-KEL.8)
cd <PROJEK-AKSO-KEL.8>
python3 -m venv venv && source venv/bin/activate
pip install psutil pandas matplotlib aiohttp ipykernel jupyter
jupyter notebook Proyek_Arsitektur_Komputer_SO.ipynb

Kemudian jalankan code diatas dan pastikan mode_uji_cepat = false
