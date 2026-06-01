<template>
    <div class="about">
        <h1> О нас</h1>
        <p>Мы изучаем Vue 3 и Vue Router.</p>

        <!-- Демонстрация Options API -->
        <div class="counter-demo">
            <h3>Пример Options API: Счётчик</h3>
            <p>Текущее значение: <strong>{{ count }}</strong></p>
            <button @click="increment"> Увеличить</button>
            <button @click="decrement"> Уменьшить</button>
            <button @click="reset"> Сброс</button>

            <p v-if="count > 10" class="warning">Значение больше 10!</p>
            <p v-else-if="count < 0" class="warning">Значение отрицательное!</p>

            <p>Счётчик был изменён {{ changeCount }} раз(а)</p>
        </div>
    </div>
</template>

<script>
export default {
  name: 'AboutView',

  // Данные (реактивные переменные)
  data() {
    return {
      count: 0,
      changeCount: 0
    }
  },

  // Вычисляемые свойства
  computed: {
    formattedCount() {
      return `[${this.count}]`
    }
  },

  // Методы
  methods: {
    increment() {
      this.count++
      this.changeCount++
    },
    decrement() {
      this.count--
      this.changeCount++
    },
    reset() {
      this.count = 0
      this.changeCount++
    }
  },

  // Хук жизненного цикла (монтирование компонента)
  mounted() {
    console.log('Страница "О нас" загружена с Options API')
    console.log('Начальное значение счётчика:', this.count)
  },

  // Хук обновления
  updated() {
    console.log(`Счётчик обновлён: ${this.count}`)
  }
}
</script>

<style scoped>
    .about {
        padding: 20px;
    }

    .counter-demo {
        margin-top: 30px;
        padding: 20px;
        border: 2px solid #42b883;
        border-radius: 8px;
        background: #f0fdf4;
    }

    button {
        margin: 5px;
        padding: 8px 16px;
        background: #42b883;
        color: white;
        border: none;
        border-radius: 4px;
        cursor: pointer;
    }

        button:hover {
            background: #35495e;
        }

    .warning {
        color: red;
        font-weight: bold;
        margin-top: 10px;
    }
</style>