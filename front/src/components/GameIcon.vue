<template>
    <span class="game-icon-badge" :style="badgeStyle" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
            <path d="M4 20V9h3V6h3v3h4V6h3v3h3v11H4Z" />
            <path d="M10 20v-4h4v4" />
            <path d="M4 14h16" />
        </svg>
    </span>
</template>

<script setup lang="ts">
import { computed } from 'vue';

const props = defineProps({
    size: {
        type: Number,
        default: 40
    }
});

const badgeStyle = computed(() => ({
    width: `${props.size}px`,
    height: `${props.size}px`,
    borderRadius: `${Math.max(8, Math.round(props.size * 0.31))}px`
}));
</script>

<style scoped>
.game-icon-badge {
    display: grid;
    place-items: center;
    flex: 0 0 auto;
    color: #fff;
    background: linear-gradient(145deg, #2c8a70, #1c5f4f);
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, .32), 0 4px 10px rgba(31, 111, 91, .24);
}

.game-icon-badge svg {
    width: 56%;
    height: 56%;
    display: block;
}
</style>
