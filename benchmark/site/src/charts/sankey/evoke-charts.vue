<script setup lang="ts">
import { EvChart } from '@wil-works/evoke-charts'
import '@wil-works/evoke-charts/styles'
import { computed } from 'vue'
import type { SankeyData } from '../datasets'

const props = defineProps<{ data: SankeyData, dark: boolean }>()

const options = computed(() => ({
  type: 'sankey',
  sankeyData: {
    nodes: props.data.nodes.map(node => ({ name: node.id })),
    links: props.data.links,
  },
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
