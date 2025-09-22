<script setup>
import EcommerceCongratulationsJohn from '../ecommerce/EcommerceCongratulationsJohn.vue'
import EarningReports from '../ecommerce/EcommerceEarningReports.vue'
import ExpensesCard from '../ecommerce/ExpensesCard.vue'
import GenerateLeadsCard from '../ecommerce/GeneratedLeadsCard.vue'
import InvoiceList from '../ecommerce/InvoiceList.vue'
import CountryOrdersCard from '../ecommerce/CountryOrdersCard.vue'
import PopularProducts from '../ecommerce/Products.vue'
import RevenueReport from '../ecommerce/RevenueReport.vue'
import StatisticsCard from '../ecommerce/StatisticsCard.vue'
import ProfitCard from '../ecommerce/ProfitCard.vue'
import TransactionsCard from '../ecommerce/TransactionsCard.vue';
</script>

<template>
  <div class="dashboard">
    <!-- الصف الأول: 3 كروت -->
    <div class="dashboard-row">
      <div class="dashboard-col">
        <EcommerceCongratulationsJohn />
      </div>
      <div class="dashboard-col">
        <StatisticsCard />
      </div>
      <div class="dashboard-col">
        <EarningReports />
      </div>
    </div>

    <!-- الصف الثاني: 2 كروت -->
    <div class="dashboard-row">
      <div class="dashboard-col">
        <ExpensesCard />
      </div>
      <div class="dashboard-col">
        <RevenueReport />
      </div>
    </div>

    <!-- الصف الثالث: 2 كروت -->
    <div class="dashboard-row">
      <div class="dashboard-col">
        <GenerateLeadsCard />
      </div>
      <div class="dashboard-col">
        <ProfitCard />
      </div>
    </div>

    <!-- الصف الرابع: 2 كروت -->
    <div class="dashboard-row">
      <div class="dashboard-col">
        <InvoiceList />
      </div>
      <div class="dashboard-col">
        <CountryOrdersCard />
      </div>
    </div>

    <!-- الصف الخامس: 2 كروت -->
    <div class="dashboard-row">
      <div class="dashboard-col">
        <PopularProducts />
      </div>
      <div class="dashboard-col">
        <TransactionsCard /> <!-- أضفنا كرت المعاملات -->
      </div>
    </div>
  </div>
</template>

<style scoped>
.dashboard {
  padding: 16px;
  box-sizing: border-box;
  background-color: #f5f5f5;
  min-height: 100vh;
  font-family: sans-serif;
}

/* صف الأعمدة */
.dashboard-row {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  margin-bottom: 16px;
}

/* الأعمدة */
.dashboard-col {
  flex: 1;
  min-width: 280px;
}

/* Responsive: للموبايل كل كرت بعرض كامل */
@media (max-width: 768px) {
  .dashboard-col {
    flex: 0 0 100%;
  }
}
</style>
