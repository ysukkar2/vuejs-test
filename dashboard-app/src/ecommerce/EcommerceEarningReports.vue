<script setup>
import { ref, computed } from 'vue'
import VueApexCharts from 'vue3-apexcharts'

const series = [{
  data: [40, 95, 60, 45, 90, 50, 75],
}]

const chartOptions = computed(() => ({
  chart: { type: 'bar', toolbar: { show: false } },
  plotOptions: {
    bar: { barHeight: '60%', columnWidth: '60%', borderRadius: 4, distributed: true },
  },
  grid: { show: false, padding: { top: -20, bottom: 0, left: -10, right: -10 } },
  colors: ['#cfe2ff','#cfe2ff','#cfe2ff','#cfe2ff','#1e40af','#cfe2ff','#cfe2ff'],
  dataLabels: { enabled: false },
  legend: { show: false },
  xaxis: {
    categories: ['Mo','Tu','We','Th','Fr','Sa','Su'],
    labels: { style: { colors: '#555', fontSize: '13px' } },
    axisBorder: { show: false },
    axisTicks: { show: false }
  },
  yaxis: { labels: { show: false } }
}))

const earningReports = [
  { title: 'Net Profit', subtitle: '12.4k Sales', earnings: '$1,619', percentage: '18.6%' },
  { title: 'Total Income', subtitle: 'Sales, Affiliation', earnings: '$3,571', percentage: '39.6%' },
  { title: 'Total Expenses', subtitle: 'ADVT, Marketing', earnings: '$430', percentage: '52.8%' },
]
</script>

<template>
  <div class="card">
    <div class="card-header">
      <h3>Earning Reports</h3>
      <p>Weekly Earnings Overview</p>
    </div>

    <ul class="report-list">
      <li v-for="report in earningReports" :key="report.title" class="report-item">
        <div class="report-info">
          <strong>{{ report.title }}</strong>
          <span>{{ report.subtitle }}</span>
        </div>
        <div class="report-stats">
          <span>{{ report.earnings }}</span>
          <span class="percentage">{{ report.percentage }}</span>
        </div>
      </li>
    </ul>

    <div class="chart">
      <VueApexCharts :options="chartOptions" :series="series" height="180" />
    </div>
  </div>
</template>

<style scoped>
.card {
  background: #fff;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 16px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}

.card-header h3 {
  margin: 0 0 4px;
  font-size: 1.2rem;
}

.card-header p {
  margin: 0 0 12px;
  font-size: 0.9rem;
  color: #555;
}

.report-list {
  list-style: none;
  padding: 0;
  margin: 0 0 16px;
}

.report-item {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12px;
}

.report-info strong {
  display: block;
}

.report-info span {
  font-size: 0.8rem;
  color: #555;
}

.report-stats {
  display: flex;
  align-items: center;
  gap: 4px;
}

.report-stats .percentage {
  font-size: 0.8rem;
  color: green;
}

.chart {
  width: 100%;
}
</style>
