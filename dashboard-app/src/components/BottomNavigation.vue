<script setup>
import { ref, defineProps, defineEmits } from 'vue'

const props = defineProps({ activeTab: String })
const emit = defineEmits(['updateTab'])

const activeIndex = ref(0)

const menu = [
  {
    label: 'Home',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
             <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
               d="M3 12l9-9 9 9M4 10v10h6v-6h4v6h6V10"/>
           </svg>`
  },
  {
    label: 'Drop',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
             <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
               d="M12 3v12m0 0l-3-3m3 3l3-3"/>
           </svg>`
  },
  {
    label: 'Store',
    sale: 'SALE',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
             <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
               d="M3 9l9-6 9 6v11a1 1 0 01-1 1h-16a1 1 0 01-1-1V9z"/>
           </svg>`
  },
  {
    label: 'Wishlist',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
             <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
               d="M5 15l7-7 7 7"/>
           </svg>`
  },
  {
    label: 'Cart',
    badge: 0,
    icon: `<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
             <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
               d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13l-1.5 7.5m0 0h13M5.5 20.5a1.5 1.5 0 100-3 1.5 1.5 0 000 3z"/>
           </svg>`
  }
]

function select(label, index) {
  activeIndex.value = index
  emit('updateTab', label)
}
</script>

<template>
  <div class="bottom-nav">
    <div
      v-for="(item, index) in menu"
      :key="index"
      class="nav-item"
      @click="select(item.label, index)"
    >
      <!-- نعرض الـSVG كـ innerHTML -->
      <span class="icon" v-html="item.icon"></span>

      <span v-if="item.badge" class="badge">{{ item.badge }}</span>
      <span v-if="item.sale" class="sale">{{ item.sale }}</span>
      <span class="label">{{ item.label }}</span>
      <span v-if="activeIndex === index" class="indicator"></span>
    </div>
  </div>
</template>

<style>
.bottom-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  height: 60px;
  background: #fff;
  display: flex;
  justify-content: space-around;
  align-items: center;
  box-shadow: 0 -2px 8px rgba(0,0,0,0.1);
  z-index: 100;
}
.nav-item {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  cursor: pointer;
  font-size: 12px;
  color: #555;
  flex: 1;
  text-align: center;
}
.nav-item .icon {
  width: 24px;
  height: 24px;
  margin-bottom: 4px;
  display: inline-block;
}
.nav-item .badge {
  position: absolute;
  top: 0;
  right: 10px;
  background: yellow;
  color: black;
  font-size: 10px;
  padding: 0 4px;
  border-radius: 8px;
}
.nav-item .sale {
  position: absolute;
  top: -10px;
  color: red;
  font-weight: bold;
  font-size: 10px;
}
.nav-item .label {
  margin-top: 2px;
}
.nav-item .indicator {
  position: absolute;
  bottom: 0;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: blue;
}
</style>
