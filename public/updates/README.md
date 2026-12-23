# Update Online POS Profesional

Folder ini berisi paket update aplikasi POS yang diunduh aplikasi lewat
`Pengaturan > Periksa Update`.

URL yang dipakai aplikasi:

    https://cendratama.com/updates/version.json
    https://cendratama.com/updates/pos-app-<versi>-build-<build>.zip

## Isi manifest (version.json)

    {
      "app_name": "POS Profesional",
      "version": "1.0.0",
      "build": 1,
      "url": "pos-app-1.0.0-build-1.zip",
      "sha256": "...",
      "notes": "Catatan rilis",
      "date": "2026-12-23"
    }

Aplikasi membandingkan **nomor build** dulu. Build di manifest harus lebih
besar dari build terpasang supaya update ditawarkan.

## Cara merilis build baru

1. Buka `E:\GITHUB\pos_app-python\app_version.py`.
2. Naikkan `APP_BUILD` (mis. 1 -> 2). Naikkan `APP_VERSION` hanya untuk
   rilis besar.
3. Jalankan di folder aplikasi:

        .venv\Scripts\python.exe scripts\make_release.py "Catatan rilis"

4. Salin paket + manifest ke folder ini:

        .venv\Scripts\python.exe scripts\upload_release.py --release "E:\GITHUB\cendra\public\updates"

5. Cek di aplikasi: Pengaturan > Periksa Update.

Paket lama boleh dibiarkan. Aplikasi hanya memakai manifest terbaru.
