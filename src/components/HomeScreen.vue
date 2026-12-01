<script setup lang="ts">
import { computed, ref } from 'vue'
import type { CatalogEntry } from '../types/contest'
import { groupByCategory } from '../utils/contestCatalog'
import CreatorCredit from './CreatorCredit.vue'

const props = defineProps<{
  entries: readonly CatalogEntry[]
}>()

const baseUrl = import.meta.env.BASE_URL
const groups = computed(() => groupByCategory(props.entries))
const openCategory = ref<string | null>(groups.value[0]?.category ?? null)

function toggle(category: string): void {
  openCategory.value = openCategory.value === category ? null : category
}
</script>

<template>
  <main class="mx-auto grid max-w-6xl select-none gap-8 px-4 py-8 lg:min-h-dvh lg:content-center lg:gap-6 lg:py-6">
    <header>
      <h1 class="font-display text-5xl leading-none font-extrabold tracking-tight lg:text-6xl">Quizrush</h1>
      <div class="mt-3 flex flex-wrap items-baseline justify-between gap-x-6 gap-y-1">
        <p class="text-xl text-ink-soft">Choose a quiz to play.</p>
        <CreatorCredit />
      </div>
    </header>

    <nav aria-label="Quizzes" class="panel p-6 lg:p-8">
      <div class="grid gap-3 lg:max-h-[28rem] lg:overflow-y-auto">
        <section v-for="(group, index) in groups" :key="group.category" class="grid gap-3">
          <h2>
            <button
              :id="`category-${index}`"
              type="button"
              class="flex min-h-12 w-full items-center justify-between gap-4 rounded-tile px-1 text-left"
              :aria-expanded="openCategory === group.category"
              :aria-controls="`category-${index}-quizzes`"
              @click="toggle(group.category)"
            >
              <span class="font-display text-3xl leading-tight font-extrabold">{{ group.category }}</span>
              <span class="flex items-center gap-3 text-lg font-bold text-ink-soft">
                {{ group.entries.length }} {{ group.entries.length === 1 ? 'quiz' : 'quizzes' }}
                <svg
                  aria-hidden="true"
                  viewBox="0 0 24 24"
                  class="size-7 transition-transform"
                  :class="openCategory === group.category ? 'rotate-180' : ''"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="3"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m6 9 6 6 6-6" />
                </svg>
              </span>
            </button>
          </h2>
          <ul
            v-show="openCategory === group.category"
            :id="`category-${index}-quizzes`"
            :aria-labelledby="`category-${index}`"
            class="grid gap-5 px-1 pb-2 sm:grid-cols-2 lg:grid-cols-3"
          >
            <li v-for="entry in group.entries" :key="entry.slug" class="grid">
              <a :href="`${baseUrl}${entry.slug}/`" class="btn btn-large px-6 text-center">{{ entry.title }}</a>
            </li>
          </ul>
        </section>
      </div>
    </nav>
  </main>
</template>
