<template>
  <div class="min-vh-100 d-flex justify-content-center align-items-center bg-light">
    <div class="card shadow-lg border-0 w-100" style="max-width: 700px;">
      <div class="card-body p-5">
        <h1 class="text-center mb-4 text-black fw-bold">Car Manager</h1>

        <!-- Add / Edit Car Form -->
        <form @submit.prevent="saveCar" class="d-flex gap-2 mb-4">
          <input
            type="text"
            v-model="carInput"
            class="form-control form-control-lg"
            placeholder="Enter a new Car..."
          />
          <button
            type="submit"
            class="btn btn-lg px-4"
            :class="editIndex !== null
              ? 'btn-warning'
              : 'bg-black text-white border border-black'"
            onmouseover="this.classList.remove('bg-black','text-white'); this.classList.add('bg-white','text-black');"
            onmouseout="this.classList.remove('bg-white','text-black'); this.classList.add('bg-black','text-white');"
          >
            {{ editIndex !== null ? 'Update' : 'Add' }}
          </button>
        </form>

        <!-- Car List -->
        <div v-if="cars.length" class="list-group">
          <div
            v-for="(car, index) in cars"
            :key="car.id"
            class="list-group-item d-flex justify-content-between align-items-center"
          >
            <!-- Checkbox + Label -->
            <div class="form-check d-flex align-items-center">
              <input
                type="checkbox"
                v-model="car.completed"
                class="form-check-input me-2"
                @change="updateLocalStorage"
              />
              <label
                class="form-check-label fs-5"
                :class="{
                  'text-decoration-line-through text-muted': car.completed
                }"
              >
                {{ car.title }}
              </label>
            </div>

            <!-- Buttons -->
            <div class="btn-group btn-group-sm">
              <button
                class="btn btn-outline-secondary"
                @click="editCar(index)"
              >
                <i class="bi bi-pencil"></i>
              </button>
              <button
                class="btn btn-outline-danger"
                @click="deleteCar(index)"
              >
                <i class="bi bi-trash"></i>
              </button>
            </div>
          </div>
        </div>

        <p v-else class="text-center text-muted my-4 fs-5">
          No Cars yet. Add one above.
        </p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from "vue";

const carInput = ref("");
const cars = ref([]);
const editIndex = ref(null);

// load cars
onMounted(() => {
  const stored = JSON.parse(localStorage.getItem("cars")) || [];
  cars.value = stored;
});

// watch for changes
watch(
  cars,
  (newVal) => {
    localStorage.setItem("cars", JSON.stringify(newVal));
  },
  { deep: true }
);

// add or update
const saveCar = () => {
  const trimmed = carInput.value.trim();
  if (!trimmed) return;

  if (editIndex.value !== null) {
    cars.value[editIndex.value].title = trimmed;
    editIndex.value = null;
  } else {
    cars.value.push({
      id: Date.now(),
      title: trimmed,
      completed: false,
    });
  }

  carInput.value = "";
};

// editing
const editCar = (index) => {
  carInput.value = cars.value[index].title;
  editIndex.value = index;
};

// deleting
const deleteCar = (index) => {
  if (confirm("Delete this car?")) {
    cars.value.splice(index, 1);
  }
};

// update local storage
const updateLocalStorage = () => {
  localStorage.setItem("cars", JSON.stringify(cars.value));
};
</script>
