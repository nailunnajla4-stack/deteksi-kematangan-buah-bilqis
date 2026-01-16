📘 Panduan Instalasi & Menjalankan Aplikasi

Aplikasi Deteksi Kematangan Buah (Web)

Panduan ini dibuat agar aplikasi dapat dijalankan di laptop mana pun tanpa mengubah kode.

⚠️ PENTING (WAJIB DIBACA)

Gunakan Python 3.10 (64-bit)

Jangan gunakan Python 3.11 / 3.12 / 3.13 (sering error TensorFlow)

Semua library sudah dikunci versinya di requirements.txt

1️⃣ Prasyarat

Pastikan sudah terinstal:

Python 3.10 (64-bit)

Python sudah dicentang Add to PATH

Cek versi:

python --version

2️⃣ Masuk ke Folder Project

Buka CMD / Terminal, lalu:

cd path/ke/folder/project

3️⃣ (Disarankan) Buat Virtual Environment

Agar library tidak bentrok dengan Python lain:

python -m venv venv


Aktifkan:

Windows

venv\Scripts\activate


Mac / Linux

source venv/bin/activate

4️⃣ Instal Library
pip install -r requirements.txt


⏳ Proses ini bisa agak lama karena TensorFlow.

5️⃣ Struktur Folder Penting

Pastikan file model ada di:

model/
└── xception_224_0.0001_128_30.keras

6️⃣ Menjalankan Aplikasi
python app.py


Buka browser:

http://127.0.0.1:5000


📌 Saat pertama dijalankan, sistem akan mengunduh bobot ImageNet (~80MB).
Pastikan koneksi internet aktif.