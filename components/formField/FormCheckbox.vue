<template>
  <el-checkbox-group v-model="model" class="custom-checkbox-group">
    <el-checkbox v-for="opt in field.options?.choices ?? []" :key="opt.id" :value="opt.label">
      {{ opt.label }}
    </el-checkbox>
  </el-checkbox-group>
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

const model = computed({
  get: () => props.modelValue,
  set: v => emit('update:modelValue', v)
})
</script>

<style scoped lang="scss">
.custom-checkbox-group :deep(.el-checkbox__label) {
  font-size: 1rem;
}

.custom-checkbox-group :deep(.el-checkbox__inner) {
  width: 18px;
  height: 18px;
}
</style>