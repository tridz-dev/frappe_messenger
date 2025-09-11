<template>
  <Dialog
    v-model="show"
    :options="{
      title: modalTitle,
      size: '4xl',
    }"
  >
    <template #body-content>
      <!-- Tabs for WhatsApp platform -->
      <div v-if="isWhatsApp" class="flex border-b border-gray-200 mb-4">
        <button
          @click="activeTab = 'canned'"
          :class="[
            'px-4 py-2 text-sm font-medium border-b-2 transition-colors',
            activeTab === 'canned'
              ? 'border-blue-500 text-blue-600'
              : 'border-transparent text-gray-500 hover:text-gray-700'
          ]"
        >
          {{ __('Canned Responses') }}
        </button>
        <button
          @click="activeTab = 'whatsapp'"
          :class="[
            'px-4 py-2 text-sm font-medium border-b-2 transition-colors',
            activeTab === 'whatsapp'
              ? 'border-blue-500 text-blue-600'
              : 'border-transparent text-gray-500 hover:text-gray-700'
          ]"
        >
          {{ __('WhatsApp Templates') }}
        </button>
      </div>

      <TextInput
        ref="searchInput"
        v-model="search"
        type="text"
        :placeholder="searchPlaceholder"
      >
        <template #prefix>
          <FeatherIcon name="search" class="h-4 w-4 text-gray-500" />
        </template>
      </TextInput>

      <!-- Canned Responses Tab -->
      <div v-if="!isWhatsApp || activeTab === 'canned'">
      <div
          v-if="filteredCannedResponses.length"
        class="mt-2 grid max-h-[560px] grid-cols-1 md:grid-cols-3 gap-2 overflow-y-auto"
      >
        <div
            v-for="template in filteredCannedResponses"
          :key="template.name"
          class="flex h-56 cursor-pointer flex-col gap-2 rounded-lg border p-3 hover:bg-gray-100"
          @click="handleTemplateSelect(template)"
        >
          <div class="border-b pb-2 text-base font-semibold">
            {{ template.title }}
          </div>
          <div 
            class="flex-1 overflow-hidden text-sm text-gray-600 prose prose-sm max-w-none"
            v-html="formatMessage(template.message)"
          />
        </div>
      </div>
      <div v-else class="mt-2">
        <div class="flex h-56 flex-col items-center justify-center">
          <div class="text-lg text-gray-500">
            {{ __('No canned responses found') }}
          </div>
        </div>
      </div>
      </div>

      <!-- WhatsApp Templates Tab -->
      <div v-if="isWhatsApp && activeTab === 'whatsapp'">
        <!-- Template Selection View -->
        <div v-if="!showTemplateFields">
          <div
            v-if="filteredWhatsAppTemplates.length"
            class="mt-2 grid max-h-[560px] grid-cols-1 md:grid-cols-3 gap-2 overflow-y-auto"
          >
            <div
              v-for="template in filteredWhatsAppTemplates"
              :key="template.name"
              class="flex h-56 cursor-pointer flex-col gap-2 rounded-lg border p-3 hover:bg-gray-100"
              @click="handleWhatsAppTemplateSelect(template)"
            >
              <div class="border-b pb-2 text-base font-semibold">
                {{ template.template_name || 'Unnamed Template' }}
              </div>
              <div 
                class="flex-1 overflow-hidden text-sm text-gray-600 prose prose-sm max-w-none"
                v-html="formatMessage(template.template || '')"
              />
            </div>
          </div>
          <div v-else class="mt-2">
            <div class="flex h-56 flex-col items-center justify-center">
              <div class="text-lg text-gray-500">
                {{ __('No WhatsApp templates found') }}
              </div>
            </div>
          </div>
        </div>

        <!-- Template Fields View -->
        <div v-else class="mt-2">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-lg font-semibold">{{ __('Preview and Edit Template') }}</h3>
            <Button
              appearance="minimal"
              :icon="ArrowLeftIcon"
              @click="showTemplateFields = false"
            >
              {{ __('Back') }}
            </Button>
          </div>
          
          <!-- Template Name Display -->
          <div class="mb-4 p-3 bg-blue-50 rounded-lg border border-blue-200">
            <div class="text-sm font-medium text-blue-800 mb-1">{{ __('Template Name') }}</div>
            <div class="text-base text-blue-900 font-semibold">
              {{ selectedTemplate?.template_name || 'Unnamed Template' }}
            </div>
            <!-- Dynamic Values Status -->
            <div v-if="dynamicValuesLoaded" class="mt-2 text-xs text-green-700 bg-green-100 px-2 py-1 rounded">
              ✓ {{ __('Values auto-loaded from') }} {{ dynamicValuesSource }}
            </div>
            <div v-else-if="selectedTemplate?.for_doctype" class="mt-2 text-xs text-amber-700 bg-amber-100 px-2 py-1 rounded">
              ⚠ {{ __('No matching data found for') }} {{ selectedTemplate.for_doctype }}
            </div>
          </div>
          
          <div class="space-y-4">
            <!-- Template Preview -->
            <div class="bg-gray-50 rounded-lg p-4">
              <div class="text-sm font-medium text-gray-700 mb-2">{{ __('Live Preview') }}</div>
              <div class="text-sm text-gray-600 min-h-[60px] p-3 bg-white rounded border" v-html="formatMessage(templatePreview)"></div>
            </div>

            <!-- Dynamic Fields -->
            <div v-if="dynamicFields.length > 0" class="space-y-3">
              <div class="text-sm font-medium text-gray-700">{{ __('Template Fields') }}</div>
              <div
                v-for="(field, index) in dynamicFields"
                :key="index"
                class="space-y-1"
              >
                <label class="block text-sm font-medium text-gray-700">
                  {{ __('Field') }} {{ index + 1 }} <span class="text-gray-500">({{ getFieldPlaceholder(field) }})</span>
                </label>
                <TextInput
                  v-model="fieldValues[index]"
                  :placeholder="getFieldPlaceholderText(field)"
                  class="w-full"
                />
                <div v-if="fieldErrors[index]" class="text-sm text-red-600">
                  {{ fieldErrors[index] }}
                </div>
              </div>
            </div>

            <!-- No Dynamic Fields Message -->
            <div v-else class="text-center py-4 text-gray-500">
              {{ __('This template has no dynamic fields. You can send it as is.') }}
            </div>

            <!-- Action Buttons -->
            <div class="flex justify-end gap-2 pt-4 border-t">
              <Button
                appearance="minimal"
                @click="showTemplateFields = false"
              >
                {{ __('Cancel') }}
              </Button>
              <Button
                appearance="primary"
                :disabled="!isTemplateValid"
                @click="sendTemplateMessage"
              >
                {{ __('Send Template Message') }}
              </Button>
            </div>
          </div>
        </div>
      </div>

      <!-- <div class="flex justify-end mt-4">
        <Button
          :label="__('New Canned Response')"
          @click="
            () => {
              $router.push('/canned-responses#new');
              templates.data = null;
            }
          "
        />
      </div> -->
    </template>
  </Dialog>
</template>

<script setup>
import { ref, computed, nextTick, watch, onMounted } from 'vue'
import { createListResource, createResource, Dialog, TextInput, Button, FeatherIcon, call } from 'frappe-ui'
import ArrowLeftIcon from '@/components/Icons/ArrowLeftIcon.vue'

const props = defineProps({
  doctype: {
    type: String,
    default: 'Messenger Canned Response'
  },
  platform: {
    type: String,
    default: ''
  },
  conversationData: {
    type: Object,
    default: null
  }
})

const show = defineModel()
const searchInput = ref('')
const emit = defineEmits(['apply', 'apply-template'])
const search = ref('')
const activeTab = ref('canned')

// WhatsApp Template Fields State
const showTemplateFields = ref(false)
const selectedTemplate = ref(null)
const dynamicFields = ref([])
const fieldValues = ref([])
const fieldErrors = ref([])
const dynamicValuesLoaded = ref(false)
const dynamicValuesSource = ref('')

// Check if current platform is WhatsApp
const isWhatsApp = computed(() => {
  return props.platform?.toLowerCase() === 'whatsapp'
})

// Modal title based on platform
const modalTitle = computed(() => {
  return isWhatsApp.value ? __('Templates & Responses') : __('Canned Responses')
})

// Search placeholder based on active tab
const searchPlaceholder = computed(() => {
  if (!isWhatsApp.value) return __('Search canned responses...')
  return activeTab.value === 'canned' 
    ? __('Search canned responses...') 
    : __('Search WhatsApp templates...')
})

// Canned Responses Resource
const templates = createListResource({
  type: 'list',
  doctype: 'Messenger Canned Response',
  cache: ['cannedResponses', props.doctype],
  fields: ['title', 'message', 'modified'],
  orderBy: 'modified desc',
  pageLength: 99999
})

// WhatsApp Templates Resource
const whatsappTemplates = createResource({
  url: 'frappe_messenger.api.messenger.get_whatsapp_templates',
  cache: ['whatsappTemplates'],
  auto: false
})

onMounted(() => {
  if (templates.data == null) {
    templates.fetch()
  }
  if (isWhatsApp.value && whatsappTemplates.data == null) {
    whatsappTemplates.fetch()
  }
})

// Debug WhatsApp templates data
watch(() => whatsappTemplates.data, (newData) => {
  console.log('WhatsApp Templates Data:', newData)
}, { immediate: true })

// Watch for platform changes to load WhatsApp templates
watch(() => props.platform, (newPlatform) => {
  if (newPlatform?.toLowerCase() === 'whatsapp' && whatsappTemplates.data == null) {
    whatsappTemplates.fetch()
  }
})

// Filtered canned responses
const filteredCannedResponses = computed(() => {
  return templates.data?.filter((template) => {
    return template.title.toLowerCase().includes(search.value.toLowerCase())
  }) ?? []
})

// Filtered WhatsApp templates
const filteredWhatsAppTemplates = computed(() => {
  const templates = whatsappTemplates.data || []
  if (!Array.isArray(templates)) return []
  
  return templates.filter((template) => {
    if (!template || !template.template_name) return false
    return template.template_name.toLowerCase().includes(search.value.toLowerCase())
  })
})

// Template validation
const isTemplateValid = computed(() => {
  if (!selectedTemplate.value) return false
  
  // For templates with dynamic fields, all fields must be filled
  if (dynamicFields.value.length > 0) {
    return fieldValues.value.every((value, index) => {
      return value && value.trim() !== ''
    })
  }
  
  // For templates without dynamic fields, always valid
  return true
})

// Real-time template preview with field values
const templatePreview = computed(() => {
  if (!selectedTemplate.value) return ''
  
  let content = selectedTemplate.value.template || ''
  
  // Replace dynamic fields with current values
  dynamicFields.value.forEach((fieldNumber, index) => {
    const value = fieldValues.value[index] || ''
    const regex = new RegExp(`\\{\\{${fieldNumber}\\}\\}`, 'g')
    content = content.replace(regex, value || `{{${fieldNumber}}}`)
  })
  
  return content
})

// Function to get field placeholder for display
function getFieldPlaceholder(field) {
  return `{{${field}}}`
}

// Function to get field placeholder text for input
function getFieldPlaceholderText(field) {
  return `Enter value for {{${field}}}`
}

// Function to format message for display
function formatMessage(message) {
  if (!message) return ''
  
  // Convert markdown-style formatting to HTML
  message = message.replace(/_(.*?)_/g, '<i>$1</i>')
  message = message.replace(/\*(.*?)\*/g, '<b>$1</b>')
  message = message.replace(/~(.*?)~/g, '<s>$1</s>')
  message = message.replace(/```(.*?)```/g, '<code>$1</code>')
  message = message.replace(/`(.*?)`/g, '<code>$1</code>')
  message = message.replace(/^> (.*)$/gm, '<blockquote>$1</blockquote>')
  message = message.replace(/\n/g, '<br>')
  
  return message
}

// Function to strip HTML tags when applying the template
function stripHtmlTags(html) {
  const tmp = document.createElement('DIV')
  tmp.innerHTML = html
  return tmp.textContent || tmp.innerText || ''
}

// Function to handle canned response selection
function handleTemplateSelect(template) {
  // Strip HTML tags when applying the template
  const cleanMessage = stripHtmlTags(template.message)
  emit('apply', {
    ...template,
    message: cleanMessage
  })
}

// Function to extract dynamic fields from template
function extractDynamicFields(template) {
  if (!template) return []
  
  const templateContent = template.template || ''
  const fieldRegex = /\{\{(\d+)\}\}/g
  const fields = []
  let match
  
  while ((match = fieldRegex.exec(templateContent)) !== null) {
    const fieldNumber = parseInt(match[1])
    if (!fields.includes(fieldNumber)) {
      fields.push(fieldNumber)
    }
  }
  
  return fields.sort((a, b) => a - b)
}

// Function to replace dynamic fields in template
function replaceDynamicFields(template, fieldValues) {
  if (!template) return ''
  
  let content = template.template || ''
  const fields = extractDynamicFields(template)
  
  fields.forEach((fieldNumber, index) => {
    const value = fieldValues[index] || ''
    const regex = new RegExp(`\\{\\{${fieldNumber}\\}\\}`, 'g')
    content = content.replace(regex, value)
  })
  
  return content
}

// Function to handle WhatsApp template selection
async function handleWhatsAppTemplateSelect(template) {
  if (!template) return
  
  console.log('WhatsApp template selected:', template)
  
  selectedTemplate.value = template
  const fields = extractDynamicFields(template)
  
  // Always show template edit page for all WhatsApp templates
  dynamicFields.value = fields
  fieldValues.value = new Array(fields.length).fill('')
  fieldErrors.value = new Array(fields.length).fill('')
  showTemplateFields.value = true
  
  // Try to fetch dynamic values from linked doctypes
  await fetchDynamicValues(template)
}

// Function to fetch dynamic values from linked doctypes
async function fetchDynamicValues(template) {
  try {
    // Get conversation ID from props or parent component
    const conversationId = props.conversationData?.name || props.conversation
    
    console.log('Fetching dynamic values for:', {
      conversationId,
      templateName: template.name,
      conversationData: props.conversationData
    })
    
    if (!conversationId) {
      console.log('No conversation ID available for fetching dynamic values')
      return
    }
    
    console.log('Making API call with:', {
      conversation_id: conversationId,
      template_name: template.name
    })
    
    const response = await call('frappe_messenger.api.messenger.get_whatsapp_template_dynamic_values', {
      conversation_id: conversationId,
      template_name: template.name
    })
    
    console.log('API response:', response)
    
    if (response && response.success && response.values) {
      // Populate field values with fetched data
      response.values.forEach((value, index) => {
        if (index < fieldValues.value.length) {
          fieldValues.value[index] = value
        }
      })
      
      // Set success indicators
      dynamicValuesLoaded.value = true
      dynamicValuesSource.value = response.source_doctype
      
      // Show success message
      console.log(`Dynamic values loaded from ${response.source_doctype}: ${response.message}`)
    } else {
      console.log('No dynamic values available:', response?.message || 'Unknown error')
      dynamicValuesLoaded.value = false
      dynamicValuesSource.value = ''
    }
  } catch (error) {
    console.error('Error fetching dynamic values:', error)
    // Don't show error to user, just log it
  }
}

// Function to send template message
function sendTemplateMessage() {
  if (!selectedTemplate.value) return
  
  // Validate fields only if there are dynamic fields
  if (dynamicFields.value.length > 0) {
    const hasErrors = fieldValues.value.some((value, index) => {
      if (!value || value.trim() === '') {
        fieldErrors.value[index] = __('This field is required')
        return true
      } else {
        fieldErrors.value[index] = ''
        return false
      }
    })
    
    if (hasErrors) return
  }
  
  // Replace dynamic fields and send
  const processedMessage = replaceDynamicFields(selectedTemplate.value, fieldValues.value)
  const cleanMessage = stripHtmlTags(processedMessage)
  
  // Create template parameters array in the correct order
  const templateParameters = fieldValues.value.map(value => value || '')
  
  // Emit template-specific event with all required data
  emit('apply-template', {
    message: cleanMessage,
    template_name: selectedTemplate.value.actual_name || selectedTemplate.value.name,
    name: selectedTemplate.value.name,
    template_parameters: templateParameters,
    use_template: true,
    title: selectedTemplate.value.template_name || 'Unnamed Template'
  })
  
  // Reset state
  showTemplateFields.value = false
  selectedTemplate.value = null
  dynamicFields.value = []
  fieldValues.value = []
  fieldErrors.value = []
}

// Reset active tab when modal opens
watch(show, (value) => {
  if (value) {
    activeTab.value = 'canned'
    showTemplateFields.value = false
    selectedTemplate.value = null
    dynamicFields.value = []
    fieldValues.value = []
    fieldErrors.value = []
    dynamicValuesLoaded.value = false
    dynamicValuesSource.value = ''
    nextTick(() => searchInput.value?.el?.focus())
  }
})
</script>

<style>
.prose {
  @apply text-gray-600;
}
.prose :where(p, span, a) {
  @apply !text-gray-600;
}
.prose :where(code) {
  @apply !bg-gray-100 !text-gray-800 !px-1 !py-0.5 !rounded;
}
.prose :where(blockquote) {
  @apply !border-l-2 !border-gray-300 !pl-2 !italic;
}
</style> 