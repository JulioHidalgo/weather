<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4">🌎 App del Clima</h1>

    <!-- Dropdown -->
    <div class="mb-4">
      <label class="form-label">Selecciona una ciudad:</label>
      <select class="form-select" v-model="selectedCity" @change="fetchWeather">
        <option v-for="city in cities" :key="city.name" :value="city">
          {{ city.name }}
        </option>
      </select>
    </div>

    <!-- Tarjetas -->
    <div class="row" v-if="weatherData">
      <!-- Hoy -->
      <div class="col-md-6 mb-4">
        <div class="card shadow text-center weather-card">
          <div class="card-body">
            <h4>{{ selectedCity.name }}</h4>
            <h5>Clima Hoy</h5>
            <p>🌡 Máx: {{ weatherData.daily.temperature_2m_max[0] }}°C</p>
            <p>❄ Min: {{ weatherData.daily.temperature_2m_min[0] }}°C</p>
          </div>
        </div>
      </div>

      <!-- Mañana -->
      <div class="col-md-6 mb-4">
        <div class="card shadow text-center weather-card">
          <div class="card-body">
            <h5>Clima Mañana</h5>
            <p>🌡 Máx: {{ weatherData.daily.temperature_2m_max[1] }}°C</p>
            <p>❄ Min: {{ weatherData.daily.temperature_2m_min[1] }}°C</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      cities: [
        { name: "Santiago (Chile)", lat: -33.45, lon: -70.66 },
        { name: "New York (EE.UU)", lat: 40.71, lon: -74.0 },
        { name: "Tokyo (Japón)", lat: 35.68, lon: 139.69 },
        { name: "London (England)", lat: 51.5, lon: -0.12 },
        { name: "Bangkok (Thailand)", lat: 13.75, lon: 100.5 },
        { name: "Lisbon (Portugal)", lat: 38.72, lon: -9.14 },
        { name: "Sydney (Australia)", lat: -33.87, lon: 151.21 },
        { name: "Wellington (New Zealand)", lat: -41.28, lon: 174.77 },
      ],
      selectedCity: null,
      weatherData: null,
    };
  },
  mounted() {
    this.selectedCity = this.cities[0];
    this.fetchWeather();
  },
  methods: {
    async fetchWeather() {
      const { lat, lon } = this.selectedCity;

      const response = await fetch(
        `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&daily=temperature_2m_max,temperature_2m_min&timezone=auto`,
      );

      this.weatherData = await response.json();
    },
  },
};
</script>

<style>
.weather-card {
  cursor: pointer;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.weather-card:hover {
  transform: translateY(-6px) scale(1.02);
  box-shadow: 0 12px 25px rgba(0, 0, 0, 0.2);
}
</style>
