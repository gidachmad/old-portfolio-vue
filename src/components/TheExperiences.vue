<script setup lang="ts">
import { experience } from '@/mocks/profile';
import { ref } from 'vue';

const experiences = ref(experience)
experiences.value.sort((a, b) => b.year_start - a.year_start)

function formatDate(month: number, year: number) {
  const date = new Date(year, month)
  return " " + new Intl.DateTimeFormat("en-GB", {
    month: 'short', year: 'numeric'
  }).format(date)
}

</script>

<template>
  <h3 class=" border-b-2 pb-2">Experiences</h3>
  <div class="">
  
  </div>
</template>