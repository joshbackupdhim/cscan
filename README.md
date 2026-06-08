# CSCAN Frontend Railway

Frontend statis untuk dashboard CSCAN Quantum-Safe Asset Dashboard.

## Deploy ke Railway

1. Buat repository GitHub baru, misalnya `cscan-frontend-railway`.
2. Upload semua file di folder ini ke repository tersebut.
3. Buka Railway.
4. Pilih `New Project`.
5. Pilih `Deploy from GitHub repo`.
6. Pilih repo `cscan-frontend-railway`.

Railway akan menjalankan:

```bash
npm start
```

## API Base

Saat frontend dibuka, isi kolom API Base dengan URL backend publik.

Contoh lokal:

```text
http://192.168.56.101:3001
```

Contoh Cloudflare Tunnel:

```text
https://nama-tunnel.trycloudflare.com
```

Catatan: kalau frontend sudah di Railway, IP `192.168.56.101` tidak bisa diakses dari internet. Gunakan Cloudflare Tunnel, Ngrok, atau backend publik.

## Endpoint backend yang dibutuhkan

```text
/api/cscan/summary
/api/cscan/alerts
```
