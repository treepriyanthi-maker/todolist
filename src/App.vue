<script setup>
import { ref } from 'vue'
import TodoHeader from './components/TodoHeader.vue'
import TodoInput from './components/TodoInput.vue'
import TodoList from './components/TodoList.vue'

const todos = ref([
  { id: 1, title: '完成项目需求文档' },
  { id: 2, title: '设计首页界面原型' },
  { id: 3, title: '和团队成员同步进度' },
])

const addTodo = (title) => {
  if (!title.trim()) return

  todos.value.push({
    id: Date.now(),
    title: title.trim(),
  })
}

const deleteTodo = (id) => {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}
</script>

<template>
  <main class="page">
    <section class="todo-card">
      <TodoHeader />
      <TodoInput @add="addTodo" />
      <TodoList :todos="todos" @delete="deleteTodo" />
    </section>
  </main>
</template>

<style>
:root {
  font-family: Inter, "PingFang SC", "Microsoft YaHei", sans-serif;
  color: #262626;
  background: #f5f6fa;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
}

button,
input {
  font: inherit;
}
</style>

<style scoped>
.page {
  min-height: 100vh;
  display: grid;
  place-items: start center;
  padding: 72px 20px 40px;
  background:
    radial-gradient(circle at top left, rgba(255, 255, 255, 0.9), transparent 32%),
    #f4f5f8;
}

.todo-card {
  width: min(640px, 100%);
  min-height: 520px;
  padding: 42px 46px 38px;
  border: 1px solid #ececf1;
  border-radius: 18px;
  background: #fff;
  box-shadow: 0 16px 40px rgba(37, 39, 50, 0.06);
}

@media (max-width: 600px) {
  .page {
    padding: 24px 12px;
  }

  .todo-card {
    min-height: calc(100vh - 48px);
    padding: 32px 22px 24px;
  }
}
</style>
