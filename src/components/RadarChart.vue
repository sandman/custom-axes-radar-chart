<script setup>
import * as d3 from 'd3'
import { onMounted, ref, watch } from 'vue'

const props = defineProps({
  series: {
    type: Array,
    required: true,
    // Example: [
    //   { name: "Current", color: "dodgerblue", data: [{axis:"Conversion Rate (%)", value:80}, ...] },
    //   { name: "Target", color: "tomato", data: [{axis:"Conversion Rate (%)", value:95}, ...] }
    // ]
  },
  axes: {
    type: Array,
    required: true,
    // Example: [{axis:"Conversion Rate (%)", min:0, max:100}, ...]
  },
  size: { type: Number, default: 400 },
  levels: { type: Number, default: 5 },
  margin: { type: Number, default: 40 },
})

const chartRef = ref(null)
const tooltipRef = ref(null)

const drawChart = () => {
  const width = props.size
  const height = props.size
  const radius = Math.min(width, height) / 2 - props.margin

  const svg = d3
    .select(chartRef.value)
    .html('') // clear previous render
    .append('svg')
    .attr('width', width)
    .attr('height', height)

  const g = svg.append('g').attr('transform', `translate(${width / 2}, ${height / 2})`)

  const angleSlice = (Math.PI * 2) / props.axes.length
  const scales = props.axes.map((axis) =>
    d3.scaleLinear().domain([axis.min, axis.max]).range([0, radius]),
  )

  // Grid circles
  for (let level = 0; level < props.levels; level++) {
    const levelFactor = ((level + 1) / props.levels) * radius
    g.append('circle')
      .attr('r', levelFactor)
      .style('fill', 'none')
      .style('stroke', '#ccc')
      .style('opacity', 0.4)
  }

  // Axis lines + labels
  props.axes.forEach((axis, i) => {
    const angle = angleSlice * i - Math.PI / 2
    const lineCoord = [Math.cos(angle) * radius, Math.sin(angle) * radius]

    g.append('line')
      .attr('x1', 0)
      .attr('y1', 0)
      .attr('x2', lineCoord[0])
      .attr('y2', lineCoord[1])
      .style('stroke', '#999')

    g.append('text')
      .attr('x', lineCoord[0] * 1.15)
      .attr('y', lineCoord[1] * 1.15)
      .attr('text-anchor', 'middle')
      .attr('alignment-baseline', 'middle')
      .style('font-size', '12px')
      .text(axis.axis)
  })

  // Radar line generator
  const radarLine = d3
    .lineRadial()
    .radius((d, i) => scales[i](d.value))
    .angle((d, i) => i * angleSlice)
    .curve(d3.curveLinearClosed)

  // Draw each series
  props.series.forEach((serie) => {
    g.append('path')
      .datum(serie.data)
      .attr('d', radarLine)
      .style('fill', serie.color || 'rgba(30,144,255,0.4)')
      .style('fill-opacity', 0.3)
      .style('stroke', serie.color || 'dodgerblue')
      .style('stroke-width', 2)
      .style('cursor', 'pointer')
      .on('mouseover', (event, d) => {
        const tooltip = tooltipRef.value
        tooltip.style.display = 'block'
        const values = d.map(point => `${point.axis}: ${point.value}`).join('<br>')
        tooltip.innerHTML = `<strong>${serie.name}</strong><br>${values}`
        tooltip.style.left = event.pageX + 10 + 'px'
        tooltip.style.top = event.pageY - 20 + 'px'
      })
      .on('mousemove', (event) => {
        const tooltip = tooltipRef.value
        tooltip.style.left = event.pageX + 10 + 'px'
        tooltip.style.top = event.pageY - 20 + 'px'
      })
      .on('mouseout', () => {
        tooltipRef.value.style.display = 'none'
      })

    // Draw points
    g.selectAll(`.point-${serie.name}`)
      .data(serie.data)
      .enter()
      .append('circle')
      .attr('class', `point-${serie.name}`)
      .attr('cx', (d, i) => Math.cos(i * angleSlice - Math.PI / 2) * scales[i](d.value))
      .attr('cy', (d, i) => Math.sin(i * angleSlice - Math.PI / 2) * scales[i](d.value))
      .attr('r', 5)
      .style('fill', serie.color || 'dodgerblue')
      .style('cursor', 'pointer')
      .on('mouseover', (event, d) => {
        const tooltip = tooltipRef.value
        tooltip.style.display = 'block'
        tooltip.innerHTML = `<strong>${d.axis}</strong>: ${d.value}`
        tooltip.style.left = event.pageX + 10 + 'px'
        tooltip.style.top = event.pageY - 20 + 'px'
      })
      .on('mousemove', (event) => {
        const tooltip = tooltipRef.value
        tooltip.style.left = event.pageX + 10 + 'px'
        tooltip.style.top = event.pageY - 20 + 'px'
      })
      .on('mouseout', () => {
        tooltipRef.value.style.display = 'none'
      })
  })

  // Legend
  const legend = svg.append('g').attr('transform', `translate(10, 10)`)

  props.series.forEach((serie, i) => {
    const gLegend = legend.append('g').attr('transform', `translate(0, ${i * 20})`)
    gLegend
      .append('rect')
      .attr('width', 12)
      .attr('height', 12)
      .attr('fill', serie.color)
      .attr('opacity', 0.6)
    gLegend.append('text').attr('x', 18).attr('y', 10).style('font-size', '12px').text(serie.name)
  })
}

onMounted(drawChart)
watch(() => props.series, drawChart, { deep: true })
</script>

<template>
  <div style="position: relative">
    <div ref="chartRef"></div>
    <div
      ref="tooltipRef"
      style="
        position: absolute;
        display: none;
        background: white;
        border: 1px solid #ccc;
        padding: 4px 8px;
        border-radius: 4px;
        font-size: 12px;
        pointer-events: none;
      "
    ></div>
  </div>
</template>

<style scoped>
svg {
  font-family: sans-serif;
}
</style>
