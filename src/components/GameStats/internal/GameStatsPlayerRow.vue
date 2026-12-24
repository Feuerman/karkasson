<template>
  <div
    :data-testid="entry.isMe ? TEST_IDS.gameStatsOwnPlayer : undefined"
    class="flex items-center gap-3 px-2 py-2.5"
    :class="
      entry.isMe
        ? 'rounded-card bg-secondary/15 shadow-[inset_0_0_0_1px_rgba(163,124,44,0.35)]'
        : ''
    "
  >
    <span
      class="h-3 w-3 shrink-0 rounded-full ring-1 ring-black/20"
      :class="playerBackgroundColorClass(entry.player.color)"
    >
      <img
        v-if="entry.player.avatarUrl"
        :src="entry.player.avatarUrl"
        :alt="entry.player.name ?? ''"
        class="h-3 w-3 rounded-full object-cover"
      />
    </span>
    <span
      :title="entry.player.name ?? ''"
      class="min-w-0 flex-1 truncate text-body font-semibold text-text"
    >
      <span class="mr-1">{{ entry.player.name }}</span>
      <UIcon
        v-if="entry.isLeader"
        name="i-lucide-crown"
        class="inline h-4 w-4 align-[-1px] text-secondary-dark"
        :title="t('stats_leader')"
        :aria-label="t('stats_leader')"
      />
      <span
        v-if="entry.isMe"
        class="ml-1 rounded-sm bg-secondary/30 px-1 text-caption font-bold tracking-wide text-tertiary uppercase"
      >
        {{ t('stats_you') }}
      </span>
    </span>
    <span class="flex shrink-0 items-center gap-1.5 text-label tabular-nums">
      <span
        :title="
          t('stats_ordinary_in_supply', {
            count: followers.ordinaryFollowers,
          })
        "
        class="flex items-center gap-1"
      >
        <span
          class="inline-block h-2.5 w-2.5 rounded-[3px] border border-black/25"
          :class="playerBackgroundColorClass(entry.player.color)"
        />
        {{ followers.ordinaryFollowers }}
      </span>
      <span
        v-if="followers.bigFollowers !== undefined"
        class="flex items-center gap-1"
        :title="
          t('stats_big_in_supply', {
            count: followers.bigFollowers ?? 0,
          })
        "
      >
        <UIcon
          name="i-lucide-users-round"
          class="h-4 w-4 text-secondary-dark"
        />
        {{ followers.bigFollowers ?? 0 }}
      </span>
      <UIcon
        name="i-lucide-church"
        class="ml-0.5 h-4 w-4"
        :class="
          followers.monks > 0 ? 'text-secondary-dark' : 'text-text-muted/40'
        "
        :title="
          followers.monks > 0
            ? t('stats_abbot_in_supply')
            : t('stats_abbot_on_board')
        "
      />
    </span>
    <span class="flex shrink-0 flex-col items-end gap-0.5">
      <span
        :title="scoreBreakdownTitle ?? t('stats_game_points')"
        :data-testid="scoreChanged ? TEST_IDS.gameStatsScoreChanged : undefined"
        class="text-title font-bold tabular-nums text-text"
        :class="{ 'stats-score-bump': scoreChanged }"
      >
        {{ entry.score }}
      </span>
      <span
        v-if="
          showProjection &&
          !gameBoard.gameIsEnded &&
          (entry.projectedScore ?? 0) > 0
        "
        class="text-caption text-text-muted tabular-nums"
      >
        {{
          t('stats_final_projection', {
            score: entry.score + (entry.projectedScore ?? 0),
          })
        }}
      </span>
      <span
        v-if="turnScore > 0"
        :data-testid="TEST_IDS.gameStatsTurnScore"
        :title="t('stats_turn_score', { score: turnScore })"
        class="rounded-sm bg-success/15 px-1 text-caption leading-4 font-bold tabular-nums text-success-dark"
      >
        +{{ turnScore }}
      </span>
    </span>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import UIcon from '@nuxt/ui/components/Icon.vue'
import type { IGameBoard } from '@/types/game'
import type { RankedPlayer } from '@/utils/players'
import { TEST_IDS } from '@/data/testIds'
import { t } from '@/utils/i18n'
import { playerBackgroundColorClass } from '@/utils/colors'

const props = withDefaults(
  defineProps<{
    entry: RankedPlayer & { projectedScore?: number }
    gameBoard: IGameBoard
    scoreChanged?: boolean
    turnScore?: number
    scoreBreakdownTitle?: string
    showProjection?: boolean
  }>(),
  {
    scoreChanged: false,
    turnScore: 0,
    scoreBreakdownTitle: undefined,
    showProjection: false,
  }
)

const followers = computed(
  () =>
    props.gameBoard.playersFollowers[props.entry.player.id] ?? {
      ordinaryFollowers: 0,
      bigFollowers: 0,
      monks: 0,
    }
)
</script>
