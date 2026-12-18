<template>
    <div class="carcassonne-settings">
        <div class="settings-label">{{ t('mode') }}</div>
        <div class="mode-grid">
            <button v-for="mode in gameModes" :key="mode.value" type="button" class="mode-option"
                :class="{ selected: settings.mode === mode.value }" :disabled="!canEdit"
                @click="settings.mode = mode.value">
                <span class="mode-art" :class="mode.value" aria-hidden="true">
                    <svg v-if="mode.value === 'river'" viewBox="0 0 64 44">
                        <rect x="1" y="1" width="62" height="42" rx="8" fill="#dfe9d8" stroke="#cbdcc4" />
                        <path d="M8 29 C18 20 24 34 34 25 C42 18 50 24 56 17" fill="none" stroke="#9fc8e0" stroke-width="8" stroke-linecap="round" />
                        <path d="M8 29 C18 20 24 34 34 25 C42 18 50 24 56 17" fill="none" stroke="#c7e2f2" stroke-width="3.5" stroke-linecap="round" />
                        <path d="M40 8 H55 V16 H46 Z" fill="#c58f56" stroke="#8f6239" stroke-width="1.4" />
                    </svg>
                    <svg v-else viewBox="0 0 64 44">
                        <rect x="1" y="1" width="62" height="42" rx="8" fill="#82b257" stroke="#5f8c3c" />
                        <path d="M4 4 H38 V16 Q26 20 18 16 Q10 13 4 16 Z" fill="#cda46a" stroke="#7a5a39" stroke-width="1.6" />
                        <path d="M10 6 h6 v4 h-6 z M22 6 h6 v4 h-6 z" fill="#e2c391" />
                        <path d="M22 42 V28 L42 18 H60" fill="none" stroke="#8a7350" stroke-width="6" stroke-linecap="round" stroke-linejoin="round" />
                        <path d="M22 42 V28 L42 18 H60" fill="none" stroke="#efe2c4" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" />
                    </svg>
                </span>
                <span class="mode-text">
                    <b>{{ mode.label }}</b>
                    <small>{{ mode.value === 'river' ? t('riverHint') : t('baseHint') }}</small>
                </span>
                <span class="radio-dot"></span>
            </button>
        </div>
        <div class="rules-note">
            <span class="rules-dot"></span>
            {{ t('rulesInfo') }}
        </div>
    </div>
</template>

<script setup lang="ts">
import type { GameAction } from 'boardgame-web-common';
import type { CarcassonneGameSettings } from '../domain';
import { type PropType } from 'vue';
import { useI18n } from 'vue-i18n';

const { t } = useI18n({
    locale: 'en',
    messages: {
        en: {
            gameModes: {
                base: 'Base game',
                river: 'River expansion'
            },
            mode: 'Game mode',
            baseHint: 'Classic rules without expansions — the standard way to play.',
            riverHint: 'Adds a starting river that splits the map before the main game.',
            rulesInfo: '2–5 players · 35–45 min · tile-laying and followers'
        },
        ru: {
            gameModes: {
                base: 'Базовая игра',
                river: 'Расширение с рекой'
            },
            mode: 'Режим игры',
            baseHint: 'Классические правила без расширений — привычный способ игры.',
            riverHint: 'Добавляет стартовую реку, которая делит поле перед основной партией.',
            rulesInfo: '2–5 игроков · 35–45 минут · плитки и подданные'
        }
    }
});

const gameModes: ReadonlyArray<{ value: CarcassonneGameSettings['mode']; label: string }> = [
    { value: 'base', label: t('gameModes.base') },
    { value: 'river', label: t('gameModes.river') }
];

defineProps({
    settings: {
        type: Object as PropType<CarcassonneGameSettings>,
        required: true
    },
    canEdit: {
        type: Boolean,
        default: true
    }
});

defineEmits<{
    (e: 'performAction', action: GameAction): void
}>();
</script>

<style scoped>
.carcassonne-settings {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.settings-label {
    font-size: 10.5px;
    font-weight: 800;
    letter-spacing: .12em;
    text-transform: uppercase;
    color: #7e877e;
}

.mode-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
    gap: 10px;
    max-width: 620px;
}

.mode-option {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 10px 11px;
    text-align: left;
    border-radius: 15px;
    border: 1px solid #e3dccb;
    background: #fffdf8;
    color: #263a32;
    transition: border-color .15s, background .15s, box-shadow .15s;
}

.mode-option:hover:not(:disabled) {
    background: #fbf8f0;
}

.mode-option.selected {
    border-color: #1f6f5b;
    background: #f2fbf6;
    box-shadow: 0 0 0 2px rgba(31, 111, 91, .1);
}

.mode-option:disabled {
    cursor: default;
    opacity: .75;
}

.mode-art {
    width: 64px;
    height: 44px;
    flex: 0 0 auto;
    display: block;
    border-radius: 9px;
    overflow: hidden;
}

.mode-art svg {
    width: 100%;
    height: 100%;
    display: block;
}

.mode-text {
    min-width: 0;
    flex: 1;
}

.mode-text b {
    display: block;
    font-size: 12.5px;
    font-weight: 800;
    color: #22352e;
}

.mode-text small {
    display: block;
    margin-top: 2px;
    font-size: 10px;
    line-height: 1.35;
    color: #7e877e;
}

.radio-dot {
    width: 16px;
    height: 16px;
    border-radius: 50%;
    flex: 0 0 auto;
    border: 1.5px solid #d2c9b5;
    background: #fffdf8;
}

.mode-option.selected .radio-dot {
    border-color: #1f6f5b;
    background: #1f6f5b;
    box-shadow: inset 0 0 0 3.5px #fffdf8;
}

.rules-note {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    align-self: flex-start;
    padding: 6px 10px;
    border-radius: 999px;
    background: #f6f2e8;
    border: 1px solid #e9e2d2;
    font-size: 10px;
    font-weight: 600;
    color: #7e877e;
}

.rules-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #1f6f5b;
}
</style>
