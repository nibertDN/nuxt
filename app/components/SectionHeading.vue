<script setup lang="ts">
const props = defineProps<{
  eyebrow: string
  title: string
  description: string
}>()
</script>

<template>
  <div class="section-heading reveal">
    <p class="eyebrow">{{ props.eyebrow }}</p>
    <h2>{{ props.title }}</h2>
    <p class="description">{{ props.description }}</p>
  </div>
</template>

<style scoped>
.section-heading {
  max-width: 700px;
  margin-bottom: 2rem;
}

.eyebrow {
  margin: 0 0 0.5rem;
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.24em;
  text-transform: uppercase;
  color: var(--accent);
}

h2 {
  margin: 0 0 0.75rem;
  font-size: clamp(1.75rem, 3vw, 2.35rem);
  color: var(--text);
}

.description {
  margin: 0;
  font-size: 1rem;
  line-height: 1.7;
  color: var(--muted);
}
</style>
