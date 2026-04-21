Eksperimen ini dirancang untuk membandingkan karakteristik dan kinerja dua algoritma klasifikasi dasar: Decision Tree (berbasis aturan/logika) dan K-Nearest Neighbors / KNN (berbasis jarak).

Studi kasus yang digunakan sebagai parameter pengujian adalah skenario predictive maintenance pada sensor kendaraan operasional. Tujuan utama dari eksperimen ini adalah menguji secara empiris seberapa besar pengaruh pra-pemrosesan data (Feature Scaling) terhadap tingkat akurasi kedua algoritma tersebut.

📊 Spesifikasi Data Uji
Eksperimen ini menggunakan dataset simulasi (dummy data) yang terdiri dari 500 sampel rekaman sensor mesin. Variabel independen (fitur) yang diuji meliputi:

Suhu_Mesin (Satuan Celcius, rentang puluhan)

RPM (Satuan putaran per menit, rentang ribuan)

Jarak_Tempuh (Satuan Kilometer, rentang puluhan ribu)

Variabel Dependen (Label Target): 0 = Kondisi Normal | 1 = Anomali / Butuh Servis
