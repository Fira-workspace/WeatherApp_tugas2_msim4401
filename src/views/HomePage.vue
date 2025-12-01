<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Aplikasi Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Cuaca Jakarta</ion-title>
        </ion-toolbar>
      </ion-header>

      <!-- Loading State -->
      <div v-if="loading" class="ion-text-center ion-padding">
        <ion-spinner name="crescent"></ion-spinner>
        <p>Memuat data cuaca...</p>
      </div>

      <!-- Error State -->
      <div v-else-if="error" class="ion-text-center ion-padding">
        <ion-icon :icon="alertCircle" size="large"></ion-icon>
        <p>Gagal memuat data: {{ error }}</p>
        <ion-button @click="fetchWeatherData">Coba Lagi</ion-button>
      </div>

      <!-- Data Display -->
      <div v-else>
        <ion-card>
          <ion-card-header>
            <ion-card-title>Data Cuaca Jakarta</ion-card-title>
            <ion-card-subtitle>
              Latitude: -6.2, Longitude: 106.8
            </ion-card-subtitle>
          </ion-card-header>
          
          <ion-card-content>
            <ion-list>
              <ion-item-sliding v-for="(item, index) in weatherData" :key="index">
                <ion-item>
                  <ion-label>
                    <h2>{{ formatTime(item.time) }}</h2>
                    <p>Suhu: {{ item.temperature }}°C</p>
                  </ion-label>
                </ion-item>
              </ion-item-sliding>
            </ion-list>
            
            <ion-note class="ion-margin-top">
              Menampilkan {{ Math.min(weatherData.length, 10) }} dari {{ weatherData.length }} data
            </ion-note>
          </ion-card-content>
        </ion-card>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { 
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent, 
  IonCard, IonCardHeader, IonCardTitle, IonCardSubtitle, 
  IonCardContent, IonList, IonItem, IonLabel, IonSpinner,
  IonButton, IonNote, IonIcon, IonItemSliding 
} from '@ionic/vue';
import { ref, onMounted } from 'vue';
import axios from 'axios';
import { alertCircle } from 'ionicons/icons';

// State management
const loading = ref(true);
const error = ref('');
const weatherData = ref<{time: string; temperature: number}[]>([]);

// Format waktu menjadi lebih readable
const formatTime = (timeString: string) => {
  const date = new Date(timeString);
  return date.toLocaleString('id-ID', {
    weekday: 'long',
    year: 'numeric',
    month: 'long',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  });
};

// Fetch data dari API
const fetchWeatherData = async () => {
  try {
    loading.value = true;
    error.value = '';
    
    const response = await axios.get(
      'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
    );

    const { time, temperature_2m } = response.data.hourly;
    
    // Map data ke format yang diinginkan
    weatherData.value = time.map((t: string, index: number) => ({
      time: t,
      temperature: temperature_2m[index]
    })).slice(0, 10); // Ambil hanya 10 data pertama

  } catch (err) {
    error.value = 'Gagal mengambil data dari API';
    console.error('Error fetching weather data:', err);
  } finally {
    loading.value = false;
  }
};

// Lifecycle hook
onMounted(() => {
  fetchWeatherData();
});
</script>

<style scoped>
ion-card {
  margin: 16px;
}

ion-spinner {
  margin: 20px auto;
}

ion-note {
  display: block;
  text-align: center;
  color: var(--ion-color-medium);
}
</style>