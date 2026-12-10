<script setup lang="ts">
import { EvChart } from '@wil-works/evoke-charts'
import '@wil-works/evoke-charts/styles'
import { computed } from 'vue'
import type { RadarRow } from '../datasets'

const props = defineProps<{ data: RadarRow[], dark: boolean }>()

const options = computed(() => ({
  type: 'radar',
  radarIndicators: props.data.map(row => ({ name: row.subject, max: 150 })),
  radarSeries: [
    { name: 'Desktop', data: props.data.map(row => row.desktop), area: true },
    { name: 'Mobile', data: props.data.map(row => row.mobile), area: true },
  ],
  tooltip: { show: true, trigger: 'hover', showAllSeries: true },
  legend: { show: true, position: 'top' },
  theme: { backgroundColor: 'transparent' },
}))
</script>

<template>
  <div style="height: 300px">
    <EvChart
      :options="options"
      height="300"
    />
  </div>
</template>
