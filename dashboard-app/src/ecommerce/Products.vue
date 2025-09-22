<script setup>
const popularProducts = [
  {
    avatarImg: 'https://dummyimage.com/46x46/007bff/ffffff&text=iPhone',
    title: 'Apple iPhone 13',
    subtitle: 'Item: #FXZ-4567',
    stats: '$999.29',
  },
  {
    avatarImg: 'https://dummyimage.com/46x46/28a745/ffffff&text=Nike',
    title: 'Nike Air Jordan',
    subtitle: 'Item: #FXZ-3456',
    stats: '$72.40',
  },
  {
    avatarImg: 'https://dummyimage.com/46x46/6c757d/ffffff&text=Beats',
    title: 'Beats Studio 2',
    subtitle: 'Item: #FXZ-9485',
    stats: '$99',
  },
  {
    avatarImg: 'https://dummyimage.com/46x46/f39c12/ffffff&text=Watch',
    title: 'Apple Watch Series 7',
    subtitle: 'Item: #FXZ-2345',
    stats: '$249.99',
  },
  {
    avatarImg: 'https://dummyimage.com/46x46/17a2b8/ffffff&text=Echo',
    title: 'Amazon Echo Dot',
    subtitle: 'Item: #FXZ-8959',
    stats: '$79.40',
  },
  {
    avatarImg: 'https://dummyimage.com/46x46/ffc107/ffffff&text=PS5',
    title: 'Play Station Console',
    subtitle: 'Item: #FXZ-7892',
    stats: '$129.48',
  },
]

const moreList = [
  { title: 'Refresh', value: 'refresh' },
  { title: 'Download', value: 'download' },
  { title: 'View All', value: 'viewAll' },
]
</script>

<template>
  <div class="card">
    <div class="card-header">
      <h3>Popular Products</h3>
      <small>Total 10.4k Visitors</small>
      <button class="more-btn">•••</button>
    </div>

    <div class="card-body">
      <ul class="product-list">
        <li v-for="product in popularProducts" :key="product.title" class="product-item">
          <img :src="product.avatarImg" :alt="product.title" class="product-avatar" />
          <div class="product-info">
            <div class="product-title">{{ product.title }}</div>
            <div class="product-subtitle">{{ product.subtitle }}</div>
          </div>
          <div class="product-stats">{{ product.stats }}</div>
        </li>
      </ul>
    </div>
  </div>
</template>

<style>
.card {
  background: #fff;
  border-radius: 8px;
  padding: 16px;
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

.card-header small {
  color: #666;
}

.more-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1.5rem;
}

.product-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.product-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
}

.product-avatar {
  width: 46px;
  height: 46px;
  border-radius: 8px;
  margin-right: 12px;
  object-fit: cover;
}

.product-info {
  flex: 1;
}

.product-title {
  font-weight: 600;
}

.product-subtitle {
  font-size: 0.85rem;
  color: #666;
}

.product-stats {
  font-weight: 500;
}
</style>
