<script setup>
import { computed } from 'vue'
import VueApexCharts from 'vue3-apexcharts'

const series = {
  bar: [
    { name: 'Earning', data: [270, 210, 180, 200, 250, 280, 250, 270, 150] },
    { name: 'Expense', data: [-140, -160, -180, -150, -100, -60, -80, -100, -180] },
  ],
  line: [
    { name: 'Last Month', data: [20, 10, 30, 16, 24, 5, 40, 23, 28, 5, 30] },
    { name: 'This Month', data: [50, 40, 60, 46, 54, 35, 70, 53, 58, 35, 60] },
  ],
}

const chartOptions = computed(() => ({
  bar: {
    chart: { stacked: true, type: 'bar', toolbar: { show: false }, parentHeightOffset: 0 },
    tooltip: { enabled: false },
    plotOptions: { bar: { horizontal: false, columnWidth: '40%', borderRadius: 8 } },
    colors: ['#1976D2', '#FFC107'], // ألوان ثابتة
    dataLabels: { enabled: false },
    stroke: { curve: 'smooth', width: 6, lineCap: 'round', colors: ['#ffffff'] },
    legend: {
      show: true,
      horizontalAlign: 'right',
      position: 'top',
      fontFamily: 'sans-serif',
      fontSize: '13px',
      markers: { height: 12, width: 12, radius: 12, offsetX: -3, offsetY: 2 },
      itemMargin: { horizontal: 5 },
    },
    grid: { show: false, padding: { bottom: -8, top: 20 } },
    xaxis: { categories: ['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep'] },
    yaxis: { min: -200, max: 300, tickAmount: 5 },
  },
  line: {
    chart: { toolbar: { show: false }, zoom: { enabled: false }, type: 'line' },
    stroke: { curve: 'smooth', dashArray: [5,0], width: [1,2] },
    legend: { show: false },
    colors: ['#e0e0e0', '#1976D2'],
    grid: { show: false, padding: { top: -30, bottom: -15, left: 25 } },
    markers: { size: 0 },
    xaxis: { labels: { show: false }, axisTicks: { show: false }, axisBorder: { show: false } },
    yaxis: { show: false },
    tooltip: { enabled: false },
  },
}))
</script>

<template>
  <div class="revenue-report">
    <div class="row">
      <!-- Bar chart -->
      <div class="col bar-col">
        <h6 class="title">Revenue Report</h6>
        <VueApexCharts :options="chartOptions.bar" :series="series.bar" height="365" />
      </div>

      <!-- Right panel -->
      <div class="col right-col">
        <div class="year-btn">
          <span>2022</span>
          <span class="chevron">▼</span>
        </div>

        <div class="budget">
          <h5>$25,825</h5>
          <p><span class="label">Budget:</span> 56,800</p>
        </div>

        <VueApexCharts :options="chartOptions.line" :series="series.line" height="100" />

        <button class="increase-btn">Increase Budget</button>
      </div>
    </div>
  </div>
</template>

<style>
.revenue-report {
  display: flex;
  flex-direction: column;
  font-family: sans-serif;
  background: #fff;
  padding: 16px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
}

.row {
  display: flex;
  flex-wrap: wrap;
}

.col {
  padding: 16px;
  box-sizing: border-box;
}

.bar-col {
  flex: 2;
  border-right: 1px solid #e0e0e0;
}

.right-col {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.title {
  margin-bottom: 16px;
}

.year-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 32px;
  cursor: pointer;
}

.budget h5 {
  margin: 0;
  font-weight: 600;
  font-size: 1.5rem;
}

.budget p {
  margin: 0;
  color: #555;
}

.budget .label {
  font-weight: 500;
}

.increase-btn {
  margin-top: 32px;
  padding: 8px 16px;
  border: none;
  background: #1976D2;
  color: #fff;
  border-radius: 4px;
  cursor: pointer;
}

@media (max-width: 768px) {
  .row {
    flex-direction: column;
  }
  .bar-col {
    border-right: none;
    border-bottom: 1px solid #e0e0e0;
  }
}
</style>
