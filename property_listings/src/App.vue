<script setup>
import Cards from '@/components/Cards.vue'
import Header from '@/components/Header.vue'
import { properties} from '@/data/info.js'
import { ref, computed } from 'vue'

const searchQuery = ref('')
const sortOrder = ref('asc')

const filteredProperties = computed(() => {
  let filtered = properties.filter(p =>
    p.title.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
    (p.location && p.location.toLowerCase().includes(searchQuery.value.toLowerCase()))
  )

  filtered.sort((a, b) => {
    return sortOrder.value === 'asc' ? a.price - b.price : b.price - a.price
  })

  return filtered
})

function handleSearch(query) {
  searchQuery.value = query
}

function handleSort(order) {
  sortOrder.value = order
}
</script>

<template>

  <Header 
  @updateSearch="handleSearch" @updateSort="handleSort" 
  />

  <div id="app_container">
    <Cards
      v-for="property in filteredProperties"
      :key="property.id"
      :property="property"
    />
  </div>
</template>

<style scoped>
#app_container{
  max-width: 100%;
  padding: 20px;
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
}

@media (max-width: 768px) {
  #app_container {
  padding: 10px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  }
}
</style>