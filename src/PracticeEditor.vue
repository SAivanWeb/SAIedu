<script setup lang="ts">
import { onMounted, onUnmounted, ref, watch } from 'vue'
import { NButton } from 'naive-ui'
import { defaultKeymap, history, historyKeymap, indentWithTab } from '@codemirror/commands'
import { json, jsonParseLinter } from '@codemirror/lang-json'
import { defaultHighlightStyle, indentOnInput, syntaxHighlighting } from '@codemirror/language'
import { linter, lintGutter } from '@codemirror/lint'
import { Compartment, EditorState, Transaction } from '@codemirror/state'
import { EditorView, keymap, lineNumbers, placeholder } from '@codemirror/view'

const props = defineProps<{ value: string; label: string; language?: string }>()
const emit = defineEmits<{ 'update:value': [value: string] }>()

const host = ref<HTMLElement>()
const jsonMode = ref(/^(json|application\/json)$/i.test(props.language ?? ''))
const language = new Compartment()
let editor: EditorView | undefined

function languageExtensions() {
  return jsonMode.value
    ? [json(), indentOnInput(), linter(jsonParseLinter()), lintGutter(), lineNumbers(), syntaxHighlighting(defaultHighlightStyle)]
    : props.language ? lineNumbers() : EditorView.lineWrapping
}

onMounted(() => {
  editor = new EditorView({
    parent: host.value,
    state: EditorState.create({
      doc: props.value,
      extensions: [
        history(),
        keymap.of([...defaultKeymap, ...historyKeymap, indentWithTab]),
        placeholder('Напиши свой ответ'),
        EditorView.contentAttributes.of({ 'aria-label': props.label }),
        language.of(languageExtensions()),
        EditorView.updateListener.of(update => {
          if (!update.docChanged) return
          const value = update.state.doc.toString()
          if (value !== props.value.replace(/\r\n?/g, '\n')) emit('update:value', value)
        }),
      ],
    }),
  })
})

watch(() => props.value, value => {
  if (!editor || editor.state.doc.toString() === value.replace(/\r\n?/g, '\n')) return
  editor.dispatch({ changes: { from: 0, to: editor.state.doc.length, insert: value },
    annotations: Transaction.addToHistory.of(false) })
})

watch(jsonMode, () => {
  editor?.dispatch({ effects: language.reconfigure(languageExtensions()) })
})

onUnmounted(() => editor?.destroy())
</script>

<template>
  <div class="practice-editor-toolbar">
    <NButton size="tiny" secondary :type="jsonMode ? 'primary' : 'default'"
      :aria-pressed="jsonMode" @click="jsonMode = !jsonMode">Режим JSON</NButton>
    <span>Esc, затем Tab — выйти из редактора</span>
  </div>
  <div ref="host" class="practice-code-editor"></div>
</template>
