<script setup lang="ts">
import { EvChart } from '@wil-works/evoke-charts'
import '@wil-works/evoke-charts/styles'
import { computed } from 'vue'
import type { BarRow } from '../datasets'

const props = defineProps<{ data: BarRow[], dark: boolean }>()

const options = computed(() => ({
  type: 'stacked-bar',
  labels: props.data.map(row => row.segment),
  series: [
    { name: 'Desktop', data: props.data.map(row => row.desktop) },
    { name: 'Mobile', data: props.data.map(row => row.mobile) },
    { name: 'Tablet', data: props.data.map(row => row.tablet) },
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
