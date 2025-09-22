<script setup>
//import congoImg from '@images/illustrations/congo-illustration.png'
</script>

<template>
  <div class="card">
    <div class="row">
      <!-- نصوص -->
      <div class="col col-8">
        <div class="card-text">
          <h5 class="title">Congratulations John! 🎉</h5>
          <p class="subtitle">Best seller of the month</p>
          <h4 class="amount">$48.9k</h4>
          <button class="btn">View Sales</button>
        </div>
      </div>

      <!-- صورة -->
      <div class="col col-4">
        <div class="card-image">
          <img :src="congoImg" class="congo-john-img" />
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* بطاقة */
.card {
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.1);
  padding: 16px;
  margin: 16px 0;
}

/* صف */
.row {
  display: flex;
  flex-wrap: wrap;
}

/* عمود */
.col {
  padding: 8px;
  box-sizing: border-box;
}

.col-8 {
  flex: 0 0 66.6667%;
}

.col-4 {
  flex: 0 0 33.3333%;
  position: relative;
}

/* نصوص */
.card-text {
  display: flex;
  flex-direction: column;
}

.title {
  font-size: 1.25rem; /* h5 */
  font-weight: 600;
  margin-bottom: 4px;
  white-space: nowrap;
}

.subtitle {
  margin-bottom: 8px;
  color: #555;
}

.amount {
  font-size: 1.5rem; /* h4 */
  color: #1e40af; /* اللون الأساسي */
  margin-bottom: 8px;
}

/* زر */
.btn {
  padding: 6px 12px;
  background-color: #1e40af;
  color: #fff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.btn:hover {
  background-color: #1c3d91;
}

/* صورة */
.card-image {
  position: relative;
  height: 100%;
}

.congo-john-img {
  position: absolute;
  bottom: 0;
  right: 20px;
  width: 100%;
  max-height: 150px;
  object-fit: contain;
}

/* Responsive */
@media (max-width: 768px) {
  .col-8, .col-4 {
    flex: 0 0 100%;
  }

  .congo-john-img {
    max-height: 120px;
    right: 0;
  }
}
</style>
