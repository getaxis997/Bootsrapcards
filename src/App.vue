<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4">Моя коллекция</h1>

    <!-- Форма добавления -->
    <div class="row">
      <div class="col-md-8 offset-md-2">
        <form @submit.prevent="addItem" class="mb-4">
          <div class="mb-3">
            <input
              v-model="newItem.title"
              type="text"
              class="form-control"
              placeholder="Название"
              required
            />
          </div>
          <div class="mb-3">
            <textarea
              v-model="newItem.description"
              class="form-control"
              placeholder="Описание"
              rows="2"
              required
            ></textarea>
          </div>
          <div class="mb-3">
            <input
              v-model="newItem.imageUrl"
              type="text"
              class="form-control"
              placeholder="URL фото (необязательно)"
            />
          </div>
          <button class="btn btn-primary" type="submit">Добавить</button>
        </form>
      </div>
    </div>

    <!-- Управление сортировкой -->
    <div class="row mb-3">
      <div class="col-md-4 offset-md-8">
        <select v-model="sortType" class="form-select">
          <option value="date">По дате добавления (новые → старые)</option>
          <option value="titleAsc">По названию (А → Я)</option>
          <option value="titleDesc">По названию (Я → А)</option>
        </select>
      </div>
    </div>

    <!-- Сетка карточек -->
    <div class="row">
      <div
        v-for="item in sortedItems"
        :key="item.id"
        class="col-md-4 mb-3"
      >
        <div class="card h-100">
          <img
            v-if="item.imageUrl"
            :src="item.imageUrl"
            class="card-img-top"
            alt="Фото"
            style="height: 200px; object-fit: cover;"
            @error="handleImageError(item)"
          />
          <div
            v-else
            class="card-img-top bg-secondary d-flex align-items-center justify-content-center"
            style="height: 200px; color: white;"
          >
            Нет фото
          </div>
          <div class="card-body">
            <h5 class="card-title">{{ item.title }}</h5>
            <p class="card-text">{{ item.description }}</p>
            <small class="text-muted">Добавлено: {{ formatDate(item.date) }}</small>
          </div>
          <div class="card-footer">
            <button
              @click="removeItem(item.id)"
              class="btn btn-sm btn-danger"
            >
              Удалить
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Пустое состояние -->
    <div v-if="items.length === 0" class="alert alert-info text-center mt-4">
      Коллекция пуста. Добавьте первый элемент!
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const items = ref([])
const newItem = ref({
  title: '',
  description: '',
  imageUrl: ''
})
const sortType = ref('date')

const addItem = () => {
  if (!newItem.value.title || !newItem.value.description) return

  items.value.push({
    id: Date.now(),
    title: newItem.value.title,
    description: newItem.value.description,
    imageUrl: newItem.value.imageUrl || null,
    date: Date.now()
  })

  // Очистка формы
  newItem.value = {
    title: '',
    description: '',
    imageUrl: ''
  }
}

const removeItem = (id) => {
  items.value = items.value.filter(item => item.id !== id)
}

const handleImageError = (item) => {
  item.imageUrl = null
}

const formatDate = (timestamp) => {
  return new Date(timestamp).toLocaleString()
}

// Сортировка
const sortedItems = computed(() => {
  const list = [...items.value]
  if (sortType.value === 'titleAsc') {
    return list.sort((a, b) => a.title.localeCompare(b.title))
  } else if (sortType.value === 'titleDesc') {
    return list.sort((a, b) => b.title.localeCompare(a.title))
  } else {
    // по дате (новые первые)
    return list.sort((a, b) => b.date - a.date)
  }
})
</script>

<style scoped>
.card-img-top {
  border-bottom: 1px solid #dee2e6;
}
</style>