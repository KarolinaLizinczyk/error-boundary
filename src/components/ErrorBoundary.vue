<script setup lang="ts">
import { ref, onErrorCaptured } from "vue";
const error = ref<Error>();
const key = ref("init");

onErrorCaptured((err) => {
  error.value = err;
  return false;
});

function clearError() {
  error.value = undefined;
  key.value = crypto.randomUUID();
}
</script>
<template>
  <div v-if="error">
    <slot name="error" :error="error" :clearError="clearError">
      <p class="pt-5 text-bold">
        ⚠️ Something went wrong: <strong>{{ error.message }}</strong>
      </p>
      <button class="mt-2" @click="clearError">Try again</button>
    </slot>
  </div>
  <div v-show="!error" :key="key">
    <slot></slot>
  </div>
</template>
