<script setup>
import { ref, computed } from 'vue'

const searchQuery = ref('')
const selectedStatus = ref(null)
const selectedRows = ref([])

// بيانات وهمية كـ مثال (يمكنك استبدالها بالـ API)
const invoiceData = ref([
  { id: 1, invoiceStatus: 'Paid', total: 120, issuedDate: '2025-09-21', balance: 0, dueDate: '2025-09-25' },
  { id: 2, invoiceStatus: 'Partial Payment', total: 200, issuedDate: '2025-09-20', balance: 50, dueDate: '2025-09-27' },
  { id: 3, invoiceStatus: 'Draft', total: 75, issuedDate: '2025-09-19', balance: 75, dueDate: '2025-09-29' },
])

const headers = ['#', 'Status', 'Total', 'Issued Date', 'Balance', 'Actions']

const invoices = computed(() => {
  return invoiceData.value.filter(inv => {
    const matchesQuery = inv.id.toString().includes(searchQuery.value) ||
      inv.invoiceStatus.toLowerCase().includes(searchQuery.value.toLowerCase())
    const matchesStatus = selectedStatus.value ? inv.invoiceStatus === selectedStatus.value : true
    return matchesQuery && matchesStatus
  })
})

// resolver
const resolveInvoiceBalanceVariant = (balance, total) => {
  if (balance === total) return { status: 'Unpaid', color: 'red' }
  if (balance === 0) return { status: 'Paid', color: 'green' }
  return { status: balance, color: 'orange' }
}

const deleteInvoice = id => {
  invoiceData.value = invoiceData.value.filter(inv => inv.id !== id)
}
</script>

<template>
  <div class="invoice-card">
    <!-- Header -->
    <div class="invoice-header">
      <div>
        <label>Search:</label>
        <input type="text" v-model="searchQuery" placeholder="Search Invoice" />
      </div>
      <div>
        <label>Status:</label>
        <select v-model="selectedStatus">
          <option value="">All</option>
          <option value="Downloaded">Downloaded</option>
          <option value="Draft">Draft</option>
          <option value="Sent">Sent</option>
          <option value="Paid">Paid</option>
          <option value="Partial Payment">Partial Payment</option>
          <option value="Past Due">Past Due</option>
        </select>
      </div>
      <button @click="selectedStatus=null; searchQuery=''">Reset</button>
    </div>

    <!-- Table -->
    <table class="invoice-table">
      <thead>
        <tr>
          <th v-for="header in headers" :key="header">{{ header }}</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="item in invoices" :key="item.id">
          <td>#{{ item.id }}</td>
          <td>{{ item.invoiceStatus }}</td>
          <td>${{ item.total }}</td>
          <td>{{ item.issuedDate }}</td>
          <td :style="{ color: resolveInvoiceBalanceVariant(item.balance, item.total).color }">
            {{ resolveInvoiceBalanceVariant(item.balance, item.total).status }}
          </td>
          <td>
            <button @click="deleteInvoice(item.id)">Delete</button>
            <button>View</button>
          </td>
        </tr>
        <tr v-if="invoices.length === 0">
          <td colspan="6" style="text-align:center">No invoices found.</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.invoice-card {
  padding: 16px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 0 6px rgba(0,0,0,0.1);
  font-family: sans-serif;
}

.invoice-header {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  margin-bottom: 16px;
  align-items: center;
}

.invoice-header label {
  margin-right: 4px;
}

.invoice-header input,
.invoice-header select {
  padding: 4px 8px;
}

.invoice-header button {
  padding: 4px 8px;
  cursor: pointer;
}

.invoice-table {
  width: 100%;
  border-collapse: collapse;
}

.invoice-table th,
.invoice-table td {
  padding: 8px;
  border-bottom: 1px solid #ddd;
  text-align: left;
}

.invoice-table th {
  background-color: #f0f0f0;
}

.invoice-table tr:hover {
  background-color: #f9f9f9;
}

.invoice-table button {
  margin-right: 4px;
  padding: 2px 6px;
  font-size: 12px;
  cursor: pointer;
}
</style>
