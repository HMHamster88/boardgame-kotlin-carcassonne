<template>
    <div class="carcassonne-game">
        <section class="board-frame" :aria-label="t('boardLabel')">
            <div class="board-felt">
                <BoardViewport v-slot="{ box }" :view-box="boardViewBox" :reset-label="t('resetView')">
                    <svg class="board" :viewBox="box" preserveAspectRatio="xMidYMid meet"
                        xmlns="http://www.w3.org/2000/svg">
                        <g v-for="cell in emptyCells" :key="`empty-${cell.x}-${cell.y}`" :transform="cellTransform(cell)">
                            <rect class="empty-cell" :class="emptyCellClass(cell)" :width="tileSize" :height="tileSize"
                                @click="handleCellClick(cell)" />
                            <text v-if="needsRotation(cell)" :x="tileSize / 2" :y="tileSize / 2" class="rotate-icon"
                                text-anchor="middle" dominant-baseline="central" aria-hidden="true">⟳</text>
                        </g>

                        <g v-for="tile in gameState.board" :key="tile.id" :transform="cellTransform(tile)">
                            <TileGraphic :template-id="tile.templateId" :rotation="tile.rotation" :size="tileSize" :x="tile.x"
                                :y="tile.y" :followers="followersOnTile(tile.id)" :players="game.players"
                                :show-features="playerGameSettings.showFeatures"
                                :show-coordinates="playerGameSettings.showCoordinates" />
                            <rect v-if="tile.id === gameState.pendingTileId" class="pending-outline" :width="tileSize"
                                :height="tileSize" rx="4" />
                        </g>

                        <g v-if="selectedCell && canPlace && gameState.currentTile" :transform="cellTransform(selectedCell)"
                            class="tile-preview">
                            <g class="tile-preview-graphic" :class="{ invalid: !selectedCellIsPlaceable }">
                                <TileGraphic :template-id="gameState.currentTile" :rotation="rotation" :size="tileSize"
                                    :x="selectedCell.x" :y="selectedCell.y"
                                    :show-features="playerGameSettings.showFeatures"
                                    :show-coordinates="playerGameSettings.showCoordinates" />
                            </g>
                            <rect class="tile-preview-outline" :class="{ invalid: !selectedCellIsPlaceable }"
                                :width="tileSize" :height="tileSize" rx="4" />
                        </g>

                        <g v-if="isLocalTurn && pendingTile && pendingTileTemplate" :transform="cellTransform(pendingTile)">
                            <g :transform="`rotate(${pendingTile.rotation * 90} ${tileSize / 2} ${tileSize / 2})`">
                                <g v-for="option in deploymentOptions" :key="`board-marker-${option.key}`"
                                    class="deploy-marker board-deploy-marker" :class="{ disabled: option.disabled }"
                                    @click="deployFollower(option)">
                                    <title>{{ option.label }}</title>
                                    <g :transform="`translate(${option.anchor.x * tileSize} ${option.anchor.y * tileSize})`">
                                        <g :transform="`rotate(${-pendingTile.rotation * 90})`">
                                            <circle cx="0" cy="0" :r="boardDeployMarkerRadius" />
                                        </g>
                                    </g>
                                </g>
                            </g>
                        </g>
                    </svg>
                </BoardViewport>
            </div>

            <div class="board-turn-chip">
                <span class="turn-dot" aria-hidden="true"></span>
                <span class="turn-text">{{ status }}</span>
            </div>

            <div class="board-legend">
                <span class="legend-item"><span class="legend-dot"></span>{{ t('canPlaceLegend') }}</span>
                <span class="legend-item"><span class="legend-dot rotate"></span>{{ t('needsRotateLegend') }}</span>
            </div>
        </section>

        <aside class="turn-panel">
            <div class="turn-steps">
                <div class="step" :class="{ active: canPlace }"><span>1</span>{{ t('stepTile') }}</div>
                <div class="step" :class="{ active: isLocalTurn && Boolean(gameState.pendingTileId) }"><span>2</span>{{ t('stepFollower') }}</div>
                <div class="step" :class="{ active: !isLocalTurn }"><span>3</span>{{ t('stepTurn') }}</div>
            </div>

            <section v-if="canPlace && gameState.currentTile" class="tile-card">
                <div class="card-kicker">{{ t('currentTile') }}</div>
                <div class="tile-preview-wrap">
                    <svg class="preview" :viewBox="`0 0 ${previewSize} ${previewSize}`"
                        xmlns="http://www.w3.org/2000/svg">
                        <TileGraphic :template-id="gameState.currentTile" :rotation="rotation" :size="previewSize"
                            :show-features="playerGameSettings.showFeatures" />
                    </svg>
                    <span class="rotation-badge">{{ rotation * 90 }}°</span>
                </div>
                <div class="tile-actions">
                    <div class="rotate-row">
                        <button type="button" class="rotate-btn" @click="rotateLeft">
                            <span class="arrow">⟲</span>{{ t('rotateLeft') }}
                        </button>
                        <button type="button" class="rotate-btn" @click="rotateRight">
                            <span class="arrow">⟳</span>{{ t('rotateRight') }}
                        </button>
                    </div>
                    <button type="button" class="primary-btn" :disabled="!selectedCell || !selectedCellIsPlaceable"
                        @click="confirmPlacement">
                        {{ t('confirmPlacement') }} <kbd>Enter</kbd>
                    </button>
                    <p class="hint" :class="{ warn: (selectedCell && !selectedCellIsPlaceable) || (placeableCells.size === 0 && placeableCellsAnyRotation.size > 0) }">
                        {{ placementHint }}
                    </p>
                </div>
            </section>

            <section v-else-if="isLocalTurn && gameState.pendingTileId" class="tile-card deploy-card">
                <div class="card-kicker">{{ t('deployFollower') }}</div>
                <div class="tile-preview-wrap">
                    <svg v-if="pendingTile && pendingTileTemplate" class="deploy-preview"
                        :viewBox="`0 0 ${deployPreviewSize} ${deployPreviewSize}`" xmlns="http://www.w3.org/2000/svg">
                        <TileGraphic :template-id="pendingTile.templateId" :rotation="pendingTile.rotation"
                            :size="deployPreviewSize" :show-features="playerGameSettings.showFeatures" />
                        <g :transform="`rotate(${pendingTile.rotation * 90} ${deployPreviewSize / 2} ${deployPreviewSize / 2})`">
                            <g v-for="option in deploymentOptions" :key="`marker-${option.key}`" class="deploy-marker"
                                :class="{ disabled: option.disabled }" @click="deployFollower(option)">
                                <title>{{ option.label }}</title>
                                <g :transform="`translate(${option.anchor.x * deployPreviewSize} ${option.anchor.y * deployPreviewSize})`">
                                    <g :transform="`rotate(${-pendingTile.rotation * 90})`">
                                        <circle cx="0" cy="0" :r="deployMarkerRadius" />
                                    </g>
                                </g>
                            </g>
                        </g>
                    </svg>
                    <span v-if="pendingTile" class="rotation-badge">{{ pendingTile.rotation * 90 }}°</span>
                </div>
                <div class="tile-actions">
                    <p v-if="deploymentOptions.length > 0 && followersInSupply > 0" class="hint">{{ t('deployHint') }}</p>
                    <p v-if="deploymentOptions.length > 0 && deploymentOptions.every(option => option.occupied)" class="hint warn">
                        {{ t('allFeaturesOccupied') }}
                    </p>
                    <p v-if="followersInSupply <= 0" class="hint warn">{{ t('noFollowers') }}</p>
                    <button type="button" class="primary-btn" @click="endTurn">{{ t('endTurn') }}</button>
                </div>
            </section>

            <section v-else class="tile-card waiting-card">
                <div class="card-kicker">{{ isLocalTurn ? t('currentTile') : t('waitingTurn') }}</div>
                <div v-if="gameState.currentTile" class="tile-preview-wrap">
                    <svg class="preview" :viewBox="`0 0 ${previewSize} ${previewSize}`"
                        xmlns="http://www.w3.org/2000/svg">
                        <TileGraphic :template-id="gameState.currentTile" :rotation="0" :size="previewSize"
                            :show-features="playerGameSettings.showFeatures" />
                    </svg>
                </div>
                <p class="hint">{{ status }}</p>
            </section>

            <div class="stats-row">
                <div class="stat-card">
                    <span class="stat-icon" aria-hidden="true">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M4 5.5h11a2 2 0 0 1 2 2V9h2.4a1.6 1.6 0 0 1 1.6 1.6v6.8a2.6 2.6 0 0 1-2.6 2.6H5.6A2.6 2.6 0 0 1 3 17.4V8.5a3 3 0 0 1 3-3h13" />
                            <path d="M17 11.5h2.6V15H17a1.75 1.75 0 0 1 0-3.5Z" fill="currentColor" />
                        </svg>
                    </span>
                    <div><small>{{ t('tilesRemainingLabel') }}</small><strong>{{ gameState.tilesRemaining }}</strong></div>
                </div>
                <div class="stat-card">
                    <span class="stat-icon" aria-hidden="true">
                        <svg viewBox="0 0 100 100">
                            <path d="M50 6C41 6 35 13 35 21c0 5 3 9 7 11l-5 13-15 13c-4 4-1 10 4 10h14l-2 22c0 5 4 7 9 7h6c5 0 9-2 9-7l-2-22h14c5 0 8-6 4-10L63 45l-5-13c4-2 7-6 7-11 0-8-6-15-15-15Z" fill="currentColor" />
                        </svg>
                    </span>
                    <div><small>{{ t('followersLabel') }}</small><strong>{{ playerPrivateState ? followersInSupply : '—' }}</strong></div>
                </div>
            </div>

            <div class="tip-card">
                <span class="tip-icon">i</span>
                <div>
                    <b>{{ t('tip') }}</b>
                    <p>{{ t('tipText') }}</p>
                </div>
            </div>
        </aside>
    </div>
</template>


<script setup lang="ts">
import { GameStatusEnum, type Game, type GameAction } from 'boardgame-web-common';
import {
    buildFeatureGraph,
    canPlaceTile,
    featureNodeKey,
    followerNodeKey,
    followerTypeByFeature,
    getEmptyAdjacentCells,
    getFeatureGroupsForTemplate,
    getTileTemplate,
    positionKey,
    type CarcassonneDeployFollowerAction,
    type CarcassonneEndTurnAction,
    type CarcassonneFeatureType,
    type CarcassonneFollower,
    type CarcassonneFollowerType,
    type CarcassonneGameSettings,
    type CarcassonnePlaceLandTileAction,
    type CarcassonnePlayerPrivateState,
    type CarcassonnePublicGameState,
    type CarcassonneTile,
    type CarcassonneTileTemplate
} from '../domain';
import { computed, ref, watch, type PropType } from 'vue';
import { useI18n } from 'vue-i18n';
import BoardViewport from './BoardViewport.vue';
import TileGraphic from './TileGraphic.vue';
import { getFeatureAnchor, type TilePoint } from './tileGeometry';
import type { CarcassonnePlayerGameInstanceSettings, CarcassonnePlayerGameSettings } from './types';

const tileSize = 64;
const previewSize = 96;
const deployPreviewSize = 96;
const deployMarkerRadius = deployPreviewSize * 0.1;
const boardDeployMarkerRadius = tileSize * 0.1;

const { t } = useI18n({
    locale: 'en',
    messages: {
        en: {
            placeTile: '{player} places a tile',
            deployOrEnd: '{player} deploys a follower or ends the turn',
            deployFollower: 'Deploy follower',
            deployHint: 'Click a circle on the tile to deploy a follower there',
            endTurn: 'End turn',
            gameFinished: 'Game finished',
            followersInSupply: 'Followers in supply: {count}',
            tilesRemaining: 'Tiles remaining: {count}',
            currentTile: 'Current tile',
            rotateToPlace: '{player} must rotate the tile to place it',
            rotateToPlaceHint: 'Click a highlighted cell to rotate the tile to a fitting angle',
            confirmPlacement: 'Confirm placement',
            confirmPlacementHint: 'Click the tile again or press Confirm to place it',
            previewDoesNotFit: 'This rotation does not fit the selected cell',
            resetView: 'Reset view',
            canPlaceLegend: 'Can place',
            needsRotateLegend: 'Needs rotation',
            stepTile: 'Tile',
            stepFollower: 'Follower',
            stepTurn: 'Turn',
            rotateLeft: 'Left',
            rotateRight: 'Right',
            chooseCellHint: 'Click a highlighted cell to place the tile. Click the tile again or press Confirm to finish.',
            waitingTurn: 'Opponent’s turn',
            boardLabel: 'Carcassonne board',
            tilesRemainingLabel: 'In bag',
            followersLabel: 'Followers',
            tip: 'Tip',
            tipText: 'Rotate the tile so roads and cities match neighbouring tiles. Highlighted cells fit the current rotation.',
            featureSegment: '{feature} {index}',
            noFollowers: 'All followers are already on the board',
            allFeaturesOccupied: 'Every feature on this tile already has a follower',
            features: {
                city: 'City',
                road: 'Road',
                field: 'Field',
                cloister: 'Cloister'
            },
            followerTypes: {
                knight: 'Knight',
                thief: 'Thief',
                farmer: 'Farmer',
                monk: 'Monk'
            }
        },
        ru: {
            placeTile: '{player} выкладывает плитку',
            deployOrEnd: '{player} выставляет подданного или завершает ход',
            deployFollower: 'Выставить подданного',
            deployHint: 'Нажмите на кружок на плитке, чтобы выставить подданного',
            endTurn: 'Завершить ход',
            gameFinished: 'Игра завершена',
            followersInSupply: 'Подданных в запасе: {count}',
            tilesRemaining: 'Осталось плиток: {count}',
            currentTile: 'Текущая плитка',
            rotateToPlace: '{player} должен повернуть плитку, чтобы выложить её',
            rotateToPlaceHint: 'Нажмите на подсвеченную клетку, чтобы повернуть плитку подходящим образом',
            confirmPlacement: 'Подтвердить размещение',
            confirmPlacementHint: 'Нажмите на плитку ещё раз или нажмите «Подтвердить размещение»',
            previewDoesNotFit: 'Этот поворот не подходит для выбранной клетки',
            resetView: 'Сбросить вид',
            canPlaceLegend: 'Можно поставить',
            needsRotateLegend: 'Нужно повернуть',
            stepTile: 'Плитка',
            stepFollower: 'Подданный',
            stepTurn: 'Ход',
            rotateLeft: 'Влево',
            rotateRight: 'Вправо',
            chooseCellHint: 'Нажмите на подсвеченную клетку, чтобы выбрать место. Клик по плитке ещё раз или «Подтвердить размещение» завершит шаг.',
            waitingTurn: 'Ход соперника',
            boardLabel: 'Игровое поле Каркассона',
            tilesRemainingLabel: 'В мешке',
            followersLabel: 'Подданных',
            tip: 'Подсказка',
            tipText: 'Поверните плитку, чтобы дороги и города совпали с соседними. Подсвеченные клетки подходят для текущего поворота.',
            featureSegment: '{feature} {index}',
            noFollowers: 'Все подданные уже на поле',
            allFeaturesOccupied: 'На каждой области этой плитки уже есть подданный',
            features: {
                city: 'Город',
                road: 'Дорога',
                field: 'Поле',
                cloister: 'Монастырь'
            },
            followerTypes: {
                knight: 'Рыцарь',
                thief: 'Разбойник',
                farmer: 'Фермер',
                monk: 'Монах'
            }
        }
    }
});

const props = defineProps({
    game: {
        type: Object as PropType<Game>,
        required: true
    },
    gameSettings: {
        type: Object as PropType<CarcassonneGameSettings>,
        required: true
    },
    gameState: {
        type: Object as PropType<CarcassonnePublicGameState>,
        required: true
    },
    playerPrivateState: {
        type: Object as PropType<CarcassonnePlayerPrivateState>,
        required: false
    },
    localPlayerIndex: {
        type: Number,
        required: false
    },
    performActionWithResponse: {
        type: Function as PropType<PerformActionWithResponse>,
        required: true
    },
    playerGameSettings: {
        type: Object as PropType<CarcassonnePlayerGameSettings>,
        required: true
    },
    playerGameInstaceSettings: {
        type: Object as PropType<CarcassonnePlayerGameInstanceSettings>,
        required: true
    },
    debug: {
        type: Boolean,
        required: false
    }
});

interface DeploymentOption {
    key: string;
    featureType: CarcassonneFeatureType;
    segmentIndex: number;
    followerType: CarcassonneFollowerType;
    label: string;
    anchor: TilePoint;
    occupied: boolean;
    disabled: boolean;
}

const rotation = ref(0);
const selectedCell = ref<{ x: number, y: number } | null>(null);

const isLocalTurn = computed(() => {
    return props.localPlayerIndex !== undefined && props.localPlayerIndex === props.gameState.activePlayerIndex;
});

const activePlayerName = computed(() => {
    return props.game.players[props.gameState.activePlayerIndex]?.name ?? '';
});

const canPlace = computed(() => {
    return isLocalTurn.value && !props.gameState.pendingTileId && Boolean(props.gameState.currentTile);
});

const pendingTile = computed(() => {
    return props.gameState.board.find(tile => tile.id === props.gameState.pendingTileId);
});

const pendingTileTemplate = computed<CarcassonneTileTemplate | undefined>(() => {
    return pendingTile.value ? getTileTemplate(pendingTile.value.templateId) : undefined;
});

const followersInSupply = computed(() => {
    return props.playerPrivateState?.followersInSupply ?? 0;
});

const emptyCells = computed(() => getEmptyAdjacentCells(props.gameState.board));

const placeableCells = computed(() => {
    const templateId = props.gameState.currentTile;
    if (!templateId) {
        return new Set<string>();
    }
    return new Set(
        emptyCells.value
            .filter(cell => canPlaceTile(props.gameState.board, templateId, cell.x, cell.y, rotation.value))
            .map(cell => positionKey(cell.x, cell.y))
    );
});

const placeableCellsAnyRotation = computed(() => {
    const templateId = props.gameState.currentTile;
    if (!templateId) {
        return new Set<string>();
    }
    return new Set(
        emptyCells.value
            .filter(cell => [0, 1, 2, 3].some(candidateRotation =>
                canPlaceTile(props.gameState.board, templateId, cell.x, cell.y, candidateRotation)
            ))
            .map(cell => positionKey(cell.x, cell.y))
    );
});

const selectedCellIsPlaceable = computed(() => {
    const cell = selectedCell.value;
    const templateId = props.gameState.currentTile;
    if (!cell || !templateId) {
        return false;
    }
    return canPlaceTile(props.gameState.board, templateId, cell.x, cell.y, rotation.value);
});

const placementHint = computed(() => {
    if (selectedCell.value) {
        return selectedCellIsPlaceable.value ? t('confirmPlacementHint') : t('previewDoesNotFit');
    }
    if (placeableCells.value.size === 0 && placeableCellsAnyRotation.value.size > 0) {
        return t('rotateToPlaceHint');
    }
    return t('chooseCellHint');
});

const featureGraph = computed(() => buildFeatureGraph(props.gameState.board));

const followerNodeKeys = computed(() => new Set(props.gameState.followers.map(followerNodeKey)));

const deploymentOptions = computed<DeploymentOption[]>(() => {
    const tile = pendingTile.value;
    const template = pendingTileTemplate.value;
    if (!tile || !template) {
        return [];
    }

    const featureTypes: CarcassonneFeatureType[] = ['city', 'road', 'field', 'cloister'];
    const options: DeploymentOption[] = [];

    for (const featureType of featureTypes) {
        const groups = getFeatureGroupsForTemplate(template, featureType);
        for (let segmentIndex = 0; segmentIndex < groups.length; segmentIndex++) {
            const group = groups[segmentIndex];
            if (!group || group.length === 0) {
                continue;
            }

            const occupied = isSegmentOccupied(featureType, segmentIndex);
            const followerType = followerTypeByFeature[featureType];
            const featureLabel = featureType === 'cloister' || groups.length === 1
                ? t(`features.${featureType}`)
                : t('featureSegment', { feature: t(`features.${featureType}`), index: segmentIndex + 1 });

            options.push({
                key: `${featureType}-${segmentIndex}`,
                featureType,
                segmentIndex,
                followerType,
                label: `${featureLabel} · ${t(`followerTypes.${followerType}`)}`,
                anchor: getFeatureAnchor(template, featureType, segmentIndex),
                occupied,
                disabled: occupied || followersInSupply.value <= 0
            });
        }
    }

    return options;
});

const boardViewBox = computed(() => {
    if (props.gameState.board.length === 0) {
        return { x: 0, y: 0, width: tileSize * 3, height: tileSize * 3 };
    }
    const xs = props.gameState.board.map(tile => tile.x);
    const ys = props.gameState.board.map(tile => tile.y);
    const minX = Math.min(...xs) - 1;
    const maxX = Math.max(...xs) + 1;
    const minY = Math.min(...ys) - 1;
    const maxY = Math.max(...ys) + 1;
    return {
        x: minX * tileSize,
        y: minY * tileSize,
        width: (maxX - minX + 1) * tileSize,
        height: (maxY - minY + 1) * tileSize
    };
});

const status = computed(() => {
    if (props.game.status === GameStatusEnum.FINISHED) {
        return t('gameFinished');
    }
    if (props.gameState.pendingTileId) {
        return t('deployOrEnd', { player: activePlayerName.value });
    }
    if (props.gameState.currentTile && placeableCells.value.size === 0) {
        return t('rotateToPlace', { player: activePlayerName.value });
    }
    return t('placeTile', { player: activePlayerName.value });
});

watch(
    () => [props.gameState.currentTile, props.gameState.pendingTileId],
    () => {
        rotation.value = 0;
        selectedCell.value = null;
    }
);

function isSegmentOccupied(featureType: CarcassonneFeatureType, segmentIndex: number): boolean {
    const tile = pendingTile.value;
    if (!tile) {
        return false;
    }
    const nodeKey = featureNodeKey(tile.id, featureType, segmentIndex);
    const root = featureGraph.value.nodeToFeature.get(nodeKey);
    const feature = root ? featureGraph.value.features.get(root) : undefined;
    return feature?.nodes.some(node => followerNodeKeys.value.has(node.key)) ?? false;
}

function hasAvailableDeployment(
    tile: CarcassonneTile,
    template: CarcassonneTileTemplate,
    board: CarcassonneTile[],
    followers: CarcassonneFollower[]
): boolean {
    const graph = buildFeatureGraph(board);
    const occupiedNodeKeys = new Set(followers.map(followerNodeKey));
    const featureTypes: CarcassonneFeatureType[] = ['city', 'road', 'field', 'cloister'];

    return featureTypes.some(featureType =>
        getFeatureGroupsForTemplate(template, featureType).some((group, segmentIndex) => {
            if (!group || group.length === 0) {
                return false;
            }
            const nodeKey = featureNodeKey(tile.id, featureType, segmentIndex);
            const root = graph.nodeToFeature.get(nodeKey);
            const feature = root ? graph.features.get(root) : undefined;
            return !(feature?.nodes.some(node => occupiedNodeKeys.has(node.key)) ?? false);
        })
    );
}

function cellTransform(cell: { x: number, y: number }) {
    return `translate(${cell.x * tileSize}, ${cell.y * tileSize})`;
}

function emptyCellClass(cell: { x: number, y: number }) {
    const key = positionKey(cell.x, cell.y);
    return {
        'can-place': canPlace.value && placeableCells.value.has(key),
        'needs-rotation': needsRotation(cell)
    };
}

function needsRotation(cell: { x: number, y: number }) {
    const key = positionKey(cell.x, cell.y);
    return canPlace.value && !placeableCells.value.has(key) && placeableCellsAnyRotation.value.has(key);
}

function followersOnTile(tileId: string) {
    return props.gameState.followers.filter(follower => follower.tileId === tileId);
}

function rotateLeft() {
    rotation.value = (rotation.value + 3) % 4;
}

function rotateRight() {
    rotation.value = (rotation.value + 1) % 4;
}

function createTileId(x: number, y: number) {
    const randomPart = globalThis.crypto?.randomUUID?.() ?? `${Date.now()}-${Math.random()}`;
    return `tile-${x}-${y}-${randomPart}`;
}

function handleCellClick(cell: { x: number, y: number }) {
    if (!canPlace.value) {
        return;
    }

    const templateId = props.gameState.currentTile;
    if (!templateId) {
        return;
    }

    const selected = selectedCell.value;
    const isSelected = selected?.x === cell.x && selected?.y === cell.y;

    if (!placeableCells.value.has(positionKey(cell.x, cell.y))) {
        const targetRotation = [0, 1, 2, 3].find(candidateRotation =>
            canPlaceTile(props.gameState.board, templateId, cell.x, cell.y, candidateRotation)
        );
        if (targetRotation !== undefined) {
            rotation.value = targetRotation;
            selectedCell.value = { x: cell.x, y: cell.y };
        }
        return;
    }

    if (isSelected) {
        confirmPlacement();
        return;
    }

    selectedCell.value = { x: cell.x, y: cell.y };
}

function confirmPlacement() {
    const cell = selectedCell.value;
    const templateId = props.gameState.currentTile;
    if (!canPlace.value || !cell || !selectedCellIsPlaceable.value || !templateId) {
        return;
    }

    const tileId = createTileId(cell.x, cell.y);
    const placedTile: CarcassonneTile = {
        id: tileId,
        templateId,
        x: cell.x,
        y: cell.y,
        rotation: rotation.value
    };
    const template = getTileTemplate(templateId);
    const canDeploy = template
        ? hasAvailableDeployment(
            placedTile,
            template,
            [...props.gameState.board, placedTile],
            props.gameState.followers
        )
        : false;

    selectedCell.value = null;
    const action: CarcassonnePlaceLandTileAction = {
        type: 'PlaceLandTileAction',
        tileId,
        x: cell.x,
        y: cell.y,
        rotation: rotation.value
    };
    performAction(action);
    if (followersInSupply.value <= 0 || (template && !canDeploy)) {
        endTurn();
    }
}

function deployFollower(option: DeploymentOption) {
    const tile = pendingTile.value;
    if (!tile || option.disabled) {
        return;
    }
    const action: CarcassonneDeployFollowerAction = {
        type: 'DeployFollowerAction',
        tileId: tile.id,
        featureType: option.featureType,
        segmentIndex: option.segmentIndex,
        followerType: option.followerType
    };
    performAction(action);
}

function endTurn() {
    const action: CarcassonneEndTurnAction = {
        type: 'EndTurnAction'
    };
    performAction(action);
}

function performAction<T extends GameAction>(action: T) {
    emit('performAction', action);
}

type PerformActionWithResponse = (action: GameAction) => Promise<any>;

const emit = defineEmits<{
    (e: 'performAction', action: GameAction): void,
}>();


</script>


<style scoped>
.carcassonne-game {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 256px;
    grid-template-rows: minmax(0, 1fr);
    gap: 12px;
    width: 100%;
    height: 100%;
    min-height: 0;
    padding: 12px;
    color: #263a32;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    overflow: hidden;
}

/* ------------------------------------------------------------ board */
.board-frame {
    position: relative;
    min-width: 0;
    min-height: 0;
    padding: 10px;
    border-radius: 20px;
    border: 1px solid #d8cfb8;
    background: #f8f3e7;
    box-shadow: 0 10px 24px rgba(45, 62, 48, .1), inset 0 0 0 1px rgba(255, 255, 255, .5);
    overflow: hidden;
}

.board-felt {
    position: absolute;
    inset: 10px;
    border-radius: 13px;
    background:
        radial-gradient(circle at 50% 45%, #eef0e2 0%, #dfe4d1 58%, #d3d9c3 100%);
    box-shadow: inset 0 0 60px rgba(80, 95, 65, .13);
    overflow: hidden;
}

.board-felt::before {
    content: "";
    position: absolute;
    inset: 0;
    pointer-events: none;
    background-image: radial-gradient(rgba(50, 78, 60, .14) 1px, transparent 1.2px);
    background-size: 20px 20px;
    opacity: .45;
    z-index: 0;
}

.board-felt :deep(.board-stage) {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
}

.board-felt :deep(.board-viewport) {
    width: 100%;
    height: 100%;
}

.board {
    display: block;
    width: 100%;
    height: 100%;
    user-select: none;
    filter: drop-shadow(0 4px 6px rgba(44, 58, 40, .18));
}

.board .empty-cell {
    fill: transparent;
    stroke: rgba(43, 67, 52, .3);
    stroke-width: 1.6;
    stroke-dasharray: 5 4;
}

.board .empty-cell.can-place {
    cursor: pointer;
    stroke: #1f6f5b;
    fill: rgba(31, 111, 91, .09);
    animation: cellPulse 2.6s ease-in-out infinite;
}

.board .empty-cell.can-place:hover {
    fill: rgba(31, 111, 91, .18);
}

.board .empty-cell.needs-rotation {
    cursor: pointer;
    stroke: #c6762f;
    fill: rgba(198, 118, 47, .1);
    animation: cellPulse 2.6s ease-in-out infinite;
}

.board .empty-cell.needs-rotation:hover {
    fill: rgba(198, 118, 47, .2);
}

@keyframes cellPulse {
    0%, 100% { opacity: .72; }
    50% { opacity: 1; }
}

.rotate-icon {
    fill: #c6762f;
    font-size: 25px;
    font-weight: 800;
    pointer-events: none;
    user-select: none;
}

.pending-outline {
    fill: none;
    stroke: #f2b45c;
    stroke-width: 3.6;
    rx: 4;
    pointer-events: none;
}

.tile-preview {
    pointer-events: none;
}

.tile-preview-graphic {
    opacity: .55;
}

.tile-preview-graphic.invalid {
    opacity: .3;
}

.tile-preview-outline {
    fill: none;
    stroke: #1f6f5b;
    stroke-width: 3.4;
    stroke-dasharray: 8 5;
}

.tile-preview-outline.invalid {
    stroke: #b34a37;
}

.deploy-marker {
    cursor: pointer;
}

.deploy-marker circle {
    fill: #1f6f5b;
    stroke: #fffdf8;
    stroke-width: 2px;
    transition: fill .15s;
}

.deploy-marker:not(.disabled):hover circle {
    fill: #175646;
}

.deploy-marker.disabled {
    cursor: not-allowed;
}

.deploy-marker.disabled circle {
    fill: #9aa198;
}

/* board overlays */
.board-turn-chip,
.board-legend {
    position: absolute;
    z-index: 3;
    display: flex;
    align-items: center;
    background: #fffdf8;
    color: #30463d;
    border: 1px solid #ddd5c1;
    box-shadow: 0 8px 18px rgba(46, 60, 48, .14);
}

.board-turn-chip {
    top: 22px;
    left: 22px;
    gap: 8px;
    max-width: calc(100% - 44px);
    padding: 7px 12px;
    border-radius: 999px;
    font-size: 11px;
    font-weight: 700;
}

.board-turn-chip .turn-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    flex: 0 0 auto;
    background: #1f6f5b;
    box-shadow: 0 0 0 3px rgba(31, 111, 91, .16);
}

.board-turn-chip .turn-text {
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

.board-legend {
    left: 22px;
    bottom: 20px;
    gap: 6px;
    flex-direction: column;
    align-items: flex-start;
    padding: 8px 10px;
    border-radius: 12px;
    font-size: 10px;
    color: #7e877e;
}

.legend-item {
    display: flex;
    align-items: center;
    gap: 6px;
    white-space: nowrap;
}

.legend-dot {
    width: 8px;
    height: 8px;
    border-radius: 3px;
    border: 1.5px solid #1f6f5b;
    background: rgba(31, 111, 91, .09);
    flex: 0 0 auto;
}

.legend-dot.rotate {
    border-color: #c6762f;
    background: rgba(198, 118, 47, .1);
}

/* ------------------------------------------------------------ turn panel */
.turn-panel {
    display: flex;
    flex-direction: column;
    gap: 8px;
    min-height: 0;
    min-width: 0;
    overflow: hidden;
}

.turn-steps {
    display: flex;
    gap: 4px;
    padding: 4px;
    border-radius: 999px;
    background: #f0ebdf;
    border: 1px solid #e3dccb;
    flex: 0 0 auto;
}

.step {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 5px;
    padding: 4px 3px;
    border-radius: 999px;
    font-size: 10px;
    color: #7e877e;
    white-space: nowrap;
}

.step span {
    width: 17px;
    height: 17px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    background: #e2dbc9;
    font-size: 9px;
    font-weight: 800;
}

.step.active {
    background: #1f6f5b;
    color: #fff;
    font-weight: 700;
}

.step.active span {
    background: rgba(255, 255, 255, .22);
    color: inherit;
}

.tile-card {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 11px 12px 10px;
    border-radius: 18px;
    background: #fffdf8;
    border: 1px solid #e3dccb;
    box-shadow: 0 10px 22px rgba(46, 60, 48, .07), 0 1px 2px rgba(46, 60, 48, .03);
    flex: 0 0 auto;
}

.card-kicker {
    font-size: 9.5px;
    font-weight: 800;
    letter-spacing: .14em;
    text-transform: uppercase;
    color: #7e877e;
    text-align: center;
}

.tile-preview-wrap {
    position: relative;
    width: 94px;
    height: 94px;
    margin: 6px 0 8px;
    padding: 7px;
    border-radius: 15px;
    display: grid;
    place-items: center;
    background: linear-gradient(145deg, #e9f1e7 0%, #dfeadd 100%);
    border: 1px solid #e3dccb;
    box-shadow: inset 0 2px 10px rgba(50, 75, 55, .12);
    flex: 0 0 auto;
}

.preview,
.deploy-preview {
    width: 100%;
    height: 100%;
    display: block;
    filter: drop-shadow(0 4px 6px rgba(44, 58, 40, .2));
}

.rotation-badge {
    position: absolute;
    right: -7px;
    bottom: -7px;
    min-width: 32px;
    padding: 3px 6px;
    border-radius: 999px;
    font-size: 9.5px;
    font-weight: 800;
    text-align: center;
    background: #1f6f5b;
    color: #fff;
    border: 2px solid #fffdf8;
    box-shadow: 0 4px 10px rgba(0, 0, 0, .18);
}

.tile-actions {
    display: flex;
    flex-direction: column;
    gap: 7px;
    width: 100%;
}

.rotate-row {
    display: flex;
    gap: 8px;
    width: 100%;
}

.rotate-btn {
    flex: 1;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 5px;
    padding: 8px 6px;
    border-radius: 11px;
    border: 1px solid #e3dccb;
    background: #f1ebdd;
    color: #263a32;
    font-size: 11px;
    font-weight: 700;
    transition: background .15s, transform .15s;
}

.rotate-btn:hover {
    background: #e9e1cf;
}

.rotate-btn:active {
    transform: translateY(1px);
}

.rotate-btn .arrow {
    font-size: 15px;
    line-height: 1;
}

.primary-btn {
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    padding: 9px 10px;
    border-radius: 11px;
    border: 1px solid #175646;
    background: #1f6f5b;
    color: #fff;
    font-size: 11.5px;
    font-weight: 800;
    box-shadow: 0 8px 16px rgba(31, 111, 91, .22);
    transition: filter .15s, transform .15s;
}

.primary-btn:hover:not(:disabled) {
    filter: brightness(1.07);
}

.primary-btn:active:not(:disabled) {
    transform: translateY(1px);
}

.primary-btn:disabled {
    opacity: .48;
    cursor: not-allowed;
    box-shadow: none;
}

.primary-btn kbd {
    font: inherit;
    font-size: 8.5px;
    font-weight: 700;
    padding: 2px 5px;
    border-radius: 5px;
    background: rgba(0, 0, 0, .18);
    opacity: .85;
}

.hint {
    margin: 0;
    font-size: 10px;
    line-height: 1.38;
    color: #7e877e;
    text-align: center;
}

.hint.warn {
    color: #b06f27;
}

.deploy-card .hint {
    text-align: left;
}

.waiting-card .hint {
    padding: 2px 4px 4px;
}

.stats-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    flex: 0 0 auto;
}

.stat-card {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px 9px;
    border-radius: 14px;
    background: #fffdf8;
    border: 1px solid #e3dccb;
    box-shadow: 0 6px 14px rgba(46, 60, 48, .05);
    min-width: 0;
}

.stat-icon {
    width: 28px;
    height: 28px;
    border-radius: 8px;
    flex: 0 0 auto;
    display: grid;
    place-items: center;
    background: rgba(31, 111, 91, .12);
    color: #1f6f5b;
}

.stat-icon svg {
    width: 16px;
    height: 16px;
    display: block;
}

.stat-card small {
    display: block;
    font-size: 9px;
    line-height: 1.15;
    color: #7e877e;
}

.stat-card strong {
    display: block;
    margin-top: 1px;
    font-size: 17px;
    line-height: 1.1;
    font-weight: 800;
    color: #22352e;
}

.tip-card {
    display: flex;
    gap: 8px;
    padding: 9px 10px;
    border-radius: 14px;
    background: #fffdf8;
    border: 1px solid #e3dccb;
    box-shadow: 0 6px 14px rgba(46, 60, 48, .05);
    min-height: 0;
    overflow: hidden;
    flex: 0 0 auto;
}

.tip-icon {
    width: 19px;
    height: 19px;
    border-radius: 50%;
    flex: 0 0 auto;
    display: grid;
    place-items: center;
    background: rgba(31, 111, 91, .12);
    color: #1f6f5b;
    font-size: 10px;
    font-weight: 800;
    border: 1px solid rgba(31, 111, 91, .3);
}

.tip-card b {
    display: block;
    margin-bottom: 1px;
    font-size: 10px;
    font-weight: 800;
    color: #263a32;
}

.tip-card p {
    margin: 0;
    font-size: 9.5px;
    line-height: 1.35;
    color: #7e877e;
}

/* ------------------------------------------------------------ compact / mobile layout */
@media (max-width: 800px) {
    .carcassonne-game {
        grid-template-columns: 1fr;
        grid-template-rows: auto auto;
        gap: 7px;
        height: auto;
        padding: 7px;
        overflow: visible;
    }

    .board-frame {
        height: clamp(280px, 46dvh, 420px);
        border-radius: 16px;
        padding: 7px;
        box-shadow: 0 10px 20px rgba(45, 62, 48, .12);
    }

    .board-felt {
        inset: 7px;
        border-radius: 11px;
    }

    .board-turn-chip {
        top: 14px;
        left: 14px;
        max-width: calc(100% - 28px);
        padding: 5px 9px;
        font-size: 10px;
    }

    .board-legend {
        display: none;
    }

    .turn-steps,
    .stats-row,
    .tip-card {
        display: none;
    }

    .turn-panel {
        order: -1;
        gap: 0;
        overflow: visible;
    }

    .tile-card {
        flex-direction: row;
        align-items: center;
        gap: 8px;
        padding: 8px;
        border-radius: 15px;
    }

    .card-kicker {
        display: none;
    }

    .tile-preview-wrap {
        width: 58px;
        height: 58px;
        margin: 0;
        padding: 5px;
        border-radius: 12px;
        flex: 0 0 auto;
    }

    .rotation-badge {
        right: -5px;
        bottom: -5px;
        min-width: 27px;
        padding: 2px 5px;
        font-size: 8.5px;
        border-width: 1.5px;
    }

    .tile-actions {
        gap: 6px;
        flex: 1;
        min-width: 0;
    }

    .rotate-row {
        gap: 6px;
    }

    .rotate-btn {
        padding: 7px 4px;
        font-size: 10px;
        gap: 3px;
        border-radius: 9px;
    }

    .rotate-btn .arrow {
        font-size: 14px;
    }

    .primary-btn {
        padding: 8px 7px;
        font-size: 10.5px;
        border-radius: 9px;
        box-shadow: none;
    }

    .primary-btn kbd {
        display: none;
    }

    .hint {
        display: none;
    }
}
</style>
