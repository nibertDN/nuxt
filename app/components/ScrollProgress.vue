<script setup lang="ts">
const progress = ref(0)

const updateProgress = () => {
  const totalHeight = document.documentElement.scrollHeight - window.innerHeight
  progress.value = totalHeight > 0 ? (window.scrollY / totalHeight) * 100 : 0
}

onMounted(() => {
  updateProgress()
  window.addEventListener('scroll', updateProgress, { passive: true })
  window.addEventListener('resize', updateProgress)
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', updateProgress)
  window.removeEventListener('resize', updateProgress)
})
</script>

<template>
  <div class="scroll-progress" :style="{ width: `${progress}%` }" aria-hidden="true" />
</template>

<style scoped>
.scroll-progress {
  position: fixed;
  inset: 0 auto auto 0;
  z-index: 1100;
  height: 3px;
  background: linear-gradient(90deg, var(--accent), #7dd3fc);
  border-radius: 999px;
}
</style>
