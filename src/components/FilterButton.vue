<script lang="ts" setup>
import type { TaskFilter } from "../types/tasks";

const props = defineProps<{
  filter: TaskFilter;
  currentFilter: TaskFilter;
}>();

const emits = defineEmits<{
  setFilter: [filter: TaskFilter];
}>();
</script>

<template>
  <button
    class="btn join-item capitalize"
    :class="{ 'btn-secondary': props.currentFilter === props.filter }"
    @click="emits('setFilter', props.filter)"
  >
    {{ props.filter }}
  </button>
</template>
