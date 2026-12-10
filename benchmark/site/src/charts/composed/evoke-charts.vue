<script setup lang="ts">
import { EvChart } from '@wil-works/evoke-charts'
import '@wil-works/evoke-charts/styles'
import { computed } from 'vue'
import type { LineRow } from '../line/data'

const props = defineProps<{ data: LineRow[], dark: boolean }>()

const options = computed(() => ({
  type: 'mixed',
  labels: props.data.map(row => row.month),
  series: [
    { name: 'Desktop', data: props.data.map(row => row.desktop), chartType: 'bar' },
    { name: 'Mobile', data: props.data.map(row => row.mobile), chartType: 'line', smooth: true, showSymbol: false },
    { name: 'Tablet', data: props.data.map(row => row.tablet), chartType: 'line', smooth: true, showSymbol: false, area: true },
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
