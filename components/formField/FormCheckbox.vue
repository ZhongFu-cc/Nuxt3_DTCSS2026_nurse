<template>
  <div class="custom-checkbox-group">
    <el-checkbox-group :model-value="checkedValues" class="custom-checkbox-group__options" @change="handleChange">

      <div v-for="opt in choices" :key="opt.id" class="check-box-row">
        <el-checkbox :label="opt.label">
          {{ opt.label }}
        </el-checkbox>

        <el-input v-if="opt.label === otherLabel && showOtherInput" v-model="customText" placeholder="請輸入其他內容" clearable @input="handleCustomInput" />
      </div>
    </el-checkbox-group>

    <div v-if="showOtherInput" class="custom-checkbox-group__other">
    </div>
  </div>
</template>

<script setup lang="ts">
import type { FormField } from '@/components/formField/type'

const props = defineProps<{
  modelValue: string[]
  field: FormField
}>()

const emit = defineEmits<{
  (e: 'update:modelValue', value: string[]): void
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

const checkedValues = computed(() => {
  return (props.modelValue ?? []).map(value => {
    if (typeof value === 'string' && value.startsWith(otherPrefix)) {
      return otherLabel
    }

    return value
  })
})

const showOtherInput = computed(() => checkedValues.value.includes(otherLabel))

watch(
  () => props.modelValue,
  values => {
    const otherValue = values.find(value => typeof value === 'string' && value.startsWith(otherPrefix))
    customText.value = otherValue ? otherValue.slice(otherPrefix.length) : ''
  },
  { immediate: true }
)

function handleChange(values: Array<string | number | boolean>) {
  const stringValues = values.map(value => String(value))
  const normalValues = stringValues.filter(value => value !== otherLabel)
  const hasOther = stringValues.includes(otherLabel)

  if (!hasOther) {
    emit('update:modelValue', normalValues)
    return
  }

  const nextValue = customText.value ? `${otherPrefix}${customText.value}` : otherLabel
  emit('update:modelValue', [...normalValues, nextValue])
}

function handleCustomInput(value: string) {
  const currentValues = props.modelValue ?? []
  const normalValues = currentValues.filter(valueItem => !valueItem.startsWith(otherPrefix) && valueItem !== otherLabel)

  if (!currentValues.includes(otherLabel) && !currentValues.some(valueItem => valueItem.startsWith(otherPrefix))) {
    return
  }

  emit('update:modelValue', value ? [...normalValues, `${otherPrefix}${value}`] : normalValues)
}
</script>

<style scoped lang="scss">
.custom-checkbox-group {
  display: flex;
  // flex-direction: column;

  gap: 8px;
}

.custom-checkbox-group__options {
  display: flex;
  // flex-direction: column;
  flex-wrap: wrap;
  gap: 8px;
}

.custom-checkbox-group :deep(.el-checkbox__label) {
  font-size: 1rem;
}

.custom-checkbox-group :deep(.el-checkbox__inner) {
  width: 18px;
  height: 18px;
}

.custom-checkbox-group__other {
  margin-left: 24px;
  max-width: 280px;
}

.check-box-row {
  display: flex;
  align-items: center;
  gap: 12px;
}

.other-input {
  width: 250px;
}
</style>
