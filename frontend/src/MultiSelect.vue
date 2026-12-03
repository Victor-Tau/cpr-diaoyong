<script setup lang="ts">
import { computed, onMounted, onUnmounted, useId, useTemplateRef } from 'vue'

const props = defineProps<{
  label: string
  placeholder: string
  options: { id: string, name: string }[]
  disabled: boolean
  selectAll?: boolean
}>()
const selected = defineModel<string[]>({ required: true })
const picker = useTemplateRef<HTMLDetailsElement>('picker')
const summary = useTemplateRef<HTMLElement>('summary')
const labelId = useId()
const selectionId = useId()
const unavailable = computed(() => props.disabled || !props.options.length)
const allSelected = computed({
  get: () => props.options.length > 0 && selected.value.length === props.options.length,
  set: checked => { selected.value = checked ? props.options.map(option => option.id) : [] },
})
const selection = computed(() => {
  if (props.selectAll && allSelected.value) return '全部'
  if (selected.value.length === 1) return props.options.find(option => option.id === selected.value[0])?.name ?? props.placeholder
  if (selected.value.length > 1) return `已选 ${selected.value.length} 项`
  return props.placeholder
})

function closeOutside(event: Event) {
  if (picker.value?.open && event.target instanceof Node && !picker.value.contains(event.target)) {
    picker.value.open = false
  }
}

function closeOnEscape(event: KeyboardEvent) {
  if (!picker.value?.open) return
  event.stopPropagation()
  picker.value.open = false
  summary.value?.focus()
}

onMounted(() => {
  document.addEventListener('click', closeOutside)
  document.addEventListener('focusin', closeOutside)
})
onUnmounted(() => {
  document.removeEventListener('click', closeOutside)
  document.removeEventListener('focusin', closeOutside)
})
</script>

<template>
  <div class="field">
    <span :id="labelId">{{ label }}</span>
    <details ref="picker" class="picker" @keydown.esc="closeOnEscape">
      <summary
        ref="summary"
        class="button secondary"
        :aria-labelledby="`${labelId} ${selectionId}`"
        :aria-disabled="unavailable"
        :tabindex="unavailable ? -1 : 0"
        @click="unavailable && $event.preventDefault()"
      >
        <span :id="selectionId">{{ selection }}</span>
      </summary>
      <fieldset class="choices" :aria-labelledby="labelId" :disabled="unavailable">
        <label v-if="selectAll" class="all-choice">
          <input v-model="allSelected" type="checkbox" :indeterminate="selected.length > 0 && !allSelected">
          全部
        </label>
        <label v-for="option in options" :key="option.id">
          <input v-model="selected" type="checkbox" :value="option.id">
          {{ option.name }}
        </label>
      </fieldset>
    </details>
  </div>
</template>

<style scoped>
.picker { position: relative; min-width: 0; }
.picker summary { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.picker summary[aria-disabled="true"] { opacity: .55; cursor: default; }
.choices {
  position: absolute;
  z-index: 1;
  inset: calc(100% + .25rem) auto auto 0;
  box-sizing: border-box;
  width: max-content;
  min-width: 100%;
  max-width: min(18rem, calc(100vw - 2rem));
  max-height: 13rem;
  overflow-y: auto;
  margin: 0;
  padding: .25rem;
  border: 1px solid var(--z-color-border-secondary, GrayText);
  border-radius: var(--z-border-radius, 6px);
  background: var(--z-color-bg-elevated, Canvas);
  box-shadow: 0 4px 12px rgb(0 0 0 / 15%);
}
.choices label {
  display: flex;
  align-items: center;
  gap: .5rem;
  cursor: pointer;
  padding: .375rem .5rem;
  overflow-wrap: anywhere;
}
.choices label:hover { background: var(--z-color-fill-secondary, ButtonFace); }
.choices input { margin: 0; accent-color: var(--z-color-primary, Highlight); }
.all-choice { border-bottom: 1px solid var(--z-color-border-secondary, GrayText); }
</style>
