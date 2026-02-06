<script setup>
import { ref } from "vue";
import SearchBar from "./components/SearchBar.vue";
import WeatherDisplay from "./components/WeatherDisplay.vue";
import LoadingState from "./components/LoadingState.vue";
import ErrorMessage from "./components/ErrorMessage.vue";
import ForecastToggle from "./components/ForecastToggle.vue";
import ForecastList from "./components/ForecastList.vue";

const searchedCity = ref("");
const isLoading = ref(false);
const error = ref("");
const forecastMode = ref("hourly");
const hourlyForecast = ref([]);
const dailyForecast = ref([]);

const weather = ref(null);

async function geocodeCity(city) {
  const url = `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(
    city
  )}&count=1&language=en`;

  const res = await fetch(url);
  if (!res.ok) throw new Error("Geocoding request failed");

  const data = await res.json();
  if (!data.results || data.results.length === 0) {
    throw new Error("City not found");
  }

  return data.results[0]; 
}

async function fetchCurrentWeather(latitude, longitude) {
  const url = `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&timezone=auto&current=temperature_2m,apparent_temperature,weather_code,wind_speed_10m&hourly=temperature_2m&forecast_days=7&daily=temperature_2m_max,temperature_2m_min`;

  const res = await fetch(url);
  if (!res.ok) throw new Error("Weather request failed");

  return await res.json();
}

async function handleSearch(city) {
  hourlyForecast.value = [];
  dailyForecast.value = [];
  searchedCity.value = city;
  isLoading.value = true;
  error.value = "";
  weather.value = null;

  try {
    const place = await geocodeCity(city);
    const weatherJson = await fetchCurrentWeather(
      place.latitude,
      place.longitude
    );

    const nowMs = Date.parse(weatherJson.current.time);

    const safeStart = weatherJson.hourly.time.findIndex((t) => Date.parse(t) >= nowMs);

    const start = safeStart === -1 ? 0 : safeStart;

    const times = weatherJson.hourly.time.slice(start, start + 24);
    const temps = weatherJson.hourly.temperature_2m.slice(start, start + 24);
    hourlyForecast.value = times.map((time, i) => ({
      time,
      temp: temps[i],
    }));

    dailyForecast.value = weatherJson.daily.time.map((d, i) => ({
      date: d,
      min: weatherJson.daily.temperature_2m_min[i],
      max: weatherJson.daily.temperature_2m_max[i],
    }));

    weather.value = {
      placeName: `${place.name}, ${place.country}`,
      temperature: weatherJson.current.temperature_2m,
      feelsLike: weatherJson.current.apparent_temperature,
      wind: weatherJson.current.wind_speed_10m,
      code: weatherJson.current.weather_code,
      time: weatherJson.current.time,
    };
  } catch (e) {
    error.value = e.message || "Something went wrong";
  } finally {
    isLoading.value = false;
  }
}
</script>

<template>
  <div class="page">
    <div class="container">
      <h1 class="title">Weather App</h1>

      <div class="card">
        <SearchBar @search="handleSearch" />
      </div>

      <LoadingState v-if="isLoading" />
      <ErrorMessage v-if="error" :message="error" />

      <WeatherDisplay v-if="weather" :weather="weather" />

      <div v-if="weather" class="card">
        <ForecastToggle
          :mode="forecastMode"
          @change="forecastMode = $event"
        />
        <ForecastList
          :mode="forecastMode"
          :hourly="hourlyForecast"
          :daily="dailyForecast"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  padding: 32px 16px;
  display: flex;
  justify-content: center;
}

.container {
  width: 100%;
  max-width: 900px;
}

.title {
  margin: 0 0 16px;
  font-size: 28px;
  font-weight: 700;
}

.card {
  border-radius: 16px;
  padding: 16px;
  margin: 12px 0;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
  background: white;
}
</style>
