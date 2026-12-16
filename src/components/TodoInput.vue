
<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add'])
const title = ref('')

const submit = () => {
  const value = title.value.trim()
  if (!value) return

  emit('add', value)
  title.value = ''
}
</script>

<template>
  <form class="todo-input" @submit.prevent="submit">
    <input
      v-model="title"
      type="text"
      placeholder="请输入待办事项"
      aria-label="待办事项"
    >
    <button type="submit" aria-label="添加待办事项">添加</button>
  </form>
</template>

<style scoped>
.todo-input {
  display: flex;
  gap: 12px;
  margin-bottom: 28px;
}

.todo-input input {
  flex: 1;
  min-width: 0;
  height: 46px;
  padding: 0 16px;
  border: 1px solid #dedfe5;
  border-radius: 8px;
  outline: none;
  color: #303136;
  background: #fff;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.todo-input input::placeholder {
  color: #aaaab3;
}

.todo-input input:focus {
  border-color: #5b67e8;
  box-shadow: 0 0 0 3px rgba(91, 103, 232, 0.1);
}

.todo-input button {
  width: 82px;
  height: 46px;
  border: 0;
  border-radius: 8px;
  color: #fff;
  background: #5b67e8;
  cursor: pointer;
  transition: background 0.2s, transform 0.1s;
}

.todo-input button:hover {
  background: #4d59d7;
}

.todo-input button:active {
  transform: translateY(1px);
}
</style>
