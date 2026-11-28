<script setup lang="ts">
import { todoQuotes } from "../todoQuotes";

const quote = todoQuotes[Math.floor(Math.random() * todoQuotes.length)];
</script>

<template>
  <figure class="todo-quote">
    <blockquote :cite="quote.url">{{ quote.text }}</blockquote>
    <figcaption>
      <a :href="quote.url" target="_blank" rel="noreferrer">{{ quote.source }}</a>
    </figcaption>
  </figure>
</template>

<style scoped>
.todo-quote {
  margin: 0 0 var(--space-6);
  padding-inline-start: var(--space-3);
  border-inline-start: 2px solid var(--color-accent);
}

blockquote {
  margin: 0;
  font-weight: 600;
  overflow-wrap: anywhere;
}

figcaption {
  margin-top: var(--space-1);
  color: var(--color-ink-muted);
  font-size: var(--text-xs);
}

a {
  color: inherit;
  text-underline-offset: 0.2em;
}
</style>
