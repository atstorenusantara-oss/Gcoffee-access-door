---
name: gcoffee-firmware
description: Pengetahuan proyek Absensi Gcoffee (ESP32 + RFID ID-12LA, akses pintu, absensi, dashboard WiFi, OTA). Gunakan setiap kali mengembangkan, memperbaiki, menjelaskan, build, atau upload firmware di repo ini.
---

# Absensi Gcoffee — panduan pengembangan

Sistem akses pintu + absensi 5 karyawan untuk kedai (booth container besi/seng).
ESP32 klasik (`esp32dev`), Arduino framework, PlatformIO, C++17, LittleFS.
Pengguna berbahasa Indonesia; jawab dan tulis UI/dokumentasi dalam bahasa Indonesia.

## Hardware & pin

| Pin | Fungsi |
|---|---|
| GPIO16 | RX UART2 dari ID-12LA pin 9 (D0), 9600 8N1, satu arah |
| GPIO4 | Relay pintu, aktif LOW (HIGH saat boot) |
| GPIO15 | LED tombol, aktif LOW, menyala bersama relay |
| GPIO22 | Buzzer aktif, aktif LOW: 150 ms diterima, 800 ms ditolak |
| GPIO23 | Tombol ke GND (INPUT_PULLUP), tahan 3 detik = nyalakan ulang AP |

Reader ID-12LA 125 kHz (kartu EM4001). Serial monitor 115200, port COM10 (CH340).

## Peta file

- `src/main.cpp` — parser frame RFID (STX, 10 hex ID + 2 hex checksum XOR, ETX; frame >100 ms dibuang) → `handleValidCard()`.
- `src/admin.h` — data karyawan K001–K005 di NVS (`Preferences`, namespace `gcoffee`, key `emp1..emp5`, `pin`), relay/buzzer via `esp_timer` (tanpa `delay`), WiFi AP, WebServer, login PIN, CSRF, semua route dashboard.
- `src/attendance.h` — jam tanpa RTC (sinkron dari browser), log record 80 byte di `/events-v1.bin` (magic + checksum FNV-1a + baca-ulang verifikasi), rekap 7 hari, CSV.
- `src/attendance_logic.h` — aturan rekap murni `constexpr`; diuji `static_assert` di `src/attendance_checks.cpp` saat compile.
- `src/firmware_update.h` + `src/firmware_hash_script.h` — OTA lewat dashboard, SHA256 dihitung JS murni di browser, diverifikasi ESP32 (header image, chip id, ukuran slot 1.310.720 byte).
- `src/config.h` — `AP_PASSWORD`, `INITIAL_PIN`; **diabaikan Git, jangan pernah di-commit atau disalin ke file lain**. Template: `src/config.example.h`.
- `rfid_sederhana/` — arsip sketch Arduino IDE (hanya baca kartu). `preseferensi.md` — program referensi lama (ESP-NOW/MQTT), sumber pinout.
- `README.md` (panduan pengguna) dan `VERIFIKASI.md` (uji manual perangkat bernomor) — perbarui keduanya bila perilaku berubah.

Header `.h` berisi definisi global (bukan hanya deklarasi); hanya `main.cpp` yang boleh meng-include. File `.cpp` baru yang meng-include akan memicu multiple definition.

## Perilaku penting

- **AP `Gcoffee-Admin` selalu menyala sejak boot** (keputusan 2026-12-03, karena RFID tidak terbaca di balik pintu besi). Retry otomatis tiap 30 detik bila gagal, maks 4 klien. Tidak ada tombol/route untuk mematikan WiFi (`/stop` sengaja dihapus). Sesi login berakhir 5 menit idle (`ADMIN_IDLE_MS`); polling `/status` tidak memperpanjang sesi. Satu sesi aktif pada satu waktu.
- Login PIN 6–12 angka, kunci 60 detik setelah 5 gagal. Cookie `GCSESSION` HttpOnly SameSite=Strict; semua POST butuh `csrf`; upload firmware butuh header `X-CSRF-Token`.
- Pendaftaran kartu: pilih slot → scan dalam 60 detik → konfirmasi Simpan. Selama pendaftaran scan tidak membuka pintu. Kartu duplikat antar karyawan ditolak.
- Absensi: scan pertama = masuk, scan terakhir = perkiraan keluar, per tanggal kalender WIB. Scan ulang <10 detik = `REPEAT`, tidak dihitung. Buka manual = `MANUAL`, bukan absensi. Scan sebelum sinkron jam = epoch 0 (`BELUM_SINKRON`), tidak pernah diberi tanggal tebakan.
- LittleFS hanya diformat bila partisi benar-benar kosong. Jangan sarankan `uploadfs` / erase flash (menghapus log & NVS).
- Selama OTA: relay & buzzer dimatikan, scan diabaikan, pendaftaran dibatalkan. Tidak ada rollback otomatis.

## Kondisi lapangan

- Booth kedai berdinding/pintu besi-seng. Reader di balik pintu berlubang kecil **tidak terbaca** (logam meredam medan 125 kHz). Lubang akrilik 3×3 cm dinilai tidak cukup. Rekomendasi: reader di sisi luar dalam kotak plastik (kabel VCC/GND/D0 ke dalam), atau panel non-logam ≥12×12 cm, atau reader antena eksternal (ID-3LA). Sementara itu pintu dibuka lewat dashboard WiFi; absensi kartu belum terisi.

## Build, tes, upload

- Build: `"$USERPROFILE/.platformio/penv/Scripts/platformio.exe" run` (atau task VS Code "RFID: Build"). Pakai executable ini, bukan `pio` dari PATH.
- Tes: build menjalankan `static_assert`; `node tests/firmware_hash.test.cjs` untuk SHA256.
- Upload USB: `... run --target upload` (tutup serial monitor dulu). Atau OTA: `.pio/build/esp32dev/firmware.bin` via dashboard http://192.168.4.1.
- Build sukses ≠ lulus uji; langkah di `VERIFIKASI.md` butuh perangkat fisik. Sampaikan dengan jujur apa yang belum diuji.
- Commit hanya bila diminta; jangan sertakan `src/config.h`, `debug.log`, `*.bak`.
