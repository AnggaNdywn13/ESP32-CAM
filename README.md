# ESP32-CAM Live Stream & Kontrol Kamera

Program ini digunakan untuk menjalankan modul kamera **AI Thinker ESP32-CAM** dengan antarmuka web lokal (`port 80` untuk halaman kontrol dan `port 81` untuk *MJPEG stream*), pengaturan WiFi lewat **WiFiManager**, akses nama lokal **mDNS**, serta kontrol flash LED dan orientasi gambar[cite: 14].

---

## Fitur Utama
* **Live Streaming Kamera:** Menampilkan *stream* video langsung melalui endpoint `/stream` di port `81`[cite: 14].
* **Kontrol Flash LED Aman:** Menyalakan atau mematikan flash LED (GPIO `4`) dari halaman web, dengan batas waktu otomatis mati setelah `15 detik` (`FLASH_MAX_MS`) agar tidak terlalu panas[cite: 14].
* **Atur Tampilan Gambar:** Mendukung *Mirror* (`hmirror`), *Flip* (`vflip`), putar sudut (`-180°` sampai `180°`, tombol `-90°`, `+90°`, `0°`), sembunyikan panel di mode *landscape*, dan *fullscreen*[cite: 14].
* **WiFiManager & Portal Ganti Hotspot:** Tersambung otomatis ke WiFi tersimpan, atau membuka portal pengaturan jika belum terhubung maupun saat tombol **Ganti Hotspot** (`/wifi-portal`) ditekan[cite: 14].
* **Akses mDNS:** Mendukung alamat lokal `http://Taksaka_Cam.local` selama perangkat berada di jaringan yang sama dan mendukung mDNS[cite: 14].

---

## Konfigurasi Jaringan & Akses
| Parameter | Nilai di Kode | Keterangan |
| :--- | :--- | :--- |
| **AP Darurat / Portal** | `ESP32CAM-Angga` | Nama WiFi saat mode portal setup aktif |
| **Password AP** | `spiderman` | Kata sandi portal WiFiManager |
| **Hostname mDNS** | `Taksaka_Cam` | Akses melalui `http://Taksaka_Cam.local` |
| **Port Web UI** | `80` | Halaman utama kontrol (`/`) dan endpoint `/control`, `/wifi-portal` |
| **Port Video Stream** | `81` | Alamat *stream* `http://<IP_atau_host>:81/stream`[cite: 14] |

---

## Pinout Singkat (AI Thinker ESP32-CAM)
| Fungsi | Pin GPIO |
| :--- | :--- |
| **Flash LED** | GPIO `4` |
| **Kamera SCCB (I2C)** | SDA = GPIO `26`, SCL = GPIO `27` |
| **Kamera Data & Sync** | `XCLK` `0`, `PCLK` `22`, `VSYNC` `25`, `HREF` `23`, `PWDN` `32` |
| **Kamera Data D0–D7** | `Y2` `5`, `Y3` `18`, `Y4` `19`, `Y5` `21`, `Y6` `36`, `Y7` `39`, `Y8` `34`, `Y9` `35`[cite: 14] |

---

## Library Arduino IDE
* `esp_camera` (bawaan paket *board* ESP32)
* `WiFiManager`
* `ESPmDNS` (bawaan paket *board* ESP32)
* `esp_http_server` (bawaan paket *board* ESP32)[cite: 14]

---

## Cara Pakai
1. Buka kode di **Arduino IDE**, lalu pilih *board* **AI Thinker ESP32-CAM** dan *port* yang sesuai[cite: 14].
2. *Upload* program ke ESP32-CAM (pastikan PSRAM aktif pada pengaturan *board* jika modul mendukung PSRAM)[cite: 14].
3. Jika belum terhubung ke jaringan WiFi/hotspot, sambungkan HP/laptop ke WiFi **`ESP32CAM-Angga`** (`spiderman`) lalu atur jaringan tujuan di portal[cite: 14].
4. Buka browser dan akses `http://Taksaka_Cam.local` atau alamat IP ESP32-CAM yang tampil di *Serial Monitor* (`115200` baud)[cite: 14].
5. Gunakan tombol di panel kontrol untuk menyalakan flash, memutar/membalik gambar, masuk *fullscreen*, atau mengganti hotspot[cite: 14].
