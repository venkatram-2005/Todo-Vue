<template>
  <div class="min-h-screen bg-gray-300 flex justify-center p-6">
    <div class="w-full max-w-3xl space-y-6">

      <h1 class="text-2xl font-bold text-center">
        ToDo App
      </h1>

      <TodoForm @add="addTodo"/>

      <TodoTable
        :todos = "todos"
        @remove="removeTodo"
      />

    </div>

  </div>
</template>

<script setup lang="ts">
  import { ref, watch } from 'vue';
  import type { Todo } from './types/todo';

  import TodoForm from './components/TodoForm.vue';
  import TodoTable from './components/TodoTable.vue';

  const todos = ref<Todo[]>([])

  // Load
  const stored = localStorage.getItem('todos')
  if(stored){
    todos.value = JSON.parse(stored)
  }

  // Persist
  watch(todos, ()=> {
    localStorage.setItem('todos', JSON.stringify(todos.value))
  }, {deep: true})

  const addTodo = (title: string) => {
    todos.value.push({
      id: Date.now(),
      title,
      completed: false
    })
  }

  const removeTodo = (id: number) => {
    todos.value = todos.value.filter(t => t.id !== id)
  }

</script>
