<script setup lang="ts">
/**
 * @module components/KosKasLogo.vue
 * @description Premium minimalist geometric "K" monogram app icon for KosKas.
 */
withDefaults(
    defineProps<{
        size?: number;
    }>(),
    {
        size: 32,
    },
);
</script>

<template>
    <svg
        :width="size"
        :height="size"
        viewBox="0 0 512 512"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
        aria-hidden="true"
        class="shrink-0"
    >
        <defs>
            <linearGradient id="kk-bg" x1="256" y1="16" x2="256" y2="496" gradientUnits="userSpaceOnUse">
                <stop offset="0%" stop-color="#222228" />
                <stop offset="100%" stop-color="#111113" />
            </linearGradient>
            <linearGradient id="kk-border" x1="16" y1="16" x2="496" y2="496" gradientUnits="userSpaceOnUse">
                <stop offset="0%" stop-color="#FFFFFF" stop-opacity="0.18" />
                <stop offset="100%" stop-color="#FFFFFF" stop-opacity="0.04" />
            </linearGradient>
            <linearGradient id="kk-emerald" x1="235" y1="150" x2="355" y2="365" gradientUnits="userSpaceOnUse">
                <stop offset="0%" stop-color="#34D399" />
                <stop offset="100%" stop-color="#10B981" />
            </linearGradient>
        </defs>
        <rect x="16" y="16" width="480" height="480" rx="112" fill="url(#kk-bg)" />
        <rect x="18" y="18" width="476" height="476" rx="110" stroke="url(#kk-border)" stroke-width="4" />
        <rect x="151" y="136" width="52" height="240" rx="26" fill="#F4F4F5" />
        <path
            d="M335 162L235 256L335 350"
            stroke="url(#kk-emerald)"
            stroke-width="52"
            stroke-linecap="round"
            stroke-linejoin="round"
        />
    </svg>
</template>
