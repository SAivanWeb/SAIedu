<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{ text: string }>()

const parts = computed(() => {
  const segments: { text: string; language?: string }[] = []
  const text = props.text.replace(/\r\n?/g, '\n')
  const fences = /^ {0,3}(`{3,})([^\s`]*?)[ \t]*\n([\s\S]*?)^ {0,3}\1`*[ \t]*$/gm
  let offset = 0

  for (const match of text.matchAll(fences)) {
    const prose = text.slice(offset, match.index).trim()
    if (prose) segments.push({ text: prose })
    segments.push({ text: match[3].replace(/\n$/, ''), language: match[2] || 'Код' })
    offset = match.index + match[0].length
  }

  const prose = text.slice(offset)
  if (prose.trim()) segments.push({ text: offset ? prose.trim() : prose })
  return segments
})
</script>

<template>
  <div class="example-content">
    <template v-for="(part, index) in parts" :key="index">
      <div v-if="part.language" class="block-code">
        <div class="code-language">{{ part.language }}</div>
        <pre tabindex="0"><code>{{ part.text }}</code></pre>
      </div>
      <p v-else class="multiline">{{ part.text }}</p>
    </template>
  </div>
</template>
