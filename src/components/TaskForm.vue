<script lang="ts" setup>
import { ref } from "vue";

const emit = defineEmits<{
  addTask: [newTask: string];
}>();

const newTask = ref("");
const error = ref("");

function formSubmitted() {
  if (newTask.value.trim()) {
    emit("addTask", newTask.value);
    newTask.value = "";
  } else {
    error.value = "Task cannot be empty!";
  }
}
</script>

<template>
  <form @submit.prevent="formSubmitted">
    <fieldset class="fieldset">
      <legend class="fieldset-legend">New Task</legend>
      <div class="join">
        <input
          type="text"
          name="newTask"
          class="input join-item"
          :class="{ 'input-error': error }"
          placeholder="type here..."
          v-model="newTask"
          @input="error = ''"
        />
        <button class="btn btn-primary join-item">Add</button>
      </div>
      <p id="invalid-helper" class="label text-error" v-if="error">
        {{ error }}
      </p>
    </fieldset>
  </form>
</template>
