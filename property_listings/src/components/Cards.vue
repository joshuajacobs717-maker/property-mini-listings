<script setup>
defineProps({
  property: Object
})
</script>

<template>

  <div id="card">
    <img id="property_image" :src="property.image" />

    <div id="details">
      <h1>R{{ property.price.toLocaleString() }}</h1>
      <h2>{{ property.title }}</h2>
      <p>{{ property.description }}</p>
      <p>{{ property.location }}</p>

      <div id="icons">
        <p><img :src="property.icons.beds"/>{{ property.amount.beds }}</p>
        <p><img :src="property.icons.baths" />{{ property.amount.baths }}</p>
        <p><img :src="property.icons.size" />{{ property.amount.size }}m²</p>
      </div>

      <button>{{ property.buttonText }}</button>
    </div>
  </div>
</template>

<style scoped>
#property_image{
  height: 200px;
  width: 300px;

}
#icons{
  display: flex;
  gap: 10px; 
  align-items: center;
}
#card{
  margin-top: 20px;
  margin-bottom: 20px;
  background-color: #101010;
  text-align: center;
  margin-left: 10px;
  margin-right: 10px;
  padding: 10px;
  border-radius: 3px;
  color: #ffffff
}

#card:hover{
  animation: pulse  1s ease-in-out;

}

button{
  border: none;
  border-radius: 5px;
  padding: 15px;
  background-color: #1eadff;
  color: #000000;
}

button:hover{
  background-color: #13618f;
  color: #ffffff;
}


@keyframes pulse{
  0%{transform: scale(1);}
  50%{transform: scale(1.05);}
  100%{transform: scale(1)}
}
</style>
