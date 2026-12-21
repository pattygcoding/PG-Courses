<script setup lang="ts">
import { RouterLink } from 'vue-router'
import { site } from '../site'
import IconLink from './IconLink.vue'
import ThemeToggle from './ThemeToggle.vue'
</script>

<template>
  <header class="sticky top-0 z-30 border-b border-line/5 bg-ink-900/80 backdrop-blur">
    <div class="shell flex flex-wrap items-center gap-x-4 gap-y-3 py-3">
      <RouterLink
        to="/"
        class="micro text-fg-dim transition hover:text-accent focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-accent/40"
      >
        {{ site.brand }}
      </RouterLink>

      <div class="ml-auto flex items-center gap-2">
        <IconLink :href="site.repoUrl" label="PG-Courses on GitHub" title="PG-Courses on GitHub">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="16"
            height="16"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          ><path d="M9 19c-4.3 1.4 -4.3 -2.5 -6 -3m12 5v-3.5c0 -1 .1 -1.4 -.5 -2c2.8 -.3 5.5 -1.4 5.5 -6a4.6 4.6 0 0 0 -1.3 -3.2a4.2 4.2 0 0 0 -.1 -3.2s-1.1 -.3 -3.5 1.3a12.3 12.3 0 0 0 -6.2 0c-2.4 -1.6 -3.5 -1.3 -3.5 -1.3a4.2 4.2 0 0 0 -.1 3.2a4.6 4.6 0 0 0 -1.3 3.2c0 4.6 2.7 5.7 5.5 6c-.6 .6 -.6 1.2 -.5 2v3.5" /></svg>
        </IconLink>

        <ThemeToggle />
      </div>
    </div>
  </header>
</template>
