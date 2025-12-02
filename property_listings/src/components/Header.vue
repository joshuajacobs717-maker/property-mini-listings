<script setup>
import { ref, watch } from "vue";

const emit = defineEmits(["updateSearch", "updateSort"]);

const searchQuery = ref("");
const sortOrder = ref("asc");

watch(searchQuery, (newVal) => {
  emit("updateSearch", newVal);
});

function toggleSort() {
  sortOrder.value = sortOrder.value === "asc" ? "desc" : "asc";
  emit("updateSort", sortOrder.value);
}
</script>

<template>
  <div id="header_container">
    <input
    id="search_input"
      v-model="searchQuery"
      type="text"
      placeholder="Search by title or location..."
    />
    <button @click="toggleSort" id="sort_button">
      Sort by Price: {{ sortOrder === "asc" ? "Low → High" : "High → Low" }}
    </button>
  </div>
</template>

<style scoped>
#header_container{
  display: flex;
  margin: 20px;
  gap: 5px;
  flex-wrap: wrap;
  justify-content: center;
  background-color: #101010;
  padding: 10px;
  border-radius: 8px;
}

#search_input{
  flex: 1;
  padding: 10px;
  border-radius: 5px;
  border: 1px solid #ccc;
}

#sort_button{
  padding: 10px;
  border: none;
  border-radius: 5px;
  background-color: #1eadff;
  color: #000;
  cursor: pointer;
}

#sort_button:hover{
  background-color: #13618f;
  color: #fff;
}
</style>
