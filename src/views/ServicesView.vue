<template>
  <div class="services">
    <h1>Услуги</h1>
    <div class="service-list">
      <div class="service-card">
        <h3>Веб-разработка</h3>
        <p>Создание сайтов на Vue/React</p>
      </div>
      <div class="service-card">
        <h3>Мобильные приложения</h3>
        <p>React Native, Flutter</p>
      </div>
      <div class="service-card">
        <h3>Консультация</h3>
        <p>Помощь в выборе технологий</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.services {
  padding: 20px;
}
.service-list {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  margin-top: 20px;
}
.service-card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 15px;
  width: 200px;
  background: #f9f9f9;
}
</style>