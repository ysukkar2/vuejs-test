<script setup>
const transitions = [
  {
    avatarIcon: '💳',
    avatarColor: '#1976d2',
    title: 'Wallet',
    subtitle: 'Starbucks',
    stats: '-$75',
    profit: false,
  },
  {
    avatarIcon: '🏦',
    avatarColor: '#2e7d32',
    title: 'Bank Transfer',
    subtitle: 'Add Money',
    stats: '+$480',
    profit: true,
  },
  {
    avatarIcon: '🅿️',
    avatarColor: '#d32f2f',
    title: 'PayPal',
    subtitle: 'Client Payment',
    stats: '+$268',
    profit: true,
  },
  {
    avatarIcon: '💳',
    avatarColor: '#7b1fa2',
    title: 'Master Card',
    subtitle: 'Ordered iPhone 13',
    stats: '-$699',
    profit: false,
  },
  {
    avatarIcon: '💲',
    avatarColor: '#0288d1',
    title: 'Bank Transactions',
    subtitle: 'Refund',
    stats: '+$98',
    profit: true,
  },
  {
    avatarIcon: '🅿️',
    avatarColor: '#d32f2f',
    title: 'PayPal',
    subtitle: 'Client Payment',
    stats: '+$126',
    profit: true,
  },
  {
    avatarIcon: '🏦',
    avatarColor: '#2e7d32',
    title: 'Bank Transfer',
    subtitle: 'Pay Office Rent',
    stats: '-$1290',
    profit: false,
  },
]
</script>

<template>
  <div class="card">
    <div class="card-header">
      <div>
        <h3>Transactions</h3>
        <p>Total 58 Transactions done in this Month</p>
      </div>
    </div>

    <div class="card-body">
      <div
        v-for="transition in transitions"
        :key="transition.title"
        class="transaction-item"
      >
        <div
          class="avatar"
          :style="{ backgroundColor: transition.avatarColor }"
        >
          {{ transition.avatarIcon }}
        </div>
        <div class="transaction-info">
          <h4>{{ transition.title }}</h4>
          <p>{{ transition.subtitle }}</p>
        </div>
        <div
          class="transaction-stats"
          :class="transition.profit ? 'positive' : 'negative'"
        >
          {{ transition.stats }}
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  padding: 16px;
}

.card-header h3 {
  margin: 0;
  font-size: 18px;
}

.card-header p {
  margin: 4px 0 0;
  font-size: 14px;
  color: #777;
}

.card-body {
  margin-top: 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.transaction-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.avatar {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
}

.transaction-info {
  flex: 1;
  margin-left: 12px;
}

.transaction-info h4 {
  margin: 0;
  font-size: 15px;
}

.transaction-info p {
  margin: 2px 0 0;
  font-size: 13px;
  color: #777;
}

.transaction-stats {
  font-weight: 600;
}

.transaction-stats.positive {
  color: #2e7d32;
}

.transaction-stats.negative {
  color: #d32f2f;
}
</style>
