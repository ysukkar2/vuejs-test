<script setup>
import { ref } from 'vue'
import VueApexCharts from 'vue3-apexcharts'

const series = ref([
  {
    data: [0, 25, 10, 40, 25, 55],
  },
])

const chartOptions = ref({
  chart: {
    height: 90,
    type: 'line',
    toolbar: { show: false },
    parentHeightOffset: 0,
  },
  grid: {
    borderColor: '#e0e0e0',
    strokeDashArray: 6,
    xaxis: { lines: { show: true } },
    yaxis: { lines: { show: false } },
    padding: { top: -18, left: -4, right: 7, bottom: -10 },
  },
  colors: ['#42a5f5'], // لون أزرق
  stroke: { width: 2 },
  tooltip: { enabled: false },
  xaxis: {
    labels: { show: false },
    axisTicks: { show: false },
    axisBorder: { show: false },
  },
  yaxis: { labels: { show: false } },
  markers: {
    size: 3.5,
    fillColor: '#42a5f5',
    strokeColors: 'transparent',
    strokeWidth: 3.2,
    discrete: [
      {
        seriesIndex: 0,
        dataPointIndex: 5,
        fillColor: '#fff',
        strokeColor: '#42a5f5',
        size: 5,
        shape: 'circle',
      },
    ],
    hover: { size: 5.5 },
  },
  responsive: [
    {
      breakpoint: 960,
      options: { chart: { height: 110 } },
    },
  ],
})
</script>

<template>
  <div class="card">
    <div class="card-header">
      <h3>Profit</h3>
      <small>Last Month</small>
    </div>

    <div class="card-body">
      <VueApexCharts
        type="line"
        :options="chartOptions"
        :series="series"
        height="68"
      />

      <div class="stats">
        <h4>624k</h4>
        <span class="success">+8.24%</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: #fff;
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  font-family: sans-serif;
}

.card-header {
  margin-bottom: 8px;
}

.card-header h3 {
  margin: 0;
  font-size: 1.1rem;
  font-weight: 600;
}

.card-header small {
  color: #777;
  font-size: 0.9rem;
}

.card-body {
  margin-top: 12px;
}

.stats {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 12px;
}

.stats h4 {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 600;
}

.stats .success {
  color: #2e7d32;
  font-weight: 500;
}
</style>
