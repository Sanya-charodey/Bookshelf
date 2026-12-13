<template>
    <header>
        <div class="wrap">
            <div class="header-left">
                <button
                    type="button"
                    class="burger"
                    :aria-expanded="ui.isSidebarOpen"
                    aria-controls="app-sidebar"
                    :aria-label="ui.isSidebarOpen ? 'Закрыть меню' : 'Открыть меню'"
                    @click="ui.toggleSidebar()"
                >
                    <IconClose v-if="ui.isSidebarOpen" class="burger__icon" />
                    <IconBurger v-else class="burger__icon" />
                </button>
                <div class="logo header-logo">
                    <router-link to="/" class="logo-link">
                        <Applogo />
                    </router-link>
                </div>
            </div>
            <div class="btn-wrap">
                <template v-if="auth.isAuthenticated">
                    <span class="user-name">Привет, {{ auth.user?.name }}</span>
                    <button class="btn btn--secondary" @click="auth.logout()">Выйти</button>
                </template>

                <template v-else>
                    <button class="btn btn--primary" @click="auth.login()">Вход</button>
                </template>
            </div>
        </div>
    </header>
</template>

<script setup lang='ts'>
import { useAuthStore } from '@/stores/auth';
import { useUiStore } from '@/stores/ui';
import { IconBurger, IconClose } from '@/components/icons';
import Applogo from '../icons/Applogo.vue';

const auth = useAuthStore()
const ui = useUiStore()
</script>

<style scoped lang="scss">
@use '@/assets/styles/variables' as *;

.wrap {
    display: flex;
    justify-content: space-between;
    padding: 0 $spacing-base;
}

.header-left {
    display: flex;
    align-items: center;
    gap: $spacing-md;
}

.burger {
    display: none;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    padding: 0;
    border: none;
    border-radius: $radius-sm;
    color: $color-text-primary;
    background: transparent;
    cursor: pointer;
    transition: background $transition-fast;

    &:hover {
        background: $hover-bg;
    }
}

.burger__icon {
    width: 24px;
    height: 24px;
}

@media (max-width: 1023px) {
    .burger {
        display: inline-flex;
    }

    .header-logo :deep(svg) {
        display: none;
    }
}

.btn-wrap {
    display: flex;
    gap: $spacing-xl;
    align-items: center;
}

.logo-link {
    text-decoration: none;
}

.btn {
    padding: $spacing-sm $spacing-md;
    border-radius: $radius-sm;
    font-size: $font-size-btn;
    cursor: pointer;
    background: transparent;
    transition: border-color $transition-fast, color $transition-fast, background $transition-fast;
}

.btn--primary {
    border: 1px solid $color-primary;
    color: $color-primary;

    &:hover {
        background: $hover-bg;
    }
}

.btn--secondary {
    border: 1px solid $color-border;
    color: $color-text-muted;

    &:hover {
        border-color: $color-primary;
        color: $color-primary;
        background: $hover-bg-subtle;
    }
}

@media (max-width: 424px) {
    .header-left {
        gap: 5px;
    }

    .btn-wrap {
        gap: 10px;
    }

    .header-logo :deep(svg) {
        display: block;
    }

    .header-logo :deep(.logo-text) {
        display: none;
    }
}
</style>