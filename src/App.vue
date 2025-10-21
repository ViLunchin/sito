<template>
  <div class="app-container">
    <div class="content">
      <h1>Список дел</h1>
      <p class="task-count">Всего дел: {{ tasks.length }}</p>
      <div class="tasks">
        <TaskItem
          v-for="task in tasks"
          :key="task.id"
          :task="task"
        />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import TaskItem from "./components/TaskItem.vue";

const tasks = ref([
  { 
    id: "1", 
    title: "Выучить уроки", 
    text: "Выполнить задания по английскому языку"
  },
  { 
    id: "2", 
    title: "Сходить в магазин", 
    text: "Купить продукты для ужина"
  },
  { 
    id: "3", 
    title: "Убраться дома", 
    text: "Пропылесосить, помыть полы, протереть пыль
  },
  { 
    id: "4", 
    title: "Сходить в больницу", 
    text: "Сдать анализы и записаться на приём к стоматологу"
  },
  { 
    id: "5", 
    title: "Посетить курсы вождения", 
    text: "Пройти дополнительные занятия по вождению"
  },
  { 
    id: "6", 
    title: "Удалить ненужные файлы с компьютера", 
    text: "Выборочно удалить ненужные файлы с компьютера"
  }
]);
</script>

<style>
body {
  font-family: Arial, sans-serif;
  background-color: #f5f7fa;
  margin: 0;
  padding: 20px;
}

.container {
  max-width: 600px;
  margin: 0 auto;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 16px;
}

p {
  text-align: center;
  color: #666;
  margin-bottom: 24px;
}

.tasks {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
</style>