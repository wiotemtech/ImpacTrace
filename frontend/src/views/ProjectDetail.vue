<template>
  <div v-if="project">
    <h1 class="text-xl font-semibold text-navy-900">{{ project.name }}</h1>
    <p class="text-sm text-slate-500 mb-6">{{ project.code }} · {{ project.theme }}</p>

    <div class="bg-white rounded-xl p-5 shadow-sm border mb-6">
      <div class="flex items-center justify-between mb-3">
        <h2 class="font-medium text-navy-900">Data collection forms</h2>
        <button v-if="auth.canManageProjects" @click="showBuilder = !showBuilder" class="text-sm bg-navy-800 text-white rounded-lg px-3 py-1.5">
          {{ showBuilder ? 'Close' : '+ New form' }}
        </button>
      </div>
      <ul class="divide-y text-sm">
        <li v-for="f in project.forms" :key="f.id" class="py-2 flex justify-between items-center">
          <span>{{ f.title }} <span class="text-slate-400">v{{ f.version }}</span></span>
          <RouterLink :to="{ name: 'collect', params: { formId: f.id } }" class="text-navy-700 hover:underline">Collect data →</RouterLink>
        </li>
      </ul>

      <div v-if="showBuilder" class="mt-4 border-t pt-4">
        <div class="mb-4 flex flex-wrap items-start justify-between gap-3">
          <div>
            <h3 class="font-semibold text-slate-800">Build your form</h3>
            <p class="mt-1 text-sm text-slate-500">Add sections, then add the questions field staff will answer.</p>
          </div>
          <button type="button" @click="closeBuilder" class="text-sm text-slate-500 hover:text-slate-800">Close</button>
        </div>

        <label class="mb-1 block text-sm font-medium text-slate-700" for="form-title">Form title</label>
        <input id="form-title" v-model="newFormTitle" placeholder="e.g. Household needs assessment" class="mb-4 w-full rounded-lg border-slate-300" />

        <div class="mb-4 flex flex-wrap gap-2">
          <button type="button" @click="startBlankForm" class="rounded-lg border border-slate-300 px-3 py-2 text-sm text-slate-700 hover:bg-slate-50">
            Start blank
          </button>
          <button type="button" @click="startQuickForm" class="rounded-lg border border-slate-300 px-3 py-2 text-sm text-slate-700 hover:bg-slate-50">
            Use a quick-start survey
          </button>
          <button type="button" @click="toggleSchemaMode" class="rounded-lg border border-slate-300 px-3 py-2 text-sm text-slate-700 hover:bg-slate-50">
            {{ schemaMode === 'builder' ? 'Advanced: edit JSON' : 'Back to visual builder' }}
          </button>
        </div>

        <div v-if="schemaMode === 'builder'" class="space-y-4">
          <section v-for="(section, sectionIndex) in newFormSchema.sections" :key="section.id" class="rounded-xl border border-slate-200 bg-slate-50 p-4">
            <div class="mb-3 flex items-center gap-2">
              <label class="sr-only" :for="`section-title-${section.id}`">Section title</label>
              <input :id="`section-title-${section.id}`" v-model="section.title" placeholder="Section title" class="min-w-0 flex-1 rounded-lg border-slate-300 bg-white font-medium" />
              <button type="button" @click="removeSection(sectionIndex)" :disabled="newFormSchema.sections.length === 1" class="rounded-lg px-3 py-2 text-sm text-red-600 hover:bg-red-50 disabled:cursor-not-allowed disabled:opacity-40">
                Remove section
              </button>
            </div>

            <div v-if="section.fields.length" class="space-y-3">
              <div v-for="field in section.fields" :key="field.id" class="rounded-lg border border-slate-200 bg-white p-3">
                <div class="grid gap-3 md:grid-cols-2">
                  <label class="block text-xs font-medium text-slate-600">
                    Question
                    <input v-model="field.label" placeholder="Write your question" class="mt-1 w-full rounded-lg border-slate-300 text-sm" />
                  </label>
                  <label class="block text-xs font-medium text-slate-600">
                    Answer type
                    <select v-model="field.type" @change="updateFieldType(field)" class="mt-1 w-full rounded-lg border-slate-300 bg-white text-sm">
                      <option v-for="type in fieldTypes" :key="type.value" :value="type.value">{{ type.label }}</option>
                    </select>
                  </label>
                </div>

                <label v-if="['select', 'multi_select'].includes(field.type)" class="mt-3 block text-xs font-medium text-slate-600">
                  Choices <span class="font-normal text-slate-400">(separate with commas)</span>
                  <input :value="(field.options || []).join(', ')" @input="updateFieldOptions(field, $event.target.value)" placeholder="Option 1, Option 2, Option 3" class="mt-1 w-full rounded-lg border-slate-300 bg-white text-sm" />
                </label>

                <div class="mt-3 flex justify-end">
                  <button type="button" @click="removeField(sectionIndex, field.id)" class="text-xs font-medium text-red-600 hover:underline">Remove question</button>
                </div>
              </div>
            </div>
            <p v-else class="rounded-lg border border-dashed border-slate-300 bg-white p-4 text-center text-sm text-slate-500">
              This section is empty. Add your first question below.
            </p>

            <button type="button" @click="addField(sectionIndex)" class="mt-3 rounded-lg bg-white px-3 py-2 text-sm font-medium text-navy-800 ring-1 ring-slate-300 hover:bg-slate-100">
              + Add question
            </button>
          </section>

          <button type="button" @click="addSection" class="w-full rounded-lg border border-dashed border-slate-400 px-3 py-3 text-sm font-medium text-slate-700 hover:bg-slate-50">
            + Add section
          </button>
        </div>

        <div v-else>
          <p class="mb-2 text-sm text-slate-500">Edit the form schema as JSON. It must contain a <code>sections</code> array.</p>
          <textarea v-model="schemaJson" rows="12" spellcheck="false" class="w-full rounded-lg border-slate-300 font-mono text-xs" aria-label="Form schema JSON"></textarea>
        </div>

        <p v-if="schemaMode === 'builder'" class="mt-2 text-xs text-slate-500">
          Need ID, signature, photo, voice, or scoring fields? Add them in the advanced JSON editor.
        </p>
        <p v-if="!newFormTitle.trim()" class="mt-3 text-sm text-slate-500">Enter a form title to enable saving.</p>
        <p v-if="schemaValidationError" class="mt-3 rounded-lg bg-amber-50 p-3 text-sm text-amber-800" role="status">{{ schemaValidationError }}</p>
        <p v-if="formError" class="mt-3 rounded-lg bg-red-50 p-3 text-sm text-red-700" role="alert">{{ formError }}</p>

        <div class="mt-4 flex flex-wrap items-center justify-between gap-3">
          <p class="text-xs text-slate-500">Consent is included to protect every respondent.</p>
          <button type="button" @click="createForm" :disabled="!canCreateForm" class="rounded-lg bg-navy-800 px-4 py-2 text-sm font-semibold text-white hover:bg-navy-700 disabled:cursor-not-allowed disabled:opacity-50">
            {{ savingForm ? 'Saving…' : 'Save form' }}
          </button>
        </div>
      </div>
    </div>

    <div class="bg-white rounded-xl p-5 shadow-sm border">
      <div class="mb-3 flex flex-wrap items-center justify-between gap-3">
        <div>
          <h2 class="font-medium text-navy-900">Officers on this project</h2>
          <p class="mt-1 text-sm text-slate-500">Choose the M&E, Project, and Field Officers who can work on this project.</p>
        </div>
        <button v-if="auth.canManageProjects" type="button" @click="openOfficerEditor" class="rounded-lg bg-navy-800 px-3 py-2 text-sm font-medium text-white hover:bg-navy-700">
          Assign officers
        </button>
      </div>

      <ul v-if="project.officers?.length" class="text-sm divide-y">
        <li v-for="o in project.officers" :key="o.id" class="py-2 flex justify-between">
          <span>{{ o.name }}</span>
          <span class="text-slate-400 uppercase text-xs">{{ o.role }}</span>
        </li>
      </ul>
      <p v-else class="text-sm text-slate-500">No officers have been assigned yet.</p>

      <div v-if="showOfficerEditor" class="mt-4 rounded-xl border border-slate-200 bg-slate-50 p-4">
        <div class="mb-3 flex items-start justify-between gap-3">
          <div>
            <h3 class="font-medium text-slate-800">Assign project officers</h3>
            <p class="mt-1 text-sm text-slate-500">Select everyone who should have access. Existing assignments are checked.</p>
          </div>
          <button type="button" @click="showOfficerEditor = false" class="text-sm text-slate-500 hover:text-slate-800">Close</button>
        </div>

        <p v-if="loadingOfficerCandidates" class="py-3 text-sm text-slate-500" role="status">Loading organisation officers…</p>
        <div v-else-if="availableOfficers.length" class="max-h-72 space-y-2 overflow-y-auto">
          <label v-for="officer in availableOfficers" :key="officer.id" class="flex cursor-pointer items-center gap-3 rounded-lg border border-slate-200 bg-white p-3">
            <input v-model="selectedOfficerIds" type="checkbox" :value="officer.id" :disabled="!officer.is_active && !selectedOfficerIds.includes(officer.id)" />
            <span class="min-w-0 flex-1">
              <span class="block text-sm font-medium text-slate-800">{{ officer.name }}</span>
              <span class="block text-xs uppercase text-slate-500">{{ officer.role }}<span v-if="!officer.is_active"> · inactive</span></span>
            </span>
          </label>
        </div>
        <p v-else-if="!loadingOfficerCandidates && !officerError" class="rounded-lg bg-white p-3 text-sm text-slate-500">
          No eligible officers found. Add M&E, Project, or Field Officer accounts first.
        </p>

        <p v-if="officerError" class="mt-3 rounded-lg bg-red-50 p-3 text-sm text-red-700" role="alert">{{ officerError }}</p>
        <div class="mt-4 flex justify-end gap-2">
          <button type="button" @click="showOfficerEditor = false" :disabled="savingOfficerAssignments" class="rounded-lg px-3 py-2 text-sm text-slate-600 disabled:opacity-50">Cancel</button>
          <button type="button" @click="saveOfficerAssignments" :disabled="loadingOfficerCandidates || savingOfficerAssignments || !!officerError" class="rounded-lg bg-navy-800 px-4 py-2 text-sm font-medium text-white hover:bg-navy-700 disabled:cursor-not-allowed disabled:opacity-50">
            {{ savingOfficerAssignments ? 'Saving…' : 'Save assignments' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import api from '../api/client'
import { useAuthStore } from '../store/auth'

const route = useRoute()
const auth = useAuthStore()
const project = ref(null)
const showBuilder = ref(false)
const newFormTitle = ref('')
const showOfficerEditor = ref(false)
const availableOfficers = ref([])
const selectedOfficerIds = ref([])
const loadingOfficerCandidates = ref(false)
const savingOfficerAssignments = ref(false)
const officerError = ref('')
let nextSchemaId = 1
const newFormSchema = ref(createBlankSchema())
const schemaJson = ref('')
const schemaMode = ref('builder')
const formError = ref('')
const savingForm = ref(false)
const fieldTypes = [
  { value: 'text', label: 'Short answer' },
  { value: 'textarea', label: 'Long answer' },
  { value: 'number', label: 'Number' },
  { value: 'date', label: 'Date' },
  { value: 'select', label: 'Choose one' },
  { value: 'multi_select', label: 'Choose multiple' },
  { value: 'boolean_yes_no', label: 'Yes / no' },
  { value: 'gps', label: 'GPS location' },
]

function createBlankSchema() {
  return { sections: [{ id: `section_${nextSchemaId++}`, title: 'Section 1', fields: [] }] }
}

function createField(label = 'New question', type = 'text', options) {
  return {
    id: `question_${nextSchemaId++}`,
    label,
    type,
    ...(options ? { options } : {}),
  }
}

function validateSchema(schema) {
  if (!schema || !Array.isArray(schema.sections) || schema.sections.length === 0) {
    return 'Add at least one section to your form.'
  }

  for (const [sectionIndex, section] of schema.sections.entries()) {
    if (!section || typeof section.title !== 'string' || !section.title.trim()) {
      return `Add a title to section ${sectionIndex + 1}.`
    }
    if (!Array.isArray(section.fields) || section.fields.length === 0) {
      return `Add at least one question to "${section.title}".`
    }

    for (const field of section.fields) {
      if (!field || typeof field.id !== 'string' || !field.id
        || typeof field.label !== 'string' || !field.label.trim()
        || typeof field.type !== 'string' || !field.type) {
        return `Complete every question in "${section.title}" with a label and answer type.`
      }
      if (['select', 'multi_select'].includes(field.type)) {
        if (!Array.isArray(field.options) || !field.options.some((option) => typeof option === 'string' && option.trim())) {
          return `Add at least one choice to "${field.label}".`
        }
      }
    }
  }

  return ''
}

const schemaValidationError = computed(() => {
  let schema = newFormSchema.value

  if (schemaMode.value === 'json') {
    try {
      schema = JSON.parse(schemaJson.value)
    } catch {
      return 'The JSON is not valid yet. Check for missing commas or quotes.'
    }
  }

  return validateSchema(schema)
})

const canCreateForm = computed(() => (
  newFormTitle.value.trim() && !schemaValidationError.value && !savingForm.value
))

async function load() {
  const { data } = await api.get(`/projects/${route.params.id}`)
  project.value = data
}

async function openOfficerEditor() {
  showOfficerEditor.value = true
  officerError.value = ''
  selectedOfficerIds.value = (project.value?.officers || []).map((officer) => officer.id)
  loadingOfficerCandidates.value = true

  try {
    const { data } = await api.get(`/projects/${route.params.id}/officer-candidates`)
    availableOfficers.value = data
  } catch (error) {
    officerError.value = error.response?.data?.message || 'Could not load officers for this project.'
  } finally {
    loadingOfficerCandidates.value = false
  }
}

async function saveOfficerAssignments() {
  savingOfficerAssignments.value = true
  officerError.value = ''

  try {
    const { data } = await api.put(`/projects/${route.params.id}`, {
      officer_ids: selectedOfficerIds.value,
    })
    project.value = { ...project.value, officers: data.officers }
    showOfficerEditor.value = false
  } catch (error) {
    const validationErrors = error.response?.data?.errors
    officerError.value = validationErrors
      ? Object.values(validationErrors).flat().join(' ')
      : error.response?.data?.message || 'Could not save officer assignments.'
  } finally {
    savingOfficerAssignments.value = false
  }
}

function startBlankForm() {
  newFormSchema.value = createBlankSchema()
  schemaJson.value = ''
  schemaMode.value = 'builder'
  formError.value = ''
}

function startQuickForm() {
  newFormSchema.value = {
    sections: [
      {
        id: `section_${nextSchemaId++}`,
        title: 'Respondent details',
        fields: [
          createField('Respondent name'),
          createField('Age', 'number'),
          createField('Gender', 'select', ['Female', 'Male', 'Prefer not to say']),
          createField('Community or village'),
        ],
      },
      {
        id: `section_${nextSchemaId++}`,
        title: 'Survey questions',
        fields: [
          createField('What is your main concern?', 'textarea'),
          createField('Would you like to be contacted for follow-up?', 'boolean_yes_no'),
        ],
      },
    ],
  }
  schemaJson.value = ''
  schemaMode.value = 'builder'
  formError.value = ''
}

function addSection() {
  newFormSchema.value.sections.push({
    id: `section_${nextSchemaId++}`,
    title: `Section ${newFormSchema.value.sections.length + 1}`,
    fields: [],
  })
}

function removeSection(sectionIndex) {
  if (newFormSchema.value.sections.length > 1) newFormSchema.value.sections.splice(sectionIndex, 1)
}

function addField(sectionIndex) {
  newFormSchema.value.sections[sectionIndex].fields.push(createField())
}

function removeField(sectionIndex, fieldId) {
  const fields = newFormSchema.value.sections[sectionIndex].fields
  const fieldIndex = fields.findIndex((field) => field.id === fieldId)
  if (fieldIndex !== -1) fields.splice(fieldIndex, 1)
}

function updateFieldType(field) {
  if (['select', 'multi_select'].includes(field.type)) {
    if (!field.options?.length) field.options = ['Option 1', 'Option 2']
  } else {
    delete field.options
  }
}

function updateFieldOptions(field, value) {
  field.options = value.split(',').map((option) => option.trim()).filter(Boolean)
}

function toggleSchemaMode() {
  formError.value = ''

  if (schemaMode.value === 'builder') {
    schemaJson.value = JSON.stringify(newFormSchema.value, null, 2)
    schemaMode.value = 'json'
    return
  }

  try {
    const schema = JSON.parse(schemaJson.value)
    const schemaIssue = validateSchema(schema)
    if (schemaIssue) {
      formError.value = schemaIssue
      return
    }
    newFormSchema.value = {
      ...schema,
      sections: schema.sections.map((section) => ({
        ...section,
        id: section.id || `section_${nextSchemaId++}`,
      })),
    }
    schemaMode.value = 'builder'
  } catch {
    formError.value = 'The JSON is not valid. Fix it before returning to the visual builder.'
  }
}

function closeBuilder() {
  showBuilder.value = false
  formError.value = ''
}

async function createForm() {
  if (!canCreateForm.value) return

  savingForm.value = true
  formError.value = ''

  try {
    const form_schema = schemaMode.value === 'json' ? JSON.parse(schemaJson.value) : newFormSchema.value
    await api.post(`/projects/${route.params.id}/forms`, {
      title: newFormTitle.value.trim(),
      form_schema,
      requires_consent: true,
      requires_signature: true,
      requires_id_capture: true,
      requires_photo: true,
      allows_voice_note: true,
    })
    await load()
    showBuilder.value = false
    newFormTitle.value = ''
    startBlankForm()
  } catch (error) {
    const validationErrors = error.response?.data?.errors
    formError.value = validationErrors
      ? Object.values(validationErrors).flat().join(' ')
      : error.response?.data?.message || 'Could not save the form. Please try again.'
  } finally {
    savingForm.value = false
  }
}

onMounted(load)
</script>
