<script setup>
import IconSearch from "@/assets/icons/icon-search.svg";
</script>

<template>
  <div
    class="flex flex-col gap-3 md:flex-row md:gap-4 lg:max-w-164 mx-auto w-full"
  >
    <div class="relative flex-1">
      <img
        :src="IconSearch"
        alt=""
        aria-hidden="true"
        class="pointer-events-none absolute left-6 top-1/2 size-5 -translate-y-1/2"
      />

      <input
        class="w-full rounded-xl min-w-14 bg-neutral-800 py-4 pl-15 pr-6 text-neutral-0 text-preset-5 font-medium placeholder:text-neutral-200 focus-visible:outline-2 focus-visible:outline-offset-5 focus-visible:outline-neutral-0 hover:bg-neutral-700"
        type="text"
        placeholder="Search for a place..."
      />
    </div>
    <button
      class="flex items-center justify-center text-preset-5 font-medium w-full md:w-fit bg-blue-500 hover:bg-blue-700 text-neutral-0 rounded-xl py-4 px-6 focus-visible:outline-2 focus-visible:outline-offset-5 focus-visible:outline-blue-500"
    >
      Search
    </button>
  </div>
</template>
