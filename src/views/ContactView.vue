<template>
  <div class="contact">
    <h1>Контакты</h1>
    <p>Свяжитесь с нами любым удобным способом:</p>
    <ul>
      <li>Email: pomogite@gmail.com</li>
      <li>Телефон: +7 (123) 456-78-90</li>
      <li>Адрес: г. Инсмут</li>
    </ul>
    <form @submit.prevent="handleSubmit">
      <input v-model="name" placeholder="Ваше имя" required>
      <textarea v-model="message" placeholder="Сообщение" required></textarea>
      <button type="submit">Отправить</button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
const message = ref('')

const handleSubmit = () => {
  alert(`Спасибо, ${name.value}! Сообщение отправлено.`)
  name.value = ''
  message.value = ''
}
</script>

<style scoped>
.contact {
  padding: 20px;
}
input, textarea {
  display: block;
  margin: 10px 0;
  padding: 8px;
  width: 300px;
}
button {
  padding: 8px 16px;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>