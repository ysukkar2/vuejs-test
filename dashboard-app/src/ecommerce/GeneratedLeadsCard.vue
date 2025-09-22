<script setup>
import { ref } from 'vue'

const series = ref([45, 58, 30, 50])
const total = series.value.reduce((a, b) => a + b, 0)
</script>

<template>
  <div class="card leads-card">
    <div class="card-content">
      <div class="text-section">
        <h5>Generated Leads</h5>
        <p>Monthly Report</p>
        <h3>4,350</h3>
        <div class="growth">
          <span class="arrow-up">▲</span>
          <span class="percent">15.8%</span>
        </div>
      </div>
      <div class="chart-section">
        <svg viewBox="0 0 36 36" class="donut-chart">
          <circle class="circle-bg" cx="18" cy="18" r="15.9155"/>
          <circle class="circle" :stroke-dasharray="series[0]+', 100'" cx="18" cy="18" r="15.9155"/>
          <text x="18" y="20.35" class="donut-text">{{ total }}</text>
        </svg>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: #fff;
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  margin-bottom: 16px;
}

.card-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
}

.text-section h5 {
  margin: 0;
  font-size: 1rem;
  font-weight: 600;
}

.text-section p {
  margin: 4px 0 8px;
  font-size: 0.875rem;
  color: #555;
}

.text-section h3 {
  margin: 0;
  font-size: 1.5rem;
}

.growth {
  display: flex;
  align-items: center;
  font-size: 0.875rem;
  color: green;
}

.arrow-up {
  margin-right: 4px;
}

.chart-section {
  width: 100px;
  height: 100px;
}

.donut-chart {
  transform: rotate(-90deg);
  width: 100%;
  height: 100%;
}

.circle-bg {
  fill: none;
  stroke: #eee;
  stroke-width: 4;
}

.circle {
  fill: none;
  stroke: #28c76f; /* اللون الأساسي */
  stroke-width: 4;
  stroke-linecap: round;
  transition: stroke-dasharray 0.6s ease;
}

.donut-text {
  fill: #333;
  font-size: 0.8rem;
  text-anchor: middle;
  dominant-baseline: middle;
}
</style>
