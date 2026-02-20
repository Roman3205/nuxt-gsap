<template>
  <div class="grid">
    <div v-for="item in items" :key="item" class="box">{{ item }}</div>
  </div>

  <button @click="shuffle">Shuffle</button>
</template>

<script setup>
import { ref } from 'vue'
import { gsap } from 'gsap'
import Flip from 'gsap/Flip'

gsap.registerPlugin(Flip)

const items = ref(['A', 'B', 'C', 'D', 'E'])

const shuffle = async () => {
  const state = Flip.getState('.box')
  
  items.value = gsap.utils.shuffle([...items.value])
  await nextTick()
  Flip.from(state, {
    duration: 0.3,
    stagger: 0.1,
    ease: 'power1.inOut',
  })
}
</script>

<style scoped>
.grid {
  display: flex;
  gap: 10px;
}
.box {
  width: 50px;
  height: 50px;
  background: #4f46e5;
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 8px;
  font-weight: bold;
}
button {
  margin-top: 1rem;
}
</style>
