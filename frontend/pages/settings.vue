<template>
  <div class="max-w-2xl mx-auto">
    <div class="mb-8">
      <h1 class="text-2xl font-bold text-white mb-2">Settings</h1>
      <p class="text-surface-400">Connect GitHub to access private repos and create PRs automatically.</p>
    </div>

    <div class="card p-6 space-y-5 mb-6">
      <div>
        <h2 class="text-lg font-semibold text-white mb-1">GitHub Integration</h2>
        <p class="text-sm text-surface-400 mb-4">
          Paste a GitHub Personal Access Token (PAT) with <code class="text-accent-400">repo</code> scope.
          <a href="https://github.com/settings/tokens/new?scopes=repo&description=AgentBlackBox" target="_blank" class="text-accent-400 hover:text-accent-300 ml-1">Generate one here →</a>
        </p>

        <div v-if="auth.user.value?.github_username" class="flex items-center gap-3 p-3 bg-green-900/20 border border-green-700/40 rounded-lg mb-4">
          <span class="text-green-400 text-sm">Connected as <strong>{{ auth.user.value.github_username }}</strong></span>
        </div>

        <div class="space-y-3">
          <div>
            <label class="block text-sm font-medium text-surface-300 mb-1.5">GitHub Personal Access Token</label>
            <input v-model="ghToken" type="password" class="input-field" placeholder="ghp_xxxxxxxxxxxx" />
          </div>
          <div>
            <label class="block text-sm font-medium text-surface-300 mb-1.5">Your GitHub Username</label>
            <input v-model="ghUsername" class="input-field" placeholder="your-github-username" />
          </div>
        </div>

        <div v-if="ghError" class="text-red-400 text-sm mt-3">{{ ghError }}</div>
        <div v-if="ghSuccess" class="text-green-400 text-sm mt-3">{{ ghSuccess }}</div>

        <button class="btn-primary mt-4" :disabled="ghSaving" @click="saveGithub">
          {{ ghSaving ? 'Saving...' : 'Save GitHub Token' }}
        </button>
      </div>
    </div>

    <!-- Docker Package Download -->
    <div class="card p-6 space-y-4">
      <div>
        <h2 class="text-lg font-semibold text-white mb-1">Docker Package</h2>
        <p class="text-sm text-surface-400 mb-4">
          Download the entire Agent Black Box as a portable Docker image bundle.
          Load it on any machine with <code class="text-accent-400">docker load &lt; agent-blackbox.tar.gz</code> then run <code class="text-accent-400">make up</code>.
        </p>

        <div v-if="exportLoading" class="flex items-center gap-2 text-surface-400 text-sm">
          <div class="w-4 h-4 border-2 border-accent-500 border-t-transparent rounded-full animate-spin" />
          Checking...
        </div>

        <div v-else-if="exportInfo?.available" class="space-y-3">
          <div class="flex items-center gap-3 p-3 bg-emerald-900/20 border border-emerald-700/40 rounded-lg">
            <span class="text-2xl">📦</span>
            <div>
              <div class="text-sm font-medium text-emerald-400">Package Ready</div>
              <div class="text-xs text-surface-500">agent-blackbox.tar.gz · {{ exportInfo.size_mb }} MB</div>
            </div>
          </div>
          <a
            :href="apiBase + '/api/export/download'"
            download="agent-blackbox.tar.gz"
            class="btn-primary inline-flex items-center gap-2"
          >
            ↓ Download Docker Package ({{ exportInfo.size_mb }} MB)
          </a>
        </div>

        <div v-else class="space-y-3">
          <div class="flex items-center gap-3 p-3 bg-surface-800 border border-surface-700 rounded-lg">
            <span class="text-2xl">⚠️</span>
            <div>
              <div class="text-sm font-medium text-surface-300">Package Not Built Yet</div>
              <div class="text-xs text-surface-500">Run the export command to build the Docker images</div>
            </div>
          </div>
          <div class="bg-surface-950 rounded-lg p-3">
            <pre class="text-xs font-mono text-surface-400">cd AI_Sandbox_Hack
make export</pre>
          </div>
          <p class="text-xs text-surface-500">After running this, refresh the page to download.</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const auth = useAuth()
const ghToken = ref('')
const ghUsername = ref(auth.user.value?.github_username || '')
const ghSaving = ref(false)
const ghError = ref('')
const ghSuccess = ref('')

const apiBase = useRuntimeConfig().public.apiBase || 'http://localhost:8000'
const exportInfo = ref<{ available: boolean; size_mb: number; filename: string | null } | null>(null)
const exportLoading = ref(true)

async function loadExportStatus() {
  exportLoading.value = true
  try {
    const res = await $fetch<{ available: boolean; size_mb: number; filename: string | null }>(`${apiBase}/api/export/status`)
    exportInfo.value = res
  } catch {
    exportInfo.value = { available: false, size_mb: 0, filename: null }
  } finally {
    exportLoading.value = false
  }
}

onMounted(() => {
  loadExportStatus()
})

async function saveGithub() {
  if (!ghToken.value || !ghUsername.value) return
  ghSaving.value = true
  ghError.value = ''
  ghSuccess.value = ''
  try {
    await auth.saveGithubToken(ghToken.value, ghUsername.value)
    ghSuccess.value = `Connected as ${ghUsername.value}`
    ghToken.value = ''
  } catch (e: unknown) {
    ghError.value = e instanceof Error ? e.message : 'Failed to save token'
  } finally {
    ghSaving.value = false
  }
}
</script>
