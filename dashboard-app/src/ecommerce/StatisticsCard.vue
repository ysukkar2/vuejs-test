<script setup>
const statistics = [
  {
    title: 'Sales',
    stats: '230k',
    icon: '📊', // استبدلت الأيقونات ب emojis، يمكنك وضع أيقونات SVG أو مكتبة مثل Tabler Icons
  },
  {
    title: 'Customers',
    stats: '8.549k',
    icon: '👥',
  },
  {
    title: 'Products',
    stats: '1.423k',
    icon: '🛒',
  },
  {
    title: 'Revenue',
    stats: '$9745',
    icon: '💰',
  },
]
</script>

<template>
  <div class="card">
    <div class="card-header">
      <h3>Statistics</h3>
      <span class="updated">Updated 1 month ago</span>
    </div>

    <div class="card-body">
      <div class="grid">
        <div v-for="item in statistics" :key="item.title" class="stat-item">
          <div class="icon">{{ item.icon }}</div>
          <div class="stat-info">
            <h5>{{ item.stats }}</h5>
            <p>{{ item.title }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: #fff;
  padding: 16px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.05);
  font-family: sans-serif;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.card-header h3 {
  margin: 0;
  font-size: 1.2rem;
}

.updated {
  font-size: 0.85rem;
  color: #888;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  gap: 16px;
}

.stat-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border-radius: 8px;
  background: #f9f9f9;
  transition: background 0.2s;
}

.stat-item:hover {
  background: #f0f0f0;
}

.icon {
  font-size: 24px;
  background: #eee;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.stat-info h5 {
  margin: 0;
  font-size: 1.2rem;
  font-weight: 600;
}

.stat-info p {
  margin: 0;
  font-size: 0.9rem;
  color: #555;
}
</style>
