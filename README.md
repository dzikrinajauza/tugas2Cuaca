# Tugas 2 - Aplikasi Prakiraan Cuaca (tugas2Cuaca)

Aplikasi frontend sederhana yang menampilkan data prakiraan cuaca per jam untuk wilayah Jakarta, dengan memanfaatkan API publik dari [Open-Meteo](https://open-meteo.com/).

## 📋 Deskripsi

Aplikasi ini dibuat menggunakan **Ionic Vue** untuk memenuhi tugas praktikum pengambilan dan penampilan data dari API online. Aplikasi mengambil data cuaca dalam format JSON dari Open-Meteo API, lalu menampilkannya dalam bentuk tabel yang mudah dibaca.

## 🌐 Sumber Data (API)

Aplikasi ini mengonsumsi data dari endpoint berikut:

```
https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m
```

API tersebut mengembalikan data prakiraan cuaca per jam untuk koordinat Jakarta (lat -6.2, lon 106.8), khususnya suhu udara (`temperature_2m`).

### Field yang ditampilkan
| Field | Keterangan |
|---|---|
| `time` | Waktu pengukuran |
| `temperature_2m` | Suhu udara per jam (°C) |

## ✨ Fitur

- Mengambil data cuaca secara otomatis saat aplikasi dimuat (`onMounted`)
- Menampilkan status **loading** saat data sedang diambil
- Menampilkan pesan **error** jika gagal mengambil data (misalnya koneksi internet bermasalah)
- Data ditampilkan dalam bentuk **tabel** (waktu & suhu) agar mudah dibaca
- Tampilan responsif dan mengikuti tema Ionic

## 🛠️ Teknologi yang Digunakan

- [Ionic Framework](https://ionicframework.com/) (Vue)
- [Vue 3](https://vuejs.org/) (Composition API + `<script setup>`)
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vitejs.dev/) sebagai build tool
- [Axios](https://axios-http.com/) untuk request HTTP
- [Capacitor](https://capacitorjs.com/) (opsional, untuk build ke Android/iOS)
- Cypress & Vitest (bawaan template, untuk testing)

## 📂 Struktur Proyek

```
tugas2Cuaca/
├── public/               # Aset statis
├── src/
│   ├── views/
│   │   └── HomePage.vue  # Halaman utama - berisi logika fetch & tampilan data cuaca
│   ├── router/           # Konfigurasi routing
│   ├── theme/            # Variabel tema Ionic
│   ├── App.vue           # Root komponen
│   └── main.ts           # Entry point aplikasi
├── tests/                # Unit & e2e test (bawaan template)
├── capacitor.config.ts   # Konfigurasi Capacitor (mobile build)
├── vite.config.ts        # Konfigurasi Vite
└── package.json
```

> Sebagian besar file di root proyek (konfigurasi ESLint, TypeScript, Capacitor, Cypress, dll.) merupakan hasil scaffolding otomatis dari template Ionic Vue, bukan dibuat manual. Logika utama tugas ini seluruhnya berada di `src/views/HomePage.vue`.

## 🚀 Cara Menjalankan

1. **Clone repository**
   ```bash
   git clone https://github.com/dzikrinajauza/tugas2Cuaca.git
   cd tugas2Cuaca
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Jalankan aplikasi (mode development)**
   ```bash
   npm run dev
   ```
   Aplikasi akan berjalan di `http://localhost:5173` (atau port lain sesuai output terminal).

4. **Build untuk production** (opsional)
   ```bash
   npm run build
   ```

## 🧪 Testing (opsional)

```bash
npm run test:unit   # Menjalankan unit test dengan Vitest
npm run test:e2e    # Menjalankan e2e test dengan Cypress
```

## 👤 Author

[Dzikrina Jauza Hasna] Front-End | [dzikrinajauza@gmail.com] · 🔗 https://www.linkedin.com/in/dzikrinajauza/ ·
