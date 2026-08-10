<template>
  <div class="custom-radio-group">
    <el-radio-group v-model="selectedValue" class="custom-radio-group__options">
      <div v-for="opt in choices" :key="opt.id" class="radio-row">
        <el-radio :label="opt.label">
          {{ opt.label }}
        </el-radio>

        <el-input
          v-if="opt.label === otherLabel && showOtherInput"
          v-model="customText"
          placeholder="請輸入其他內容"
          class="other-input"
          @input="handleCustomInput"
        />
      </div>
    </el-radio-group>
  </div>
</template>

<script setup lang="ts">
import type { FormField } from '@/components/formField/type'

const props = defineProps<{
  modelValue: string
  field: FormField
}>()

const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void
}>()

const otherLabel = '其他'
const otherPrefix = `${otherLabel} - `

const choices = computed(() => {
  const baseChoices = props.field.options?.choices ?? []
  if (props.field.options?.allowCustom) {
    return [...baseChoices, { id: '__other__', label: otherLabel }]
  }

  return baseChoices
})

const customText = ref('')

const selectedValue = computed({
  get: () => {
    if (typeof props.modelValue === 'string' && props.modelValue.startsWith(otherPrefix)) {
      return otherLabel
    }

    return props.modelValue
  },
  set: v => {
    if (v === otherLabel) {
      emit('update:modelValue', customText.value ? `${otherPrefix}${customText.value}` : otherLabel)
      return
    }

    emit('update:modelValue', v)
  }
})

const showOtherInput = computed(() => selectedValue.value === otherLabel)

watch(
  () => props.modelValue,
  value => {
    if (typeof value === 'string' && value.startsWith(otherPrefix)) {
      customText.value = value.slice(otherPrefix.length)
    } else if (value === otherLabel) {
      customText.value = ''
    }
  },
  { immediate: true }
)

function handleCustomInput(value: string) {
  if (selectedValue.value !== otherLabel) {
    return
  }

  emit('update:modelValue', value ? `${otherPrefix}${value}` : otherLabel)
}
</script>

<style scoped lang="scss">
.custom-radio-group {
  display: flex;
  flex-direction: column;
}

.custom-radio-group__options {
  display: flex;
  // flex-direction: column;
  // align-items: flex-start;
  gap: 12px;
}

.custom-radio-group :deep(.el-radio) {
  margin-right: 0;
  height: auto;
  line-height: 1.5;
}

.custom-radio-group :deep(.el-radio__label) {
  font-size: 1rem;
  // line-height: 1.5;
  padding-left: 8px;
}

.custom-radio-group :deep(.el-radio__inner) {
  width: 18px;
  height: 18px;
}

.custom-radio-group__other {
  // margin-left: 28px;
  margin-top: 8px;
  width: 300px;
}

.radio-row {
  display: flex;
  align-items: center;
  gap: 12px;
}

.other-input {
  width: 250px;
}
</style>
