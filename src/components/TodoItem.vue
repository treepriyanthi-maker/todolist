<script setup>
const props = defineProps({
  id: {
    type: [Number, String],
    required: true,
  },
  title: {
    type: String,
    required: true,
  },
})

const emit = defineEmits(['delete'])

const deleteTodo = () => {
  emit('delete', props.id)
}
</script>

<template>
  <article class="todo-item">
    <span class="dot" aria-hidden="true"></span>
    <p>{{ title }}</p>
    <button type="button" aria-label="删除待办事项" @click="deleteTodo">删除</button>
  </article>
</template>

<style scoped>
.todo-item {
  min-height: 54px;
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 12px 16px;
  border: 1px solid #ececf1;
  border-radius: 8px;
  background: #fff;
}

.dot {
  flex: 0 0 auto;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #7b84ea;
}

.todo-item p {
  margin: 0;
  color: #45464d;
  font-size: 15px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}

.todo-item button {
  flex: 0 0 auto;
  margin-left: auto;
  border: 0;
  color: #e06a6a;
  background: transparent;
  cursor: pointer;
  font-size: 14px;
}

.todo-item button:hover {
  color: #c94d4d;
}
</style>
