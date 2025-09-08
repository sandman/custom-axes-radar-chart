<script setup>
import RadarChart from './components/RadarChart.vue'

const axes = [
  { axis: 'Conversion Rate (%)', min: 0, max: 100 },
  { axis: 'Engaged Dwell Time (s)', min: 20, max: 120 },
  { axis: 'Repeat Rate', min: 0, max: 10 },
]

const series = [
  {
    name: 'Current',
    color: 'dodgerblue',
    data: [
      { axis: 'Conversion Rate (%)', value: 65 },
      { axis: 'Engaged Dwell Time (s)', value: 85 },
      { axis: 'Repeat Rate', value: 6 },
    ],
  },
  {
    name: 'Target',
    color: 'tomato',
    data: [
      { axis: 'Conversion Rate (%)', value: 80 },
      { axis: 'Engaged Dwell Time (s)', value: 100 },
      { axis: 'Repeat Rate', value: 8 },
    ],
  },
]
</script>

<template>
  <div class="p-4">
    <h1>3-Axis Radar Chart with Tooltips</h1>
    <RadarChart :axes="axes" :series="series" :size="500" />
  </div>
</template>
