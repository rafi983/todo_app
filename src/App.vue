<template>
  <main class="app" :class="theme">
    <section class="hero-bg" />

    <section class="content" aria-label="Todo application">
      <header class="header">
        <h1>TODO</h1>
        <button class="theme-toggle" type="button" aria-label="Toggle theme" @click="toggleTheme">
          <img :src="themeIcon" alt="">
        </button>
      </header>

      <form class="new-todo" @submit.prevent="addTodo">
        <span class="circle" aria-hidden="true" />
        <label for="new-todo-input" class="sr-only">Create a new todo</label>
        <input
          id="new-todo-input"
          v-model.trim="newTodo"
          type="text"
          placeholder="Create a new todo..."
          autocomplete="off"
        >
      </form>

      <section class="card" aria-live="polite">
        <ul class="todo-list">
          <li v-for="todo in filteredTodos" :key="todo.id" class="todo-item">
            <button
              class="check-btn"
              :class="{ checked: todo.completed }"
              type="button"
              aria-label="Toggle todo"
              @click="toggleTodo(todo.id)"
            >
              <img v-if="todo.completed" :src="iconCheck" alt="">
            </button>

            <p class="todo-text" :class="{ completed: todo.completed }">{{ todo.text }}</p>

            <button class="delete-btn" type="button" aria-label="Delete todo" @click="removeTodo(todo.id)">
              <img :src="iconCross" alt="">
            </button>
          </li>
        </ul>

        <footer class="list-footer">
          <p>{{ remainingCount }} items left</p>

          <div class="filters desktop-filters" role="tablist" aria-label="Filter tasks">
            <button
              v-for="option in filterOptions"
              :key="`desktop-${option}`"
              class="filter"
              :class="{ active: filter === option }"
              type="button"
              @click="filter = option"
            >
              {{ option }}
            </button>
          </div>

          <button class="clear-btn" type="button" :disabled="!completedCount" @click="clearCompleted">
            Clear Completed
          </button>
        </footer>
      </section>

      <section class="mobile-filters" role="tablist" aria-label="Filter tasks">
        <button
          v-for="option in filterOptions"
          :key="`mobile-${option}`"
          class="filter"
          :class="{ active: filter === option }"
          type="button"
          @click="filter = option"
        >
          {{ option }}
        </button>
      </section>

      <p class="drag-note">Drag and drop to reorder list</p>
    </section>
  </main>
</template>

<script>
import iconCheck from '../images/icon-check.svg'
import iconCross from '../images/icon-cross.svg'
import iconMoon from '../images/icon-moon.svg'
import iconSun from '../images/icon-sun.svg'

const initialTodos = [
  { id: 1, text: 'Complete online JavaScript course', completed: true },
  { id: 2, text: 'Jog around the park 3x', completed: false },
  { id: 3, text: '10 minutes meditation', completed: false },
  { id: 4, text: 'Read for 1 hour', completed: false },
  { id: 5, text: 'Pick up groceries', completed: false },
  { id: 6, text: 'Complete Todo App on Frontend Mentor', completed: false }
]

export default {
  name: 'App',
  data() {
    return {
      newTodo: '',
      theme: 'light',
      filter: 'All',
      filterOptions: ['All', 'Active', 'Completed'],
      todos: initialTodos,
      iconMoon,
      iconSun,
      iconCross,
      iconCheck
    }
  },
  computed: {
    filteredTodos() {
      if (this.filter === 'Active') {
        return this.todos.filter((todo) => !todo.completed)
      }

      if (this.filter === 'Completed') {
        return this.todos.filter((todo) => todo.completed)
      }

      return this.todos
    },
    completedCount() {
      return this.todos.filter((todo) => todo.completed).length
    },
    remainingCount() {
      return this.todos.length - this.completedCount
    },
    themeIcon() {
      return this.theme === 'light' ? this.iconMoon : this.iconSun
    }
  },
  methods: {
    addTodo() {
      if (!this.newTodo) {
        return
      }

      this.todos.unshift({
        id: Date.now(),
        text: this.newTodo,
        completed: false
      })

      this.newTodo = ''
    },
    toggleTodo(id) {
      this.todos = this.todos.map((todo) => {
        if (todo.id !== id) {
          return todo
        }

        return {
          ...todo,
          completed: !todo.completed
        }
      })
    },
    removeTodo(id) {
      this.todos = this.todos.filter((todo) => todo.id !== id)
    },
    clearCompleted() {
      this.todos = this.todos.filter((todo) => !todo.completed)
    },
    toggleTheme() {
      this.theme = this.theme === 'light' ? 'dark' : 'light'
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Josefin+Sans:wght@400;700&display=swap');

* {
  box-sizing: border-box;
}

body {
  margin: 0;
}

html,
body,
#app {
  margin: 0;
  padding: 0;
  min-height: 100%;
}

.app {
  --bg-desktop: url('../images/bg-desktop-light.jpg');
  --bg-mobile: url('../images/bg-mobile-light.jpg');
  --page-bg: hsl(0, 0%, 98%);
  --panel-bg: hsl(0, 0%, 100%);
  --text-main: hsl(235, 19%, 35%);
  --text-muted: hsl(236, 9%, 61%);
  --text-faded: hsl(233, 11%, 84%);
  --line: hsl(233, 11%, 84%);
  --filter-active: hsl(220, 98%, 61%);
  --shadow: rgba(194, 195, 214, 0.45);
  min-height: 100vh;
  position: relative;
  display: flow-root;
  margin: 0;
  background: var(--page-bg);
  font-family: 'Josefin Sans', sans-serif;
}

.app.dark {
  --bg-desktop: url('../images/bg-desktop-dark.jpg');
  --bg-mobile: url('../images/bg-mobile-dark.jpg');
  --page-bg: hsl(235, 21%, 11%);
  --panel-bg: hsl(235, 24%, 19%);
  --text-main: hsl(234, 39%, 85%);
  --text-muted: hsl(234, 11%, 52%);
  --text-faded: hsl(237, 14%, 26%);
  --line: hsl(237, 14%, 26%);
  --shadow: rgba(0, 0, 0, 0.35);
}

.hero-bg {
  position: absolute;
  inset: 0 0 auto;
  height: 300px;
  background-image: var(--bg-desktop);
  background-size: cover;
  background-position: center;
}

.content {
  position: relative;
  z-index: 1;
  width: min(540px, calc(100% - 48px));
  margin: 70px auto 0;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 36px;
}

.header h1 {
  margin: 0;
  color: hsl(0, 0%, 100%);
  letter-spacing: 0.56em;
  font-size: 2.5rem;
}

.theme-toggle {
  padding: 0;
  background: transparent;
  border: 0;
  cursor: pointer;
}

.new-todo,
.card,
.mobile-filters {
  background: var(--panel-bg);
  border-radius: 6px;
}

.new-todo {
  display: flex;
  align-items: center;
  padding: 0 20px;
  height: 64px;
  margin-bottom: 24px;
}

.circle {
  width: 24px;
  height: 24px;
  border: 1px solid var(--line);
  border-radius: 50%;
  flex-shrink: 0;
}

.new-todo input {
  width: 100%;
  margin-left: 16px;
  border: 0;
  outline: 0;
  font: inherit;
  font-size: 1.14rem;
  color: var(--text-main);
  background: transparent;
}

.new-todo input::placeholder {
  color: var(--text-muted);
}

.card {
  box-shadow: 0 28px 42px var(--shadow);
  overflow: hidden;
}

.todo-list {
  margin: 0;
  padding: 0;
  list-style: none;
}

.todo-item {
  display: flex;
  align-items: center;
  min-height: 64px;
  padding: 0 20px;
  border-bottom: 1px solid var(--line);
}

.check-btn {
  width: 24px;
  height: 24px;
  border: 1px solid var(--line);
  border-radius: 50%;
  background: transparent;
  cursor: pointer;
  display: grid;
  place-items: center;
  flex-shrink: 0;
}

.check-btn.checked {
  border: 0;
  background: linear-gradient(135deg, hsl(192, 100%, 67%), hsl(280, 87%, 65%));
}

.todo-text {
  margin: 0 0 0 16px;
  font-size: 1.14rem;
  color: var(--text-main);
}

.todo-text.completed {
  color: var(--text-faded);
  text-decoration: line-through;
}

.delete-btn {
  margin-left: auto;
  border: 0;
  background: transparent;
  cursor: pointer;
  opacity: 0;
  transition: opacity 0.2s;
}

.todo-item:hover .delete-btn {
  opacity: 1;
}

.list-footer {
  min-height: 52px;
  padding: 0 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: var(--text-muted);
  font-size: 0.9rem;
}

.filters {
  display: flex;
  gap: 16px;
}

.filter,
.clear-btn {
  border: 0;
  background: transparent;
  font: inherit;
  color: var(--text-muted);
  cursor: pointer;
}

.filter {
  font-weight: 700;
}

.filter.active {
  color: var(--filter-active);
}

.clear-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.mobile-filters {
  margin-top: 16px;
  height: 52px;
  display: none;
  justify-content: center;
  align-items: center;
}

.drag-note {
  text-align: center;
  color: var(--text-muted);
  margin: 48px 0 0;
  font-size: 0.95rem;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  border: 0;
}

@media (max-width: 700px) {
  .hero-bg {
    height: 200px;
    background-image: var(--bg-mobile);
  }

  .content {
    width: calc(100% - 48px);
    margin-top: 48px;
  }

  .header {
    margin-bottom: 28px;
  }

  .header h1 {
    font-size: 2rem;
  }

  .new-todo,
  .todo-item {
    min-height: 50px;
    height: 50px;
  }

  .new-todo input,
  .todo-text {
    font-size: 0.92rem;
  }

  .desktop-filters {
    display: none;
  }

  .mobile-filters {
    display: flex;
  }

  .delete-btn {
    opacity: 0.55;
  }
}
</style>
