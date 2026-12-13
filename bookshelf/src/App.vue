<template>
    <div class="app" :class="{ 'app--sidebar-open': ui.isSidebarOpen }">
        <AppHeader class="app__header" />

        <div class="app__body">
            <div v-if="ui.isSidebarOpen" class="app__backdrop" @click="ui.closeSidebar()" />
            <AppSidebar id="app-sidebar" class="app__sidebar" />
            <main class="app__main">
                <RouterView />
            </main>
        </div>
    </div>
</template>

<script setup lang='ts'>
import { onBeforeUnmount, watch } from 'vue';
import { useRoute } from 'vue-router';
import AppHeader from './components/layout/AppHeader.vue';
import AppSidebar from './components/layout/AppSidebar.vue';
import { useUiStore } from '@/stores/ui';

const ui = useUiStore()
const route = useRoute()

watch(() => route.fullPath, () => ui.closeSidebar())

const desktopQuery = window.matchMedia('(min-width: 1024px)')
const handleDesktop = (event: MediaQueryListEvent) => {
    if (event.matches) ui.closeSidebar()
}
desktopQuery.addEventListener('change', handleDesktop)

onBeforeUnmount(() => desktopQuery.removeEventListener('change', handleDesktop))
</script>

<style scoped lang="scss">
@use '@/assets/styles/variables' as *;
.app {
    height: 100vh;
    display: flex;
    flex-direction: column;
    padding: 0 30px;
}

.app__header {
    height: 64px;
    flex-shrink: 0;
    padding: $spacing-xl 0 0 0;
}

.app__body {
    flex: 1;
    display: flex;
    overflow: hidden;
}

.app__sidebar {
    width: 240px;
    flex-shrink: 0;
    overflow-y: auto;
}

.app__main {
    flex: 1;
    padding: $spacing-lg $spacing-3xl;
    overflow-y: auto;
}

@media (max-width: 1023px) {
    .app {
        padding: 0 $spacing-base;
    }

    .app__sidebar {
        position: fixed;
        top: 64px;
        left: 0;
        bottom: 0;
        width: 240px;
        background: $color-white;
        box-shadow: $shadow-card;
        z-index: 30;
        transform: translateX(-100%);
        visibility: hidden;
        transition: transform $transition-fast, visibility $transition-fast;
    }

    .app--sidebar-open .app__sidebar {
        transform: translateX(0);
        visibility: visible;
    }

    .app__backdrop {
        position: fixed;
        inset: 64px 0 0 0;
        background: rgba(0, 0, 0, 0.4);
        z-index: 20;
    }

    .app__main {
        padding: $spacing-lg $spacing-base;
    }
}
</style>