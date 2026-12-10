<script setup lang="ts">
import { EvChart } from '@wil-works/evoke-charts'
import '@wil-works/evoke-charts/styles'
import { computed } from 'vue'
import type { ShareRow } from '../datasets'

const props = defineProps<{ data: ShareRow[], dark: boolean }>()

const options = computed(() => ({
  type: 'funnel',
  funnelData: props.data.map(row => ({ label: row.name, value: row.value })),
  tooltip: { show: true, trigger: 'hover' },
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
