<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const isOpen = ref(false)
const dropdownElement = ref(null)

const toggle = () => {
  isOpen.value = !isOpen.value
}

// Закрытие при клике вне компонента
const closeOnClick = (event) => {
  if (dropdownElement.value &&
    !event.composedPath().includes(dropdownElement.value)) {
    isOpen.value = false
  }
}

onMounted(() => {
  document.addEventListener('click', closeOnClick)
})

onBeforeUnmount(() => {
  document.removeEventListener('click', closeOnClick)
})
</script>
<template>
  <div ref="dropdownElement" class="collapse-dropdown">
    <div class="collapse-header">
      <h3 @click.stop="toggle">
        <slot name="header"></slot>
      </h3>
    </div>
    <small class="entry-meta">Posted on <span>
        <slot name="date"></slot>
      </span></small>
    <div class="collapse-content" :class="{ 'is-active': isOpen }">
      <div class="card card-body">
        <slot name="content"></slot>
      </div>
    </div>
  </div>
</template>

<style scoped>
.collapse-dropdown {
  position: relative;
  width: 100%;
  overflow: hidden;
}

.collapse-header {
  cursor: pointer;
}

.collapse-header h3 {
  font-size: 16px;
  font-weight: bold;
  color: #ccc;
}

.collapse-content {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease-out;
  background: white;
}

.collapse-content.is-active {
  max-height: 1000px;
  /* достаточно большое значение */
}

.collapse-content>* {
  padding: 16px;
}
</style>
