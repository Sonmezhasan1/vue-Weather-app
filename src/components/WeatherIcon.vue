<script setup>
const props = defineProps({
  code: { type: Number, required: true },
});

function iconForCode(code) {
  if (code === 0) return "fa-sun";
  if (code === 1 || code === 2) return "fa-cloud-sun";
  if (code === 3) return "fa-cloud";
  if (code === 45 || code === 48) return "fa-smog";
  if (code >= 51 && code <= 55) return "fa-cloud-rain";
  if (code >= 61 && code <= 65) return "fa-cloud-rain";
  if (code >= 71 && code <= 75) return "fa-snowflake";
  if (code >= 80 && code <= 82) return "fa-cloud-showers-heavy";
  if (code === 95) return "fa-bolt";
  return "fa-circle-question";
}
</script>

<template>
  <span class="icon" :title="`Weather code ${code}`">
    <i :class="['fa-solid', iconForCode(code)]" aria-hidden="true"></i>
  </span>
</template>

<style scoped>
.icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 20px;
}
</style>
