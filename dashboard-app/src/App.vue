<template>
  <div>
    <!-- محتوى الصفحة -->
    <Dashboard v-if="activeTab === 'Home'" />

    <!-- مثال لمحتوى آخر -->
    <div v-else>صفحة {{ activeTab }}</div>

    <!-- Bottom Navigation -->
    <BottomNavigation :activeTab="activeTab" @updateTab="updateTab" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Dashboard from './components/Dashboard.vue'
import BottomNavigation from './components/BottomNavigation.vue'

const activeTab = ref('Home')

function updateTab(tab) {
  activeTab.value = tab
}
</script>
