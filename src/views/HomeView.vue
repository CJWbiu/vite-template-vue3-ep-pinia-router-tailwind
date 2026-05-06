<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useCounterStore } from '../stores/counter'

const counterStore = useCounterStore()
const { count, doubleCount } = storeToRefs(counterStore)
</script>

<template>
  <el-card shadow="never">
    <template #header>
      <div class="font-medium">
        Home
      </div>
    </template>

    <div class="space-y-3">
      <p class="text-sm text-slate-600">
        这是一个最基础的模板页，已集成 Vue Router + Pinia + Element Plus + Tailwind CSS。
      </p>

      <div class="text-sm">
        <div>count: {{ count }}</div>
        <div>doubleCount: {{ doubleCount }}</div>
      </div>

      <el-button type="primary" @click="counterStore.increment">
        +1
      </el-button>
    </div>
  </el-card>
</template>
