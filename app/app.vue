<template>
  <div class="app">
    <NuxtRouteAnnouncer />
    <TresCanvas window-size>
      <TresPerspectiveCamera :position="[3, 3, 3]" :look-at="[0, 0, 0]" />
      
      <TresAmbientLight :intensity="0.5" />
      <TresDirectionalLight :position="[3, 3, 3]" :intensity="1" />
      
      <TresMesh ref="meshRef" :rotation="rotation">
        <TresBoxGeometry :args="[1, 1, 1]" />
        <TresMeshStandardMaterial :color="0x00ff00" />
      </TresMesh>
      
      <TresGridHelper :args="[10, 10]" />
    </TresCanvas>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRenderLoop } from '@tresjs/core'

const meshRef = ref()
const rotation = ref([0, 0, 0])

const { onLoop } = useRenderLoop()

onLoop(({ delta }) => {
  if (meshRef.value) {
    rotation.value[0] += delta
    rotation.value[1] += delta * 0.5
  }
})
</script>

<style>
.app {
  width: 100vw;
  height: 100vh;
  margin: 0;
  padding: 0;
}
</style>
