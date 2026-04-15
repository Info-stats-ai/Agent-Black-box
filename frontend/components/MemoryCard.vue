<template>
  <div
    :class="['card-sm p-4 cursor-pointer transition-all duration-200', isQuarantined ? 'border-red-500/30 bg-red-950/20' : '', isExpanded ? 'ring-1 ring-accent-500/40' : 'hover:border-surface-600']"
    @click="isExpanded = !isExpanded"
  >
    <!-- Header -->
    <div class="flex items-start justify-between gap-2 mb-2">
      <div class="flex items-center gap-2 flex-wrap">
        <span :class="['badge border text-xs', layerColor]">
          {{ memoryLayerLabel(item.layer) }}
        </span>
        <span :class="['badge border text-xs', statusBadge]">
          {{ item.status }}
        </span>
      </div>
      <div class="flex items-center gap-2">
        <span class="text-xs font-mono text-surface-600">{{ item.id.slice(0, 8) }}</span>
        <span :class="['text-xs font-bold w-5 h-5 rounded flex items-center justify-center transition-all', isExpanded ? 'bg-accent-600 text-white' : 'bg-surface-800 text-surface-400']">
          {{ isExpanded ? '−' : '+' }}
        </span>
      </div>
    </div>

    <h4 class="text-sm font-semibold text-surface-200 mb-1 font-mono">{{ item.key }}</h4>

    <!-- Collapsed: short preview -->
    <div v-if="!isExpanded" class="text-xs text-surface-400 mb-3 line-clamp-2">
      {{ previewText }}
    </div>

    <!-- Expanded: full content -->
    <div v-if="isExpanded" class="mt-3 pt-3 border-t border-surface-800 space-y-3" @click.stop>

      <!-- Command output -->
      <div v-if="val.cmd" class="space-y-1">
        <div class="text-[10px] font-semibold text-surface-500 uppercase tracking-wider">Command</div>
        <pre class="text-xs font-mono text-emerald-400 bg-surface-950 rounded-lg p-2.5 overflow-x-auto whitespace-pre-wrap">$ {{ val.cmd }}</pre>
      </div>

      <div v-if="val.exit !== undefined" class="flex items-center gap-2">
        <span class="text-[10px] font-semibold text-surface-500 uppercase tracking-wider">Exit Code</span>
        <span :class="['badge border text-xs font-mono', val.exit === 0 ? 'badge-success' : 'badge-error']">{{ val.exit }}</span>
      </div>

      <div v-if="val.out" class="space-y-1">
        <div class="text-[10px] font-semibold text-surface-500 uppercase tracking-wider">Output</div>
        <pre class="text-xs font-mono text-surface-300 bg-surface-950 rounded-lg p-2.5 overflow-x-auto whitespace-pre-wrap break-words max-h-60">{{ val.out }}</pre>
      </div>

      <!-- File content -->
      <div v-if="val.path" class="space-y-1">
        <div class="text-[10px] font-semibold text-surface-500 uppercase tracking-wider">File Path</div>
        <code class="text-xs font-mono text-accent-400 bg-surface-800 px-2 py-1 rounded block">{{ val.path }}</code>
      </div>

      <div v-if="val.size !== undefined" class="flex items-center gap-2">
        <span class="text-[10px] font-semibold text-surface-500 uppercase tracking-wider">Size</span>
        <span class="text-xs text-surface-400">{{ val.size }} bytes</span>
      </div>

      <div v-if="val.preview" class="space-y-1">
        <div class="text-[10px] font-semibold text-surface-500 uppercase tracking-wider">File Content</div>
        <pre class="text-xs font-mono text-surface-300 bg-surface-950 rounded-lg p-2.5 overflow-x-auto whitespace-pre-wrap break-words max-h-60">{{ val.preview }}</pre>
      </div>

      <div v-if="val.action" class="flex items-center gap-2">
        <span class="text-[10px] font-semibold text-surface-500 uppercase tracking-wider">Action</span>
        <span :class="['badge border text-xs', val.action === 'write' ? 'badge-warning' : 'badge-info']">{{ val.action }}</span>
      </div>

      <!-- Report content -->
      <div v-if="val.report" class="space-y-1">
        <div class="text-[10px] font-semibold text-surface-500 uppercase tracking-wider">Report</div>
        <pre class="text-xs font-mono text-surface-300 bg-surface-950 rounded-lg p-2.5 overflow-x-auto whitespace-pre-wrap break-words max-h-80">{{ val.report }}</pre>
      </div>

      <!-- Summary / outcome -->
      <div v-if="val.summary" class="space-y-1">
        <div class="text-[10px] font-semibold text-surface-500 uppercase tracking-wider">Summary</div>
        <p class="text-sm text-surface-300 bg-surface-900/50 rounded-lg p-2.5">{{ val.summary }}</p>
      </div>

      <div v-if="val.outcome" class="space-y-1">
        <div class="text-[10px] font-semibold text-surface-500 uppercase tracking-wider">Outcome</div>
        <p class="text-sm text-green-400 bg-green-900/10 border border-green-700/30 rounded-lg p-2.5">{{ val.outcome }}</p>
      </div>

      <!-- Generic: show full value as JSON for anything else -->
      <div v-if="showGenericJson" class="space-y-1">
        <div class="text-[10px] font-semibold text-surface-500 uppercase tracking-wider">Full Data</div>
        <pre class="text-xs font-mono text-surface-400 bg-surface-950 rounded-lg p-2.5 overflow-x-auto whitespace-pre-wrap break-words max-h-60">{{ formattedValue }}</pre>
      </div>
    </div>

    <!-- Stats -->
    <div class="grid grid-cols-3 gap-2 text-xs mb-3" :class="isExpanded ? 'mt-3' : ''">
      <div>
        <span class="text-surface-600 block">Confidence</span>
        <span :class="item.confidence > 0.7 ? 'text-emerald-400' : item.confidence > 0.4 ? 'text-amber-400' : 'text-red-400'">
          {{ (item.confidence * 100).toFixed(0) }}%
        </span>
      </div>
      <div>
        <span class="text-surface-600 block">Contradiction</span>
        <span :class="item.contradiction_score > 0.5 ? 'text-red-400' : 'text-surface-400'">
          {{ (item.contradiction_score * 100).toFixed(0) }}%
        </span>
      </div>
      <div>
        <span class="text-surface-600 block">Importance</span>
        <span class="text-surface-300">{{ (item.importance_score * 100).toFixed(0) }}%</span>
      </div>
    </div>

    <div v-if="item.tags.length" class="flex flex-wrap gap-1 mb-2">
      <span
        v-for="tag in item.tags"
        :key="tag"
        :class="['badge border text-[10px]', tagColor(tag)]"
      >
        {{ tag }}
      </span>
    </div>

    <div class="text-[10px] text-surface-600 font-mono">
      {{ formatDateTime(item.updated_at) }}
      <span v-if="item.source"> · {{ item.source }}</span>
    </div>
  </div>
</template>

<script setup lang="ts">
import type { MemoryItem } from '~/types'
import { memoryLayerLabel, memoryLayerColor, formatDateTime } from '~/utils/format'

const props = defineProps<{ item: MemoryItem }>()

const isExpanded = ref(false)
const isQuarantined = computed(() => props.item.status === 'quarantined')
const layerColor = computed(() => memoryLayerColor(props.item.layer))

const val = computed(() => {
  if (typeof props.item.value === 'object' && props.item.value !== null) return props.item.value
  return {}
})

const previewText = computed(() => {
  const v = props.item.value
  if (typeof v === 'string') return v
  return JSON.stringify(v)
})

const formattedValue = computed(() => {
  const v = props.item.value
  if (typeof v === 'string') return v
  return JSON.stringify(v, null, 2)
})

const KNOWN_KEYS = new Set(['cmd', 'exit', 'out', 'path', 'size', 'preview', 'action', 'report', 'summary', 'outcome'])
const showGenericJson = computed(() => {
  const v = val.value
  if (typeof props.item.value === 'string') return true
  const keys = Object.keys(v)
  return keys.length > 0 && !keys.some(k => KNOWN_KEYS.has(k))
})

function tagColor(tag: string): string {
  const map: Record<string, string> = {
    command: 'bg-emerald-500/20 text-emerald-400 border-emerald-500/30',
    file: 'bg-blue-500/20 text-blue-400 border-blue-500/30',
    read: 'bg-cyan-500/20 text-cyan-400 border-cyan-500/30',
    write: 'bg-amber-500/20 text-amber-400 border-amber-500/30',
    output: 'bg-purple-500/20 text-purple-400 border-purple-500/30',
    outcome: 'bg-green-500/20 text-green-400 border-green-500/30',
    report: 'bg-accent-500/20 text-accent-400 border-accent-500/30',
    error: 'bg-red-500/20 text-red-400 border-red-500/30',
  }
  return map[tag] || 'bg-surface-700/50 text-surface-400 border-surface-600/50'
}

const statusMap: Record<string, string> = {
  active: 'bg-emerald-500/20 text-emerald-400 border-emerald-500/30',
  stale: 'bg-amber-500/20 text-amber-400 border-amber-500/30',
  quarantined: 'bg-red-500/20 text-red-400 border-red-500/30',
  archived: 'bg-surface-700/50 text-surface-500 border-surface-600/50',
}
const statusBadge = computed(() => statusMap[props.item.status] || '')
</script>
