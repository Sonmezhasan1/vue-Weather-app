<script setup>
defineProps({
  mode: { type: String, required: true },
  hourly: { type: Array, required: true },
  daily: { type: Array, required: true },
});

function formatHour(dateTime) {
  // "2026-02-05T17:00" -> "17:00"
  return dateTime.slice(11, 16);
}

function formatDay(weatherDate) {
  // "2026-02-05" -> "05 Feb 2026"
  const date = new Date(`${weatherDate}T00:00`);
  if (Number.isNaN(date.getTime())) return weatherDate;
  return date.toLocaleDateString("en-GB", {
    day: "2-digit",
    month: "short",
    year: "numeric",
  });
}
</script>


<template>
  <div v-if="mode === 'hourly'">
    <h3 class="heading">Next 24 hours</h3>
    <div class="scroll">
      <div v-for="item in hourly" :key="item.time" class="pill">
        <div class="time">{{ formatHour(item.time) }}</div>
        <div class="temp">{{ item.temp }}°</div>
      </div>
    </div>
  </div>

  <div v-else>
    <h3 class="heading">Next days</h3>
    <div class="days">
      <div v-for="item in daily" :key="item.date" class="dayRow">
        <div class="date">{{ formatDay(item.date) }}</div>
        <div class="range">{{ item.min }}° / {{ item.max }}°</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.heading {
  margin: 10px 0;
  font-size: 16px;
  font-weight: 700;
}

.scroll {
  display: flex;
  gap: 10px;
  overflow-x: auto;
  padding: 6px 2px 10px;
}

.pill {
  min-width: 90px;
  border: 1px solid #eee;
  border-radius: 14px;
  padding: 10px;
  text-align: center;
  background: #fafafa;
  flex: 0 0 auto; 
}

.time {
  font-size: 12px;
  opacity: 0.7;
}

.temp {
  margin-top: 6px;
  font-size: 18px;
  font-weight: 700;
}

.days {
  display: grid;
  gap: 10px;
}

.dayRow {
  display: flex;
  justify-content: space-between;
  border: 1px solid #eee;
  border-radius: 14px;
  padding: 10px 12px;
  background: #fafafa;
}

.date {
  font-weight: 700;
}

.range {
  opacity: 0.85;
}
</style>
