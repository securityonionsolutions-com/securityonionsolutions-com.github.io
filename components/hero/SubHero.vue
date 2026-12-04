<template>
  <div class="herobase flex flex-row xs:-mx-12">
    <div
      class="flex flex-col w-full h-full items-center justify-center py-10 px-2 xs:px-8"
      :class="wide ? 'bg-white/80 lg:px-16' : 'md:w-1/2 bg-white'"
    >
      <header class="text-3xl xl:text-5xl font-bold text-center pb-4">
        <slot name="header" />
      </header>
      <div class="text-lg xl:text-2xl">
        <slot name="body" />
      </div>
    </div>
    <div v-if="!wide" class="md:flex md:flex-col md:w-1/12 md:h-full md:bg-gradient-to-r md:from-white md:to-transparent" />
  </div>
</template>

<script setup>
defineProps({
  wide: Boolean
})
</script>

<style scoped>
.herobase {
  height: 400px;
}
</style>
