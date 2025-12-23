<script setup lang="ts">
import { ref } from 'vue'

const theme = localStorage.getItem('theme')
if (theme) {
  document.documentElement.setAttribute('data-theme', theme)
}

const members = ref(
  ['Nico', 'Chrisi', 'Christoph', 'Simon', 'Oliver', 'Georg'].sort((a, b) => (a < b ? -1 : 1)),
)

const shuffledMembers = ref<null | Array<string>>(null)

const shuffleList = () => {
  shuffledMembers.value = members.value
    .map((value) => ({ value, sort: Math.random() }))
    .sort((a, b) => a.sort - b.sort)
    .map(({ value }) => value)
}
</script>

<template>
  <main class="p-4 md:p-8">
    <h1 class="text-2xl text-primary font-bold">stammtisch.wien</h1>

    <section class="flex flex-col gap-3">
      <h2 class="text-xl text-secondary font-bold">List randomizer</h2>
      <div class="flex gap-4">
        <ul>
          <li v-for="member in members" :key="member">
            {{ member }}
          </li>
        </ul>
        <ul>
          <li v-for="member in shuffledMembers" :key="member">
            {{ member }}
          </li>
        </ul>
      </div>
      <button
        class="bg-primary-container rounded-full px-4 py-2 font-semibold"
        @click="shuffleList"
      >
        Shuffle
      </button>
    </section>
  </main>
</template>

<style scoped></style>
