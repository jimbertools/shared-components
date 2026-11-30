<template>
    <component
        :is="link ? 'a' : 'td'"
        style="display: table-cell"
        class="relative whitespace-nowrap text-sm text-gray-900 dark:text-gray-300 align-middle"
        :class="compact ? 'px-3 py-2' : 'px-6 py-4'"
        :href="link"
    >
        <slot></slot>
    </component>
</template>
<script lang="ts" setup>
    withDefaults(defineProps<{ link?: string; compact?: boolean }>(), {
        compact: false,
    });
</script>
