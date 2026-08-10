<template>
  <el-radio-group v-model="model" class="custom-radio-group">
    <el-radio v-for="opt in field.options?.choices ?? []" :key="opt.id" :value="opt.label">
      {{ opt.label }}
    </el-radio>
  </el-radio-group>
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

const model = computed({
  get: () => props.modelValue,
  set: v => emit('update:modelValue', v)
})
</script>

<style scoped lang="scss">
.custom-radio-group :deep(.el-radio) {
  font-size: 1rem;
}

.custom-radio-group :deep(.el-radio__label) {
  font-size: 1rem;
}

.custom-radio-group :deep(.el-radio__inner) {
  width: 18px;
  height: 18px;
}
</style>
