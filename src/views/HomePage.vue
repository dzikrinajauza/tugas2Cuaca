<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>Prakiran Cuaca</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Prakiraan Cuaca (Jakarta)</ion-title>
        </ion-toolbar>
      </ion-header>

      <h1>Prakiraan Cuaca Per Jam (Jakarta)</h1>

      <div v-if="loading" class="status-message">Memuat data...</div>

      <div v-if="error" class="status-message error">
        {{ error }}
      </div>

      <table v-if="weatherData.length > 0">
        <thead>
          <tr>
            <th>Waktu Pengukuran</th>
            <th>Suhu</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in weatherData" :key="item.time">
            <td>{{ item.time.replace("T", " ") }}</td>
            <td>{{ item.temp }} {{ unit }}</td>
          </tr>
        </tbody>
      </table>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
// -- BAGIAN 1 : IMPORT
// Import komponen ionic Vue yang akan dibutuhkan
import {
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
} from "@ionic/vue";
// Import 'ref' untuk data reaktif dan 'onMounted' untuk menjalankan kode saat komponen dimuat
import { ref, onMounted } from "vue";
// Import axios yang sudah Anda install
import axios from "axios";

// --- BAGIAN 2: Tipe Data (TypeScript) ---
// Ini adalah praktik yang baik di TypeScript untuk mendefinisikan bentuk data kita
interface WeatherItem {
  time: string;
  temp: number;
}

// --- Bagian 3: State (Data Reaktif) ---
// 'ref' membuat variabel ini reaktif, artinya tampilan (template) akan otomatis update jika nilainya berubah
const loading = ref(true); // Status loading, defaultnya true
const error = ref<string | null>(null); // Menyimpan pesan error, defaultnya null
const unit = ref(""); // Menyimpan unit suhu (misal "°C")
const weatherData = ref<WeatherItem[]>([]); // Array kosong untuk menyimpan hasil olahan data cuaca

// --- Bagian 4: Logika/Fungsi ---
// URL API yang akan kita panggil
const apiUrl =
  "https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m";

// Fungsi utama untuk mengambil dan memproses data
const fetchData = async () => {
  try {
    // 1. Panggil API menggunakan axios
    const response = await axios.get(apiUrl);
    const data = response.data;

    // 2. Ambil data mentah dari API
    const times: string[] = data.hourly.time;
    const temperatures: number[] = data.hourly.temperature_2m;
    unit.value = data.hourly_units.temperature_2m; // Simpan unit suhunya

    // 3. Olah data: API memberikan 2 array terpisah. Kita perlu menggabungkannya
    // menjadi satu array berisi objek agar mudah ditampilkan di tabel.
    const combinedData: WeatherItem[] = times.map((time, index) => {
      return {
        time: time,
        temp: temperatures[index],
      };
    });

    // 4. Simpan data yang sudah diolah ke state 'weatherData'
    weatherData.value = combinedData;
  } catch (err: any) {
    // 5. Tangani jika terjadi error
    console.error("Gagal mengambil data:", err);
    error.value = "Gagal memuat data. Periksa koneksi internet Anda.";
  } finally {
    // 6. Apapun hasilnya (sukses/gagal), hentikan status loading
    loading.value = false;
  }
};

// --- Bagian 5: Lifecycle Hook ---
// 'onMounted' akan menjalankan fungsi 'fetchData'
// tepat setelah komponen ini selesai dimuat di layar.
onMounted(() => {
  fetchData();
});
</script>

<style scoped>
/* 'scoped' berarti CSS ini HANYA berlaku untuk komponen ini (HomePage.vue) 
  dan tidak akan mengganggu komponen lain.
*/
/* CSS yang sama dari contoh HTML sebelumnya */
h1 {
  text-align: center;
  color: #444;
  margin-top: 20px;
}
table {
  /* Dibuat 90% agar lebih pas di layar HP */
  width: 90%;
  margin: 20px auto;
  border-collapse: collapse;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  background-color: #fff;
  /* Pastikan warna teks tabel terlihat jelas
      walaupun dalam mode gelap (dark mode) Ionic.
      Anda bisa mengatur ini lebih lanjut, tapi untuk sekarang kita hardcode. 
    */
  color: #333;
}
th,
td {
  padding: 12px 15px;
  border: 1px solid #ddd;
  text-align: left;
}
th {
  /* Biru ini konsisten dengan tema default Ionic */
  background-color: #dcc793ff;
  color: white;
  font-weight: bold;
}
tr:nth-child(even) {
  background-color: #f2f2f2;
}
tr:hover {
  background-color: #e9e9e9;
}

/* Style tambahan untuk pesan status */
.status-message {
  text-align: center;
  padding: 20px;
  font-size: 1.1em;
  color: #666;
}
.status-message.error {
  color: red;
  font-weight: bold;
}
</style>
