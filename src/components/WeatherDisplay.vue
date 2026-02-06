<script setup>
import WeatherIcon from "./WeatherIcon.vue";

defineProps({
  weather: { type: Object, required: true },
});

function codeToText(code) {
  const map = {
    0: "Clear sky",
    1: "Mainly clear",
    2: "Partly cloudy",
    3: "Overcast",
    45: "Fog",
    48: "Rime fog",
    51: "Light drizzle",
    53: "Drizzle",
    55: "Heavy drizzle",
    61: "Slight rain",
    63: "Moderate rain",
    65: "Heavy rain",
    71: "Slight snow",
    73: "Snow",
    75: "Heavy snow",
    80: "Rain showers",
    81: "Heavy showers",
    82: "Violent showers",
    95: "Thunderstorm",
  };

  return map[code] ?? `Unknown (code ${code})`;
}
</script>

<template>
  <div class="card">
    <h2 class="place">{{ weather.placeName }}</h2>
    <div class="grid">
      <div class="stat">
        <div class="label">Temp</div>
        <div class="value">{{ weather.temperature }}°C</div>
      </div>
      <div class="stat">
        <div class="label">Feels</div>
        <div class="value">{{ weather.feelsLike }}°C</div>
      </div>
      <div class="stat">
        <div class="label">Wind</div>
        <div class="value">{{ weather.wind }} km/h</div>
      </div>
      <div class="stat">
        <div class="label">Condition</div>
        <div class="value condition">
          <WeatherIcon :code="weather.code" />
          <span>{{ codeToText(weather.code) }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card {
  border-radius: 16px;
  padding: 16px;
  margin: 12px 0;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
  background: white;
}

.place {
  margin: 0 0 12px;
  font-size: 20px;
  font-weight: 700;
}

.grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

.stat {
  border: 1px solid #eee;
  border-radius: 14px;
  padding: 12px;
}

.label {
  font-size: 12px;
  opacity: 0.7;
}

.value {
  font-size: 16px;
  font-weight: 700;
  margin-top: 4px;
}

.condition {
  display: flex;
  align-items: center;
  gap: 8px;
}
</style>
