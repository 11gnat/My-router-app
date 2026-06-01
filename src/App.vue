<script setup>
    import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
    <div id="app">
        <nav>
            <RouterLink to="/">Главная</RouterLink>
            <RouterLink to="/about">О нас</RouterLink>
            <RouterLink to="/services">Услуги</RouterLink>
            <RouterLink to="/contact">Контакты</RouterLink>
        </nav>

        <main>
            <RouterView />
        </main>

        <footer>
            <p>Всем привет</p>
        </footer>
    </div>
</template>

<style scoped>
    body{
        font-family:'Times New Roman', Times, serif;
    }
    nav {
        background: #42b883;
        padding: 15px;
        display: flex;
        gap: 20px;
        justify-content: center;
    }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: bold;
            padding: 5px 10px;
            border-radius: 4px;
        }

            nav a:hover {
                background: #35495e;
            }

    main {
        min-height: 70vh;
        padding: 20px;
    }

    footer {
        background: #35495e;
        color: white;
        text-align: center;
        padding: 10px;
        margin-top: 20px;
    }
</style>