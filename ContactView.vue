<script setup lang="ts">
// 1. Імпортуємо компонент
import UserCard from '@/components/UserCard.vue';
</script>

<template>
  <div class="contact-page">
    <h1>Сторінка контактів</h1>
    <p>Це наша нова сторінка контактів!</p>

    <UserCard username="Student_1" :isActive="true" />
    <UserCard username="Student_2" :isActive="false" />

    <!-- Додай цей рядок для тестування помилки TypeScript -->
    <UserCard username="Student_3" :isActive="123" />
  </div>
</template>

<style scoped>
.contact-page {
  padding: 20px;
}
</style>
