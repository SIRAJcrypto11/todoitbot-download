# TodoitBot untuk Windows

TodoitBot adalah aplikasi chat untuk menjalankan tim bot AI di komputer sendiri. Data dan percakapan tersimpan di laptop kamu.

## Download

[Download TodoitBot-Setup.exe](https://github.com/SIRAJcrypto11/todoitbot-download/releases/latest/download/TodoitBot-Setup.exe) (Windows 10/11 64-bit, sekitar 259 MB)

## Cara pasang

1. Download `TodoitBot-Setup.exe` dari link di atas.
2. Klik dua kali file-nya. Instalasi jalan otomatis, tidak perlu admin, tidak perlu pasang Node, git, atau npm.
3. Kalau muncul layar biru Windows SmartScreen ("Windows protected your PC"), klik More info lalu Run anyway. Peringatan ini muncul karena aplikasinya belum ditandatangani sertifikat.
4. Setelah selesai, TodoitBot terbuka sendiri. Shortcut ada di Desktop dan Start Menu dengan nama TodoitBot.

## Pertama kali dibuka

1. Ikuti layar sambutan TodoitBot.
2. Pilih Connect an AI, pilih penyedia AI, lalu masuk dengan akunnya atau pakai kunci API milikmu sendiri, sesuai pilihan yang muncul di layar.
3. Kamu bisa pakai SNISHOP AI dari saldo SNISHOP tanpa API key, atau pakai kunci API milikmu sendiri. Kunci milikmu hanya disimpan di komputer kamu.

## Cek keaslian file (opsional)

Buka PowerShell di folder download, lalu jalankan:

```
Get-FileHash .\TodoitBot-Setup.exe -Algorithm SHA256
```

Hasilnya harus sama dengan:

```
d9952538e39b0c9c84b11fc6a7d34f523b1f80e52eda178f5f82306900d29671
```

## Lisensi

TodoitBot dibangun di atas [OpenMausBot](https://github.com/milind-soni/OpenMausBot) karya Milind Soni dan kontributor OpenMausBot, dengan Lisensi Apache 2.0. Lihat [LICENSE](LICENSE) dan [NOTICE](NOTICE).
