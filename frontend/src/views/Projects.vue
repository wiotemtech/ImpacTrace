<template>
  <div>
    <div class="mb-4 flex flex-col gap-3 md:flex-row md:items-center md:justify-between">
      <h1 class="text-xl font-semibold text-navy-900">Projects</h1>

      <div v-if="auth.isSuperAdmin" class="flex items-center gap-2 rounded-xl border border-slate-200 bg-white px-3 py-2 shadow-sm">
        <span class="text-xs font-medium uppercase tracking-[0.12em] text-slate-500">Organisation</span>
        <select :value="selectedOrgValue" @change="setSelectedOrg" class="rounded-lg border-slate-300 bg-white text-sm">
          <option value="">All organisations</option>
          <option v-for="org in organizations" :key="org.id" :value="String(org.id)">{{ org.name }}</option>
        </select>
      </div>

      <button v-if="auth.canManageProjects" @click="openCreate" class="bg-navy-800 text-white text-sm rounded-lg px-4 py-2">
        + New project
      </button>
    </div>

    <div class="grid md:grid-cols-2 gap-4">
      <RouterLink v-for="p in projects" :key="p.id" :to="`/app/projects/${p.id}`"
        class="bg-white rounded-xl p-5 shadow-sm border hover:border-sky-300 hover:shadow-md">
        <div class="flex items-center justify-between gap-3">
          <div class="text-xs uppercase tracking-[0.12em] text-slate-400">{{ p.code }}</div>
          <span v-if="auth.isSuperAdmin && p.organization" class="rounded-full bg-slate-100 px-2 py-1 text-[10px] font-medium text-slate-600">{{ p.organization.name }}</span>
        </div>
        <div class="mt-3 text-lg font-semibold text-slate-800">{{ p.name }}</div>
        <div class="mt-2 text-sm text-slate-500">{{ p.forms?.length || 0 }} form(s) · {{ p.officers?.length || 0 }} officer(s)</div>
      </RouterLink>
    </div>

    <div v-if="showCreate" class="fixed inset-0 bg-black/40 flex items-center justify-center p-4 z-50">
      <form class="max-h-[90vh] overflow-y-auto bg-white rounded-xl p-6 w-full max-w-md" @submit.prevent="create">
        <h2 class="font-medium text-navy-900 mb-4">New project</h2>
        <div class="space-y-3">
          <label for="project-code" class="block text-sm font-medium text-slate-700">
            Project code <span class="text-red-600">*</span>
          </label>
          <input id="project-code" v-model.trim="form.code" required maxlength="100" placeholder="e.g. MECPA-REACT-2027" class="w-full rounded-lg border-slate-300" />

          <label for="project-name" class="block text-sm font-medium text-slate-700">
            Project name <span class="text-red-600">*</span>
          </label>
          <input id="project-name" v-model.trim="form.name" required maxlength="255" placeholder="Enter a project name" class="w-full rounded-lg border-slate-300" />

          <label for="project-theme" class="block text-sm font-medium text-slate-700">Theme (optional)</label>
          <input id="project-theme" v-model.trim="form.theme" maxlength="255" placeholder="e.g. Climate resilience" class="w-full rounded-lg border-slate-300" />

          <label for="project-funder" class="block text-sm font-medium text-slate-700">Donor / funder (optional)</label>
          <input id="project-funder" v-model.trim="form.donor_funder" maxlength="255" placeholder="Enter donor or funder" class="w-full rounded-lg border-slate-300" />
        </div>

        <p v-if="createError" class="mt-4 rounded-lg bg-red-50 p-3 text-sm text-red-700" role="alert">{{ createError }}</p>

        <div class="flex justify-end gap-2 mt-5">
          <button type="button" @click="showCreate = false" :disabled="creatingProject" class="px-4 py-2 text-sm text-slate-500 disabled:opacity-50">Cancel</button>
          <button type="submit" :disabled="creatingProject" class="px-4 py-2 text-sm bg-navy-800 text-white rounded-lg disabled:cursor-not-allowed disabled:opacity-50">
            {{ creatingProject ? 'Creating…' : 'Create' }}
          </button>
        </div>
        <p class="text-xs text-slate-400 mt-3">
          After creating the project, open it to build its data-collection form(s) — every project gets its own,
          the same way MECPA's household survey is just one form under one project.
        </p>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import api from '../api/client'
import { useAuthStore } from '../store/auth'

const auth = useAuthStore()
const projects = ref([])
const organizations = ref([])
const showCreate = ref(false)
const creatingProject = ref(false)
const createError = ref('')
const selectedOrgValue = ref(auth.selectedOrganizationId ? String(auth.selectedOrganizationId) : '')
const form = ref({ code: '', name: '', theme: '', donor_funder: '' })

async function loadOrganizations() {
  if (!auth.isSuperAdmin) return

  const { data } = await api.get('/organizations')
  organizations.value = data

  if (!auth.selectedOrganizationId && data[0]) {
    auth.setSelectedOrganization(data[0].id)
  }

  selectedOrgValue.value = auth.selectedOrganizationId ? String(auth.selectedOrganizationId) : ''
}

async function load() {
  if (auth.isSuperAdmin && !auth.selectedOrganizationId) {
    await loadOrganizations()
  }

  const { data } = await api.get('/projects')
  projects.value = data
}

function setSelectedOrg(event) {
  const value = event.target.value
  auth.setSelectedOrganization(value || null)
  selectedOrgValue.value = value || ''
  load()
}

function openCreate() {
  createError.value = ''
  showCreate.value = true
}

async function create() {
  createError.value = ''

  if (auth.isSuperAdmin && !auth.selectedOrganizationId) {
    createError.value = 'Please select an organisation before creating a project.'
    return
  }

  creatingProject.value = true
  try {
    const { data } = await api.post('/projects', form.value, { timeout: 15000 })
    projects.value = [data, ...projects.value]
    showCreate.value = false
    form.value = { code: '', name: '', theme: '', donor_funder: '' }
  } catch (error) {
    const validationErrors = error.response?.data?.errors
    createError.value = validationErrors
      ? Object.values(validationErrors).flat().join(' ')
      : error.response?.data?.message
        || (['ECONNABORTED', 'ETIMEDOUT'].includes(error.code)
          ? 'The request timed out. Check that MySQL is running and Laravel can connect to the database.'
          : !error.response
            ? 'Could not reach the API. Check that Laravel is running and VITE_API_URL is correct.'
            : 'Unable to create the project. Please try again.')
  } finally {
    creatingProject.value = false
  }
}

watch(() => auth.selectedOrganizationId, () => {
  selectedOrgValue.value = auth.selectedOrganizationId ? String(auth.selectedOrganizationId) : ''
  load()
})

onMounted(async () => {
  await loadOrganizations()
  await load()
})
</script>
