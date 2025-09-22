<script setup>
import { ref } from 'vue'

const percentage = ref(78) // النسبة
const value = '$82.5K'
const subtitle = 'Expenses'
const info = '$21k Expenses more than last month'
</script>

<template>
  <div class="card expenses-card">
    <div class="card-header">
      <h3>{{ value }}</h3>
      <p>{{ subtitle }}</p>
    </div>
    <div class="radial-container">
      <svg viewBox="0 0 36 36" class="circular-chart">
        <path
          class="circle-bg"
          d="M18 2.0845
             a 15.9155 15.9155 0 0 1 0 31.831
             a 15.9155 15.9155 0 0 1 0 -31.831"
        />
        <path
          class="circle"
          :stroke-dasharray="percentage + ', 100'"
          d="M18 2.0845
             a 15.9155 15.9155 0 0 1 0 31.831
             a 15.9155 15.9155 0 0 1 0 -31.831"
        />
        <text x="18" y="20.35" class="percentage-text">{{ percentage }}%</text>
      </svg>
    </div>
    <div class="card-footer">
      {{ info }}
    </div>
  </div>
</template>

<style scoped>
.expenses-card {
  background: #fff;
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  text-align: center;
  margin-bottom: 16px;
}

.card-header h3 {
  margin: 0;
  font-size: 1.2rem;
}

.card-header p {
  margin: 4px 0 12px;
  color: #555;
}

.radial-container {
  width: 100px;
  height: 100px;
  margin: 0 auto;
  position: relative;
}

.circular-chart {
  display: block;
  max-width: 100%;
  max-height: 100%;
}

.circle-bg {
  fill: none;
  stroke: #eee;
  stroke-width: 3.8;
}

.circle {
  fill: none;
  stroke: #f59e0b; /* اللون الأساسي */
  stroke-width: 3.8;
  stroke-linecap: round;
  transform: rotate(-90deg);
  transform-origin: center;
  transition: stroke-dasharray 0.6s ease 0s;
}

.percentage-text {
  font-size: 0.8rem;
  fill: #333;
  text-anchor: middle;
  dominant-baseline: middle;
}

.card-footer {
  margin-top: 12px;
  font-size: 0.8rem;
  color: #777;
}
</style>
