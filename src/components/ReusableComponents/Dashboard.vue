<template>
  <div class="w-full lg:p-10 p-5 font-poppins">
    <!-- Header -->
    <h1 class="text-2xl font-bold mb-4">EnerGreen Real-Time Dashboard</h1>

    <!-- Loading -->
    <div v-if="loading" class="mt-4 text-gray-600">Loading real-time data...</div>

    <!-- Data Card -->
    <div
      v-else-if="latestReading"
      class="bg-white shadow-lg rounded-2xl p-6 w-full"
    >
      <h2 class="text-xl font-semibold text-gray-800 mb-6">Latest Reading</h2>

      <!-- Metrics Grid -->
      <div
        class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4 w-full"
      >
        <div class="bg-green-50 rounded-lg p-4 shadow">
          <span class="block text-sm text-gray-500">Device ID</span>
          <span class="text-lg font-bold text-green-800">{{ latestReading.deviceId }}</span>
        </div>
        <div class="bg-blue-50 rounded-lg p-4 shadow">
          <span class="block text-sm text-gray-500">Timestamp</span>
          <span class="text-lg font-bold text-blue-800">{{ new Date(latestReading.timestamp * 1000).toLocaleString() }}</span>
        </div>
        <div class="bg-yellow-50 rounded-lg p-4 shadow">
          <span class="block text-sm text-gray-500">Voltage</span>
          <span class="text-lg font-bold text-yellow-800">{{ latestReading.voltageVolt }} V</span>
        </div>
        <div class="bg-purple-50 rounded-lg p-4 shadow">
          <span class="block text-sm text-gray-500">Current</span>
          <span class="text-lg font-bold text-purple-800">{{ latestReading.currentAmp }} A</span>
        </div>
        <div class="bg-red-50 rounded-lg p-4 shadow">
          <span class="block text-sm text-gray-500">Power</span>
          <span class="text-lg font-bold text-red-800">{{ latestReading.powerWatt }} W</span>
        </div>
        <div class="bg-indigo-50 rounded-lg p-4 shadow">
          <span class="block text-sm text-gray-500">Energy Consumed</span>
          <span class="text-lg font-bold text-indigo-800">{{ latestReading.kwhConsumed }} kWh</span>
        </div>
        <div class="bg-pink-50 rounded-lg p-4 shadow">
          <span class="block text-sm text-gray-500">Frequency</span>
          <span class="text-lg font-bold text-pink-800">{{ latestReading.frequencyHz }} Hz</span>
        </div>
        <div class="bg-teal-50 rounded-lg p-4 shadow">
          <span class="block text-sm text-gray-500">Power Factor</span>
          <span class="text-lg font-bold text-teal-800">{{ latestReading.powerFactor }}</span>
        </div>
      </div>
    </div>

    <!-- No Data -->
    <div v-else class="mt-4 text-gray-600">
      No data available yet. Please check your ESP32 connection.
    </div>
  </div>
</template>

<script>
import { db, collection, onSnapshot, query, orderBy, limit } from '../../firebase';

export default {
  name: 'EnergreenDashboard',
  data() {
    return {
      latestReading: null,
      loading: true,
      error: null,
    };
  },
  mounted() {
    this.fetchLatestReading();
  },
  methods: {
    fetchLatestReading() {
      const q = query(
        collection(db, 'devices', 'energreen_esp32_001', 'realtime_readings'),
        orderBy('timestamp', 'desc'),
        limit(1)
      );

      onSnapshot(q, (querySnapshot) => {
        this.loading = false;
        if (!querySnapshot.empty) {
          querySnapshot.forEach((doc) => {
            this.latestReading = doc.data();
          });
        } else {
          this.latestReading = null;
        }
      }, (error) => {
        this.loading = false;
        this.error = "Failed to fetch data: " + error.message;
      });
    },
  },
};
</script>
