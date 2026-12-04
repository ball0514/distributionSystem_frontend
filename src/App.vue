<script setup lang="ts">
// import { RouterLink, RouterView } from 'vue-router'
// import HelloWorld from './components/HelloWorld.vue'

import { computed } from 'vue'
import { RouterView, useRoute } from 'vue-router'
import FirstBoxBubble from './components/FirstBoxBubble.vue'
import SearchBubble from './components/SearchBubble.vue'
import PrintPage from './components/PrintPage.vue'
import { usePrintItemsStore } from '@/stores/usePrintItemsStore'

const route = useRoute()
const printItemsStore = usePrintItemsStore()

const isNotHome = computed(() => {
  return route.path !== '/' && !route.path.startsWith('/periodEdit')
})
</script>

<template>
  <v-app>
    <!-- <header>
      <img alt="Vue logo" class="logo" src="@/assets/logo.svg" width="125" height="125" />

      <div class="wrapper">
        <HelloWorld msg="You did it!" />

        <nav>
          <RouterLink to="/">Home</RouterLink>
          <RouterLink to="/about">About</RouterLink>
        </nav>
      </div>
    </header> -->
    <FirstBoxBubble v-if="isNotHome && !printItemsStore.printStatus" />
    <SearchBubble v-if="isNotHome && !printItemsStore.printStatus" />
    <PrintPage v-if="printItemsStore.printStatus" />
    <RouterView :key="$route.fullPath" />
  </v-app>
</template>

<style scoped>
header {
  line-height: 1.5;
  max-height: 100vh;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

nav {
  width: 100%;
  font-size: 12px;
  text-align: center;
  margin-top: 2rem;
}

nav a.router-link-exact-active {
  color: var(--color-text);
}

nav a.router-link-exact-active:hover {
  background-color: transparent;
}

nav a {
  display: inline-block;
  padding: 0 1rem;
  border-left: 1px solid var(--color-border);
}

nav a:first-of-type {
  border: 0;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }

  nav {
    text-align: left;
    margin-left: -1rem;
    font-size: 1rem;

    padding: 1rem 0;
    margin-top: 1rem;
  }
}

th,
td {
  border: 1px solid black;
  margin: 0;
}
</style>
