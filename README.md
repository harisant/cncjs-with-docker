# CNCjs dengan Docker Compose

Konfigurasi Docker Compose untuk menjalankan [CNCjs](https://hub.docker.com/r/cncjs/cncjs/).

## Persiapan

1. Salin file `.env.example` menjadi `.env`:
   ```bash
   cp .env.example .env
   ```
2. Sesuaikan nilai di `.env` bila diperlukan:
   - `CNCJS_VERSION`: Versi tag image Docker CNCjs (default: `v1.14.2`).
   - `CNCJS_PORT`: Port host untuk mengakses antarmuka web CNCjs (default: `8000`).
   - `FILEBROWSER_PORT`: Port host untuk mengakses web UI pengelola file (default: `8080`).
   - `USB_DEVICE`: Path perangkat serial USB di host Linux (default: `/dev/ttyUSB0`, bisa diganti misalnya ke `/dev/ttyACM0`).

## Cara Menjalankan

Jalankan container di background:
```bash
docker compose up -d
```

Akses antarmuka web melalui browser:
- **CNCjs**: `http://localhost:8000` *(sesuaikan dengan `CNCJS_PORT`)*
- **File Manager (Filebrowser)**: `http://localhost:8080` *(sesuaikan dengan `FILEBROWSER_PORT`; login default: `admin` / `admin`)*

## Perintah Lainnya

- **Melihat log**:
  ```bash
  docker compose logs -f
  ```
- **Menghentikan container**:
  ```bash
  docker compose down
  ```
- **Memperbarui versi image** (setelah mengubah `CNCJS_VERSION` di `.env`):
  ```bash
  docker compose pull && docker compose up -d
  ```

## Catatan

- **Folder Watch**: Direktori `./watch` di host terhubung ke `/root/watch` di dalam container untuk menyimpan atau membaca file G-code.
- **Akses USB Serial**: Konfigurasi `devices` di `docker-compose.yml` ditujukan untuk host **Linux**. Di **macOS / Windows** (Docker Desktop), passthrough perangkat USB serial langsung ke container tidak didukung oleh VM Docker Desktop.
