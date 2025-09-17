<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

// Состояние для отслеживания прокрутки
const isScrolled = ref(false)

// Функция обработки события прокрутки
const handleScroll = () => {
  const scrollTop = window.pageYOffset || document.documentElement.scrollTop
  isScrolled.value = scrollTop > 10
}

// Добавление обработчика при монтировании компонента
onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

// Удаление обработчика при уничтожении компонента
onBeforeUnmount(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>
<template>
  <nav class="top-nav" :class="{ 'navbar-scroll': isScrolled }">
    <ul>
      <li><a href="https://www.facebook.com/AlvheimOfficial" target="_blank" title="Official Facebook"><i
            class="icon-facebook"></i></a></li>
      <li><a href="https://vk.com/alvheim" target="_blank"><i class="icon-vkontakte" title="Official VK"></i></a>
      </li>
      <li><a href="https://alvheim.bandcamp.com/" target="_blank"><i class="icon-bandcamp"
            title="Official Bandcamp"></i></a></li>
      <li><a href="https://www.reverbnation.com/alvheim" target="_blank"><i class="icon-star"
            title="Official ReverbNation"></i></a></li>
      <li><a href="https://www.youtube.com/user/AlvheimHorde" target="_blank"><i class="icon-youtube"
            title="Official YouTube"></i></a></li>
      <li><a href="https://soundcloud.com/alvheim" target="_blank"><i class="icon-soundcloud"
            title="Official SoundCloud"></i></a></li>
    </ul>
  </nav>
</template>
