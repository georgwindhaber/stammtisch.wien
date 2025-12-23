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
const shuffleCounter = ref(0)
const lastShuffle = ref<null | Date>(null)

const shuffleList = () => {
  shuffledMembers.value = members.value
    .map((value) => ({ value, sort: Math.random() }))
    .sort((a, b) => a.sort - b.sort)
    .map(({ value }) => value)

  shuffleCounter.value++
  lastShuffle.value = new Date()
}

const removeMember = (member: string) => {
  members.value = members.value.filter((m) => m !== member)
}

const newItem = ref('')
const addItem = () => {
  members.value.push(newItem.value)
  newItem.value = ''
}
</script>

<template>
  <main class="p-4 md:p-8 w-full">
    <h1 class="text-2xl text-primary font-bold">stammtisch.wien</h1>

    <section class="flex flex-col gap-3">
      <h2 class="text-xl text-secondary font-bold">List randomizer</h2>
      <div class="flex gap-8">
        <ul>
          <li v-for="member in members" :key="member">
            <button @click="removeMember(member)">x</button>

            {{ member }}
          </li>
        </ul>
        <ul>
          <li v-for="member in shuffledMembers" :key="member">
            {{ member }}
          </li>
        </ul>
      </div>

      <div>
        <form @submit.prevent="addItem">
          <input placeholder="Item..." v-model="newItem" />

          <button
            class="bg-secondary-container text-on-secondary-container rounded-full px-4 py-2 font-semibold"
            type="submit"
          >
            Add item
          </button>
        </form>
      </div>

      <div class="flex gap-4 items-center">
        <button
          class="bg-primary-container rounded-full px-4 py-2 font-semibold"
          @click="shuffleList"
        >
          Shuffle
        </button>
        <span class="text-on-surface-variant/60"> Shuffled times: {{ shuffleCounter }} </span>
        <span class="text-on-surface-variant/60">
          Last shuffle: {{ lastShuffle ? lastShuffle.toLocaleTimeString() : 'Not shuffled yet' }}
        </span>
      </div>
    </section>
  </main>
</template>

<style scoped></style>
