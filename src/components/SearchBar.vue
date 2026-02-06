<script setup>
import { ref, watch } from "vue";

const emit = defineEmits(["search"]);

const query = ref("");
const suggestions = ref([]);
const isSuggestLoading = ref(false);

let debounceTimer = null;
let suppressNextSuggest = false;

async function fetchSuggestions(text) {
  const trimmed = text.trim();

  if (trimmed.length < 2) {
    suggestions.value = [];
    return;
  }

  isSuggestLoading.value = true;

  try {
    const url = `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(
      trimmed
    )}&count=5&language=en`;

    const res = await fetch(url);
    if (!res.ok) throw new Error("Suggestion request failed");

    const data = await res.json();

    suggestions.value = (data.results || []).map((r) => ({
      label: `${r.name}${r.admin1 ? ", " + r.admin1 : ""}, ${r.country}`,
      name: r.name,
    }));
  } catch (e) {
    suggestions.value = [];
  } finally {
    isSuggestLoading.value = false;
  }
}

watch(query, (newValue) => {
  clearTimeout(debounceTimer);

  debounceTimer = setTimeout(() => {
    if (suppressNextSuggest) {
      suppressNextSuggest = false;
      return;
    }
    fetchSuggestions(newValue);
  }, 300);
});

function chooseSuggestion(s) {
  suppressNextSuggest = true;
  query.value = s.name;          
  suggestions.value = [];        
  emit("search", s.name);        
}

function submit() {
  const trimmed = query.value.trim();
  if (!trimmed) return;

  suggestions.value = [];
  emit("search", trimmed);
}
</script>

<template>
  <div class="search">
    <div class="row">
      <input
        class="input"
        v-model="query"
        placeholder="Type a city..."
        @keyup.enter="submit"
        autocomplete="off"
      />
      <button class="btn" @click="submit">Search</button>
    </div>

    <ul v-if="suggestions.length" class="dropdown">
      <li
        v-for="s in suggestions"
        :key="s.label"
        class="item"
        @click="chooseSuggestion(s)"
      >
        {{ s.label }}
      </li>
    </ul>
  </div>
</template>

<style scoped>
.search {
  position: relative;
}

.row {
  display: flex;
  gap: 10px;
}

.input {
  flex: 1;
  padding: 10px 12px;
  border-radius: 12px;
  border: 1px solid #d9d9d9;
  outline: none;
}

.input:focus {
  border-color: #888;
}

.btn {
  padding: 10px 14px;
  border-radius: 12px;
  border: 1px solid #d9d9d9;
  background: #f7f7f7;
  cursor: pointer;
}

.btn:hover {
  background: #ededed;
}

.dropdown {
  margin: 10px 0 0;
  padding: 6px;
  list-style: none;
  border: 1px solid #e2e2e2;
  border-radius: 12px;
  background: white;
}

.item {
  padding: 10px;
  border-radius: 10px;
  cursor: pointer;
}

.item:hover {
  background: #f2f2f2;
}
</style>

