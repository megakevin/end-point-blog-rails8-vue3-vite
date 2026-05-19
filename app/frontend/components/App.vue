<script>
export default {
  data() {
    return {
      message: 'Hello Rails, Vue and Vite!',
      count: 0
    }
  }
}
</script>

<template>
  <div>
    <h1>{{ message }}</h1>
  </div>

  <button @click="count++">Count is: {{ count }}</button>
</template>

<style scoped>
h1 {
  background: linear-gradient(to right, red, green, yellow);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

button {
  font-weight: bold;
}
</style>