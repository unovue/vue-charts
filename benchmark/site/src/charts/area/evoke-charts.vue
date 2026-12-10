<script setup lang="ts">
import { EvChart } from '@wil-works/evoke-charts'
import '@wil-works/evoke-charts/styles'
import { computed } from 'vue'
import type { LineRow } from '../line/data'

const props = defineProps<{ data: LineRow[], dark: boolean }>()

const options = computed(() => ({
  type: 'area',
  labels: props.data.map(row => row.month),
  series: [
    { name: 'Desktop', data: props.data.map(row => row.desktop), smooth: true, showSymbol: false },
    { name: 'Mobile', data: props.data.map(row => row.mobile), smooth: true, showSymbol: false },
    { name: 'Tablet', data: props.data.map(row => row.tablet), smooth: true, showSymbol: false },
  ],
  stackAreas: true,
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
