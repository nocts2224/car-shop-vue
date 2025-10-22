<template>
  <div class="min-vh-100 d-flex justify-content-center align-items-center bg-light">
    <div class="card shadow-lg border-0 w-100" style="max-width: 700px;">
      <div class="card-body p-5">
        <h1 class="text-center mb-4 text-primary fw-bold">Task Manager</h1>

        <!-- Add / Edit Task Form -->
        <form @submit.prevent="saveTask" class="d-flex gap-2 mb-4">
          <input
            type="text"
            v-model="taskInput"
            class="form-control form-control-lg"
            placeholder="Enter a new task..."
          />
          <button
            type="submit"
            class="btn btn-lg px-4"
            :class="editIndex !== null ? 'btn-warning' : 'btn-primary'"
          >
            {{ editIndex !== null ? 'Update' : 'Add' }}
          </button>
        </form>

        <!-- Task List -->
        <div v-if="tasks.length" class="list-group">
          <div
            v-for="(task, index) in tasks"
            :key="task.id"
            class="list-group-item d-flex justify-content-between align-items-center"
          >
            <!-- Checkbox + Label -->
            <div class="form-check d-flex align-items-center">
              <input
                type="checkbox"
                v-model="task.completed"
                class="form-check-input me-2"
                @change="updateLocalStorage"
              />
              <label
                class="form-check-label fs-5"
                :class="{
                  'text-decoration-line-through text-muted': task.completed
                }"
              >
                {{ task.title }}
              </label>
            </div>

            <!-- Action Buttons -->
            <div class="btn-group btn-group-sm">
              <button
                class="btn btn-outline-secondary"
                @click="editTask(index)"
              >
                <i class="bi bi-pencil"></i>
              </button>
              <button
                class="btn btn-outline-danger"
                @click="deleteTask(index)"
              >
                <i class="bi bi-trash"></i>
              </button>
            </div>
          </div>
        </div>

        <!-- No Task Message -->
        <p v-else class="text-center text-muted my-4 fs-5">
          No tasks yet. Add one above.
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from "vue";

const taskInput = ref("");
const tasks = ref([]);
const editIndex = ref(null);

// Load tasks from localStorage on mount
onMounted(() => {
  const stored = JSON.parse(localStorage.getItem("tasks")) || [];
  tasks.value = stored;
});

// Watch for task changes and auto-save
watch(
  tasks,
  (newVal) => {
    localStorage.setItem("tasks", JSON.stringify(newVal));
  },
  { deep: true }
);

// Add or update a task
const saveTask = () => {
  const trimmed = taskInput.value.trim();
  if (!trimmed) return;

  if (editIndex.value !== null) {
    tasks.value[editIndex.value].title = trimmed;
    editIndex.value = null;
  } else {
    tasks.value.push({
      id: Date.now(),
      title: trimmed,
      completed: false,
    });
  }

  taskInput.value = "";
};

// Edit task
const editTask = (index) => {
  taskInput.value = tasks.value[index].title;
  editIndex.value = index;
};

// Delete task
const deleteTask = (index) => {
  if (confirm("Delete this task?")) {
    tasks.value.splice(index, 1);
  }
};

// Manually update localStorage (for checkbox)
const updateLocalStorage = () => {
  localStorage.setItem("tasks", JSON.stringify(tasks.value));
};
</script>
