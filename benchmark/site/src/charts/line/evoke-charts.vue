<script setup lang="ts">
import { EvChart } from '@wil-works/evoke-charts'
import '@wil-works/evoke-charts/styles'
import { computed } from 'vue'
import type { LineRow } from './data'

const props = defineProps<{ data: LineRow[], dark: boolean }>()

const options = computed(() => ({
  type: 'line',
  labels: props.data.map(row => row.month),
  series: [
    { name: 'Desktop', data: props.data.map(row => row.desktop), smooth: true, showSymbol: false },
    { name: 'Mobile', data: props.data.map(row => row.mobile), smooth: true, showSymbol: false },
    { name: 'Tablet', data: props.data.map(row => row.tablet), smooth: true, showSymbol: false },
  ],
  tooltip: { show: true, trigger: 'hover', showAllSeries: true },
  legend: { show: true, position: 'top' },
  crosshairUnified: true,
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
