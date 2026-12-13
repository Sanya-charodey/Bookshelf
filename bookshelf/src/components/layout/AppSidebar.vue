<template>
    <aside class="sidebar">

        <div class="sidebar__wrap-btn">
            <RouterLink v-if="authStore.isAuthenticated" to="/shelf" class="sidebar__my-book">Мои книги</RouterLink>
            <form class="sidebar__search" @submit.prevent="onSubmit">
                <input class="sidebar__input" type="search" placeholder="Поиск" v-model="store.searchQuery"
                    @input="onSearch">
            </form>
        </div>

        <span class="sidebar__text">Жанры:</span>

        <div class="sidebar__genres">
            <label
                v-for="genre in GENRES"
                :key="genre.value"
                class="sidebar__genre"
                :class="{ 'sidebar__genre--checked': genreStore.isSelected(genre.value) }"
            >
                <input
                    type="checkbox"
                    class="sidebar__checkbox"
                    :checked="genreStore.isSelected(genre.value)"
                    @change="genreStore.toggle(genre.value)"
                />
                {{ genre.label }}
            </label>
        </div>

        <button
            v-if="genreStore.hasSelection"
            class="sidebar__clear"
            @click="genreStore.clear()"
        >
            Сбросить жанры
        </button>
    </aside>
</template>

<script setup lang='ts'>
import { useAuthStore } from '@/stores/auth';
import { useBookStore } from '@/stores/books';
import { useGenreStore, GENRES } from '@/stores/genres';
import { useUiStore } from '@/stores/ui';

const authStore = useAuthStore()
const store = useBookStore()
const genreStore = useGenreStore()
const ui = useUiStore()

let debounceTimer: ReturnType<typeof setTimeout>

const onSearch = () => {
    clearTimeout(debounceTimer)
    debounceTimer = setTimeout(async () => {
        await store.fetchSearchBooks()
    }, 500)
}

const onSubmit = async () => {
    clearTimeout(debounceTimer)
    await store.fetchSearchBooks()
    ui.closeSidebar()
}
</script>

<style scoped lang="scss">
@use '@/assets/styles/variables' as *;

.sidebar {
    padding: 0 $spacing-base;
}

.sidebar__text {
    display: block;
    padding: 10px 0;
    font-size: $font-size-sm;
    font-weight: $font-weight-semibold;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    color: $color-text-light;
}

.sidebar__genres {
    display: flex;
    flex-direction: column;
    gap: $spacing-sm;
    padding-bottom: $spacing-md;
}

.sidebar__genre {
    position: relative;
    display: block;
    padding: $spacing-xs $spacing-base;
    border: 1px solid $color-border;
    border-radius: $radius-sm;
    cursor: pointer;
    font-size: $font-size-btn;
    color: $color-text-primary;
    background: $color-white;
    transition: border-color $transition-fast, background $transition-fast;
}

.sidebar__genre:hover {
    border-color: $color-primary;
    background: $hover-bg-subtle;
}

.sidebar__genre--checked {
    border-color: $color-primary;
    color: $color-primary;
    font-weight: $font-weight-medium;
    background: $hover-bg;
}

.sidebar__checkbox {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border: 0;
}

.sidebar__wrap-btn {
    display: flex;
    flex-direction: column;
    gap: 10px;
    padding-bottom: $spacing-md;
    border-bottom: 1px solid $color-border;
}

.sidebar__search {
    display: flex;
}

.sidebar__input {
    flex: 1;
    padding: $spacing-xs $spacing-base;
    border: 1px solid $color-border;
    border-radius: $radius-sm;
    font-size: $font-size-btn;
    color: $color-text-primary;
    background: $color-white;
    outline: none;
    transition: border-color $transition-fast;

    &::placeholder {
        color: $color-placeholder;
    }

    &:focus {
        border-color: $color-primary;
    }

    &::-webkit-search-cancel-button {
        cursor: pointer;
    }
}

.sidebar__my-book {
    display: block;
    padding: $spacing-xs $spacing-md;
    border: 1px solid $color-primary;
    border-radius: $radius-sm;
    color: $color-primary;
    font-size: $font-size-btn;
    font-weight: $font-weight-medium;
    text-align: center;
    text-decoration: none;
    background: transparent;
    transition: all $transition-fast;

    &:hover {
        background: $hover-bg;
    }
}

.sidebar__clear {
    display: block;
    width: 100%;
    padding: $spacing-xs $spacing-base;
    border: 1px solid $color-border;
    border-radius: $radius-sm;
    font-size: $font-size-btn;
    color: $color-text-muted;
    background: $color-white;
    cursor: pointer;
    transition: border-color $transition-fast, background $transition-fast, color $transition-fast;

    &:hover {
        border-color: $color-primary;
        color: $color-primary;
        background: $hover-bg-subtle;
    }
}
</style>