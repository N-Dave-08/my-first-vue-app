<script lang="ts" setup>
import type { Task } from "../types/tasks";

const props = defineProps<{
  tasks: Task[];
}>();

const emits = defineEmits<{
  toggleDone: [id: string];
  removeTask: [id: string];
}>();
</script>

<template>
  <ul class="list bg-base-200 rounded-box shadow-md">
    <li class="list-row" v-for="task in tasks" :key="task.id">
      <input
        type="checkbox"
        class="checkbox"
        v-model="task.done"
        @input="emits('toggleDone', task.id)"
        :checked="task.done"
      />
      <span
        class="font-semibold"
        :class="{ 'line-through text-gray-400': task.done }"
      >
        {{ task.title }}
      </span>
      <button
        class="btn btn-square btn-ghost"
        @click="emits('removeTask', task.id)"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="24"
          height="24"
          viewBox="0 0 24 24"
        >
          <path
            fill="none"
            stroke="currentColor"
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6M3 6h18M8 6V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"
          />
        </svg>
      </button>
    </li>
  </ul>
</template>
