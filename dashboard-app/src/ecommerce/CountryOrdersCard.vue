<script setup>
import { ref } from 'vue'

const currentTab = ref('New')

const tabsData = ['New', 'Preparing', 'Shipping']
</script>

<template>
  <div class="country-order-card">
    <!-- Card Header -->
    <div class="card-header">
      <div class="card-title-subtitle">
        <div class="title">Orders by countries</div>
        <div class="subtitle">62 deliveries in progress</div>
      </div>
      <div class="card-actions">
        <button class="more-btn">...</button>
      </div>
    </div>

    <!-- Tabs -->
    <div class="tabs">
      <button
        v-for="tab in tabsData"
        :key="tab"
        @click="currentTab = tab"
        :class="['tab', { active: currentTab === tab }]"
      >
        {{ tab }}
      </button>
    </div>

    <!-- Card Content -->
    <div class="card-content">
      <div v-if="currentTab === 'New' || currentTab === 'Preparing' || currentTab === 'Shipping'">
        <div class="timeline">
          <!-- Timeline Item 1 -->
          <div class="timeline-item sender">
            <div class="timeline-dot success"></div>
            <div class="timeline-content">
              <div class="timeline-role">Sender</div>
              <div class="timeline-name">Myrtle Ullrich</div>
              <div class="timeline-address">101 Boulder, California(CA), 95959</div>
            </div>
          </div>
          <!-- Timeline Item 2 -->
          <div class="timeline-item receiver">
            <div class="timeline-dot primary"></div>
            <div class="timeline-content">
              <div class="timeline-role">Receiver</div>
              <div class="timeline-name">Barry Schowalter</div>
              <div class="timeline-address">939 Orange, California(CA), 92118</div>
            </div>
          </div>

          <hr class="timeline-divider" />

          <!-- Timeline Item 3 -->
          <div class="timeline-item sender">
            <div class="timeline-dot success"></div>
            <div class="timeline-content">
              <div class="timeline-role">Sender</div>
              <div class="timeline-name">Veronica Herman</div>
              <div class="timeline-address">162 Windsor, California(CA), 95492</div>
            </div>
          </div>
          <!-- Timeline Item 4 -->
          <div class="timeline-item receiver">
            <div class="timeline-dot primary"></div>
            <div class="timeline-content">
              <div class="timeline-role">Receiver</div>
              <div class="timeline-name">Helen Jacobs</div>
              <div class="timeline-address">487 Sunset, California(CA), 94043</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
.country-order-card {
  background: #fff;
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  font-family: sans-serif;
}

/* Header */
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.card-title-subtitle .title {
  font-weight: bold;
  font-size: 16px;
}

.card-title-subtitle .subtitle {
  font-size: 12px;
  color: #555;
}

.card-actions .more-btn {
  border: none;
  background: none;
  cursor: pointer;
  font-size: 20px;
}

/* Tabs */
.tabs {
  display: flex;
  margin-bottom: 16px;
  gap: 8px;
}

.tab {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  cursor: pointer;
  background: #f9f9f9;
  text-align: center;
  font-size: 14px;
}

.tab.active {
  background: #007bff;
  color: white;
  border-color: #007bff;
}

/* Timeline */
.timeline {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.timeline-item {
  display: flex;
  align-items: flex-start;
  gap: 12px;
}

.timeline-dot {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  flex-shrink: 0;
  margin-top: 4px;
}

.timeline-dot.success {
  background-color: green;
}

.timeline-dot.primary {
  background-color: blue;
}

.timeline-content .timeline-role {
  font-size: 10px;
  font-weight: bold;
  text-transform: uppercase;
}

.timeline-content .timeline-name {
  font-size: 14px;
  font-weight: 600;
}

.timeline-content .timeline-address {
  font-size: 12px;
  color: #555;
}

.timeline-divider {
  border: 1px dashed #ccc;
  margin: 12px 0;
}

/* Responsive */
@media (max-width: 768px) {
  .tabs {
    flex-direction: column;
  }
  .tab {
    width: 100%;
  }
  .timeline-item {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
