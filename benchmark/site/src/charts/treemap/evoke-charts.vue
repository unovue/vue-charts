<script setup lang="ts">
import { EvChart } from '@wil-works/evoke-charts'
import '@wil-works/evoke-charts/styles'
import { computed } from 'vue'
import type { TreemapRow } from '../datasets'

const props = defineProps<{ data: TreemapRow[], dark: boolean }>()

const options = computed(() => ({
  type: 'treemap',
  treemapData: [...new Set(props.data.map(row => row.group))].map(group => ({
    name: group,
    children: props.data.filter(row => row.group === group).map(row => ({ name: row.name, value: row.value })),
  })),
  tooltip: { show: true, trigger: 'hover' },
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
