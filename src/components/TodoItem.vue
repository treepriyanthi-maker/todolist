<script setup>
defineProps({
  title: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <article class="todo-item">
    <span class="dot" aria-hidden="true"></span>
    <p>{{ title }}</p>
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
</style>
