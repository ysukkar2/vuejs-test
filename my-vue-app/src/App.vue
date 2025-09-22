<template>
  <div class="container">
    <h1>بيانات من API</h1>

    <button @click="fetchData" :disabled="loading">
      {{ loading ? "جاري جلب البيانات..." : "جلب البيانات" }}
    </button>

    <p v-if="waiting">⏳ انتظر 60 ثانية حتى تجهيز البيانات...</p>

    <p v-if="error" class="error">⚠️ {{ error }}</p>

    <div class="cards">
      <div v-for="(item, index) in data" :key="index" class="card">
        <h3>{{ item.title }}</h3>
        <!-- عرض المحتوى كنص منسق -->
        <pre class="code-block">{{ item.description }}</pre>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const data = ref([]);
const loading = ref(false);
const waiting = ref(false);
const error = ref("");

async function fetchData() {
  loading.value = true;
  waiting.value = true;
  error.value = "";
  data.value = [];

  try {
    // انتظر 60 ثانية
    await new Promise((resolve) => setTimeout(resolve, 60000));

    const res = await fetch("https://api.fitcode.life/api/v1/test/data-1");

    // جلب النص (لأنه ليس JSON)
    const text = await res.text();

    // خزن النص في الكارد
    data.value = [{ title: "رد السيرفر", description: text }];
  } catch (err) {
    console.error("خطأ:", err);
    error.value = err.message;
  } finally {
    loading.value = false;
    waiting.value = false;
  }
}
</script>

<style>
.container {
  max-width: 900px;
  margin: auto;
  padding: 20px;
  text-align: center;
  font-family: Arial, sans-serif;
}

button {
  padding: 10px 20px;
  font-size: 16px;
  margin-bottom: 20px;
  cursor: pointer;
  border: none;
  border-radius: 8px;
  background: #007bff;
  color: white;
  transition: 0.3s;
}

button:disabled {
  background: gray;
  cursor: not-allowed;
}

button:hover:not(:disabled) {
  background: #0056b3;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.card {
  border: 1px solid #ccc;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  text-align: left;
  background: #fff;
  transition: transform 0.2s ease;
}

.card:hover {
  transform: translateY(-5px);
}

.card h3 {
  margin-top: 0;
  color: #333;
}

.code-block {
  background: #f4f4f4;
  color: #222;
  padding: 15px;
  border-radius: 8px;
  font-family: monospace;
  font-size: 14px;
  white-space: pre-wrap; /* يحافظ على التنسيقات */
  word-break: break-word;
  overflow-x: auto;
}

.error {
  color: red;
  font-weight: bold;
  margin: 15px 0;
}
</style>
