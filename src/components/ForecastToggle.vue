<script setup>
defineProps({
  mode: {
    type: String,
    required: true,
  },
});
</script>

<template>
    <div class="wrap">
        <button @click="$emit('change', 'hourly')" :disabled="mode === 'hourly'">Hourly</button>
        <button @click="$emit('change', 'daily')" :disabled="mode === 'daily'">Next days</button>
        </div>
</template>

<style scoped>
.wrap {
  display: flex;
  gap: 10px;
  margin-bottom: 12px;
}

.btn {
  padding: 10px 14px;
  border-radius: 12px;
  border: 1px solid #ddd;
  background: #f7f7f7;
  cursor: pointer;
}

.btn:disabled {
  opacity: 0.6;
  cursor: default;
}
</style>
