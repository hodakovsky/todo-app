<script setup>
import { ref, computed, onMounted, watch } from 'vue'

useHead({
  title: 'Задачи — Минималистичный To-Do',
  link: [
    {
      rel: 'stylesheet',
      href: 'https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap'
    }
  ]
})

const STORAGE_KEY = 'nuxt_todo_tasks_v1'

const newTaskText = ref('')
const tasks = ref([])
const filter = ref('all') // 'all' | 'active' | 'completed'
const isLoaded = ref(false)

// Загрузка из localStorage только на клиенте (чтобы избежать ошибок SSR в Nuxt)
onMounted(() => {
  try {
    const saved = localStorage.getItem(STORAGE_KEY)
    if (saved) {
      tasks.value = JSON.parse(saved)
    } else {
      // Демо-задачи при самом первом открытии
      tasks.value = [
        { id: 1, text: 'Проверить адаптивность интерфейса', completed: true },
        { id: 2, text: 'Залить репозиторий на GitHub', completed: false },
        { id: 3, text: 'Задеплоить проект на Vercel', completed: false }
      ]
    }
  } catch (e) {
    console.error('Ошибка чтения localStorage:', e)
  } finally {
    isLoaded.value = true
  }
})

// Автосохранение при любом изменении списка
watch(
  tasks,
  (updatedTasks) => {
    if (!isLoaded.value) return
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(updatedTasks))
    } catch (e) {
      console.error('Ошибка записи в localStorage:', e)
    }
  },
  { deep: true }
)

const addTask = () => {
  const text = newTaskText.value.trim()
  if (!text) return

  tasks.value.unshift({
    id: Date.now(),
    text,
    completed: false
  })
  newTaskText.value = ''
}

const toggleTask = (id) => {
  const task = tasks.value.find((t) => t.id === id)
  if (task) task.completed = !task.completed
}

const removeTask = (id) => {
  tasks.value = tasks.value.filter((t) => t.id !== id)
}

const clearCompleted = () => {
  tasks.value = tasks.value.filter((t) => !t.completed)
}

const filteredTasks = computed(() => {
  if (filter.value === 'active') return tasks.value.filter((t) => !t.completed)
  if (filter.value === 'completed') return tasks.value.filter((t) => t.completed)
  return tasks.value
})

const activeCount = computed(() => tasks.value.filter((t) => !t.completed).length)
const completedCount = computed(() => tasks.value.filter((t) => t.completed).length)
</script>

<template>
  <div class="page">
    <main class="container">
      <header class="header">
        <div>
          <span class="badge">Workspace</span>
          <h1 class="title">Список задач</h1>
        </div>
        <div class="stats" v-if="isLoaded">
          <span class="stats-num">{{ activeCount }}</span>
          <span class="stats-label">осталось</span>
        </div>
      </header>

      <!-- Форма добавления -->
      <form class="input-group" @submit.prevent="addTask">
        <input
          v-model="newTaskText"
          type="text"
          class="task-input"
          placeholder="Что нужно сделать?"
          maxlength="140"
        />
        <button type="submit" class="add-btn" :disabled="!newTaskText.trim()">
          Добавить
        </button>
      </form>

      <!-- Фильтры -->
      <div class="toolbar" v-if="tasks.length > 0">
        <div class="filters">
          <button
            type="button"
            class="filter-btn"
            :class="{ active: filter === 'all' }"
            @click="filter = 'all'"
          >
            Все ({{ tasks.length }})
          </button>
          <button
            type="button"
            class="filter-btn"
            :class="{ active: filter === 'active' }"
            @click="filter = 'active'"
          >
            Активные ({{ activeCount }})
          </button>
          <button
            type="button"
            class="filter-btn"
            :class="{ active: filter === 'completed' }"
            @click="filter = 'completed'"
          >
            Готовые ({{ completedCount }})
          </button>
        </div>

        <button
          v-if="completedCount > 0"
          type="button"
          class="clear-btn"
          @click="clearCompleted"
        >
          Очистить готовые
        </button>
      </div>

      <!-- Список задач -->
      <div v-if="isLoaded" class="list-wrapper">
        <TransitionGroup name="list" tag="ul" class="task-list" v-if="filteredTasks.length > 0">
          <li
            v-for="task in filteredTasks"
            :key="task.id"
            class="task-item"
            :class="{ completed: task.completed }"
          >
            <label class="checkbox-label">
              <input
                type="checkbox"
                :checked="task.completed"
                @change="toggleTask(task.id)"
                class="hidden-checkbox"
              />
              <span class="custom-checkbox">
                <svg v-if="task.completed" viewBox="0 0 14 14" fill="none">
                  <path
                    d="M2.5 7.5L5.5 10.5L11.5 3.5"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  />
                </svg>
              </span>
              <span class="task-text">{{ task.text }}</span>
            </label>

            <button
              type="button"
              class="delete-btn"
              title="Удалить задачу"
              @click="removeTask(task.id)"
            >
              <svg viewBox="0 0 20 20" fill="none">
                <path
                  d="M6 6L14 14M14 6L6 14"
                  stroke="currentColor"
                  stroke-width="1.75"
                  stroke-linecap="round"
                />
              </svg>
            </button>
          </li>
        </TransitionGroup>

        <div v-else class="empty-state">
          <p v-if="tasks.length === 0">Список пуст. Добавьте первую задачу выше.</p>
          <p v-else>В этой категории пока нет задач.</p>
        </div>
      </div>
    </main>
  </div>
</template>

<style>
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  background-color: #f6f6f7;
  color: #141416;
  -webkit-font-smoothing: antialiased;
}
</style>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 64px 16px;
}

.container {
  width: 100%;
  max-width: 560px;
  background: #ffffff;
  border: 1px solid #e5e5ea;
  border-radius: 20px;
  padding: 32px;
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.04);
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 28px;
}

.badge {
  display: inline-block;
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #71717a;
  margin-bottom: 6px;
}

.title {
  font-size: 28px;
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 1.1;
}

.stats {
  text-align: right;
  background: #f4f4f5;
  padding: 8px 14px;
  border-radius: 12px;
}

.stats-num {
  display: block;
  font-size: 18px;
  font-weight: 700;
  line-height: 1.1;
}

.stats-label {
  font-size: 11px;
  color: #71717a;
}

.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.task-input {
  flex: 1;
  height: 46px;
  padding: 0 16px;
  font-family: inherit;
  font-size: 15px;
  color: #141416;
  background: #fafafa;
  border: 1px solid #e4e4e7;
  border-radius: 12px;
  outline: none;
  transition: border-color 0.15s, background-color 0.15s;
}

.task-input:focus {
  background: #ffffff;
  border-color: #141416;
}

.add-btn {
  height: 46px;
  padding: 0 20px;
  font-family: inherit;
  font-size: 14px;
  font-weight: 600;
  color: #ffffff;
  background: #141416;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  transition: opacity 0.15s, transform 0.1s;
}

.add-btn:hover:not(:disabled) {
  opacity: 0.88;
}

.add-btn:active:not(:disabled) {
  transform: scale(0.98);
}

.add-btn:disabled {
  opacity: 0.35;
  cursor: not-allowed;
}

.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  padding-bottom: 16px;
  margin-bottom: 16px;
  border-bottom: 1px solid #f0f0f2;
}

.filters {
  display: flex;
  gap: 6px;
}

.filter-btn {
  padding: 6px 12px;
  font-family: inherit;
  font-size: 13px;
  font-weight: 500;
  color: #71717a;
  background: transparent;
  border: 1px solid transparent;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.15s;
}

.filter-btn:hover {
  color: #141416;
  background: #f4f4f5;
}

.filter-btn.active {
  color: #141416;
  background: #f4f4f5;
  border-color: #e4e4e7;
  font-weight: 600;
}

.clear-btn {
  font-family: inherit;
  font-size: 12px;
  font-weight: 500;
  color: #ef4444;
  background: transparent;
  border: none;
  cursor: pointer;
  padding: 6px 8px;
  border-radius: 6px;
}

.clear-btn:hover {
  background: #fef2f2;
}

.task-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.task-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 14px;
  background: #ffffff;
  border: 1px solid #ececef;
  border-radius: 12px;
  transition: border-color 0.15s, background-color 0.15s;
}

.task-item:hover {
  border-color: #d4d4d8;
}

.task-item.completed {
  background: #fafafa;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
  cursor: pointer;
  user-select: none;
  min-width: 0;
}

.hidden-checkbox {
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}

.custom-checkbox {
  flex-shrink: 0;
  width: 20px;
  height: 20px;
  border: 1.5px solid #c4c4cc;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ffffff;
  transition: all 0.15s;
}

.hidden-checkbox:checked + .custom-checkbox {
  background: #141416;
  border-color: #141416;
}

.custom-checkbox svg {
  width: 13px;
  height: 13px;
}

.task-text {
  font-size: 15px;
  line-height: 1.4;
  color: #141416;
  word-break: break-word;
  transition: color 0.15s;
}

.task-item.completed .task-text {
  color: #a1a1aa;
  text-decoration: line-through;
}

.delete-btn {
  flex-shrink: 0;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: none;
  border-radius: 8px;
  color: #a1a1aa;
  cursor: pointer;
  transition: color 0.15s, background-color 0.15s;
}

.delete-btn:hover {
  color: #ef4444;
  background: #fef2f2;
}

.delete-btn svg {
  width: 16px;
  height: 16px;
}

.empty-state {
  text-align: center;
  padding: 36px 16px;
  color: #8e8e93;
  font-size: 14px;
  background: #fafafa;
  border-radius: 12px;
  border: 1px dashed #e4e4e7;
}

/* Анимации списка */
.list-enter-active,
.list-leave-active {
  transition: all 0.2s ease;
}
.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}

@media (max-width: 480px) {
  .page {
    padding: 24px 12px;
  }
  .container {
    padding: 20px;
  }
  .input-group {
    flex-direction: column;
  }
  .add-btn {
    width: 100%;
  }
}
</style>