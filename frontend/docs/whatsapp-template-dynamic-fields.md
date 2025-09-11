# WhatsApp Template Dynamic Fields Implementation

## Overview

This document describes the implementation of dynamic field functionality for WhatsApp templates in the CRM Messenger's Canned Response feature. The feature allows users to fill in dynamic values for WhatsApp templates that contain placeholders like `{{1}}`, `{{2}}`, etc.

## Features Added

### 1. Dynamic Field Detection
- Automatically detects dynamic fields in WhatsApp templates using regex pattern `\{\{(\d+)\}\}`
- Extracts field numbers and creates input fields for each placeholder
- Supports multiple dynamic fields in a single template

### 2. Template Fields Interface
- **Two-step process**: Template selection → Field filling → Send
- **Template Preview**: Shows the original template with placeholders
- **Dynamic Input Fields**: Individual input fields for each detected placeholder
- **Validation**: Ensures all required fields are filled before sending
- **Back Navigation**: Easy return to template selection

### 3. Smart Template Handling
- **Templates with dynamic fields**: Show field filling interface
- **Templates without dynamic fields**: Direct apply (existing behavior)
- **Field validation**: Real-time validation with error messages
- **Template processing**: Replace placeholders with user input

## Technical Implementation

### New Components

#### File: `apps/crm/frontend/src/components/Icons/ArrowLeftIcon.vue`
**Purpose**: Back navigation icon for the template fields interface

```vue
<template>
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="h-5 w-5">
    <path d="M19 12H5M12 19l-7-7 7-7" />
  </svg>
</template>
```

### Enhanced CannedResponseSelectorModal

#### New State Variables
```javascript
// WhatsApp Template Fields State
const showTemplateFields = ref(false)
const selectedTemplate = ref(null)
const dynamicFields = ref([])
const fieldValues = ref([])
const fieldErrors = ref([])
```

#### New Computed Properties
```javascript
// Template validation
const isTemplateValid = computed(() => {
  if (!selectedTemplate.value) return false
  if (dynamicFields.value.length === 0) return true
  
  // Check if all required fields are filled
  return fieldValues.value.every((value, index) => {
    return value && value.trim() !== ''
  })
})
```

#### New Functions

**1. Dynamic Field Extraction**
```javascript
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
```

**2. Dynamic Field Replacement**
```javascript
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
```

**3. Enhanced Template Selection**
```javascript
function handleWhatsAppTemplateSelect(template) {
  if (!template) return
  
  selectedTemplate.value = template
  const fields = extractDynamicFields(template)
  
  if (fields.length > 0) {
    // Show fields view for templates with dynamic content
    dynamicFields.value = fields
    fieldValues.value = new Array(fields.length).fill('')
    fieldErrors.value = new Array(fields.length).fill('')
    showTemplateFields.value = true
  } else {
    // Direct apply for templates without dynamic content
    const cleanMessage = stripHtmlTags(template.template || '')
    emit('apply', {
      ...template,
      message: cleanMessage,
      title: template.template_name || 'Unnamed Template',
      template_name: template.actual_name || template.name
    })
  }
}
```

**4. Template Message Sending**
```javascript
function sendTemplateMessage() {
  if (!selectedTemplate.value) return
  
  // Validate fields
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
  
  // Replace dynamic fields and send
  const processedMessage = replaceDynamicFields(selectedTemplate.value, fieldValues.value)
  const cleanMessage = stripHtmlTags(processedMessage)
  
  emit('apply', {
    ...selectedTemplate.value,
    message: cleanMessage,
    title: selectedTemplate.value.template_name || 'Unnamed Template',
    template_name: selectedTemplate.value.actual_name || selectedTemplate.value.name
  })
  
  // Reset state
  showTemplateFields.value = false
  selectedTemplate.value = null
  dynamicFields.value = []
  fieldValues.value = []
  fieldErrors.value = []
}
```

### UI Changes

#### Template Selection View
- Maintains existing template grid layout
- Clicking on templates with dynamic fields shows field interface
- Clicking on templates without dynamic fields applies directly

#### Template Fields View
- **Header**: Template name with back button
- **Template Preview**: Shows original template with placeholders
- **Dynamic Fields**: Input fields for each detected placeholder
- **Validation**: Real-time error messages for empty fields
- **Action Buttons**: Cancel and Send Template Message

#### Template Field Input
```html
<div
  v-for="(field, index) in dynamicFields"
  :key="index"
  class="space-y-1"
>
  <label class="block text-sm font-medium text-gray-700">
    {{ __('Field') }} {{ index + 1 }}
  </label>
  <TextInput
    v-model="fieldValues[index]"
    :placeholder="`Enter value for {{${index + 1}}}`"
    class="w-full"
  />
  <div v-if="fieldErrors[index]" class="text-sm text-red-600">
    {{ fieldErrors[index] }}
  </div>
</div>
```

## User Experience Flow

### For Templates with Dynamic Fields
1. **Select Template**: Click on WhatsApp template in the grid
2. **Fill Fields**: Enter values for each detected placeholder
3. **Validate**: System validates all fields are filled
4. **Send**: Click "Send Template Message" to apply with filled values

### For Templates without Dynamic Fields
1. **Select Template**: Click on WhatsApp template in the grid
2. **Direct Apply**: Template is immediately applied to message box

## Dynamic Field Detection

### Supported Patterns
- `{{1}}`, `{{2}}`, `{{3}}`, etc.
- Numbers can be in any order (e.g., `{{3}}`, `{{1}}`, `{{2}}`)
- Duplicate numbers are handled (only one field per number)

### Example Template
```
Hello {{1}}, your order {{2}} is ready for pickup at {{3}}.
```
**Detected Fields**: [1, 2, 3]
**Generated Fields**: 3 input fields for values

## Validation Rules

1. **Required Fields**: All detected dynamic fields must be filled
2. **Non-empty Values**: Fields cannot be empty or only whitespace
3. **Real-time Feedback**: Error messages appear immediately for empty fields
4. **Send Button State**: Disabled until all fields are valid

## Error Handling

- **Missing Template**: Early return if no template selected
- **Empty Fields**: Clear error messages for each empty field
- **Invalid Data**: Graceful handling of malformed template data
- **State Reset**: Clean state reset after successful send

## Backward Compatibility

- **Existing Canned Responses**: No changes to existing functionality
- **Non-WhatsApp Platforms**: No changes to existing behavior
- **Templates without Dynamic Fields**: Work exactly as before
- **API Compatibility**: No changes to existing API structure

## State Management

### Modal State Reset
```javascript
watch(show, (value) => {
  if (value) {
    activeTab.value = 'canned'
    showTemplateFields.value = false
    selectedTemplate.value = null
    dynamicFields.value = []
    fieldValues.value = []
    fieldErrors.value = []
    nextTick(() => searchInput.value?.el?.focus())
  }
})
```

### Template Fields State
- **showTemplateFields**: Controls which view to show
- **selectedTemplate**: Currently selected template
- **dynamicFields**: Array of field numbers detected
- **fieldValues**: Array of user input values
- **fieldErrors**: Array of error messages for each field

## Future Enhancements

1. **Field Labels**: Custom labels for each dynamic field
2. **Field Types**: Support for different input types (date, number, etc.)
3. **Template Variables**: Support for named variables instead of numbers
4. **Preview Mode**: Real-time preview of filled template
5. **Template Validation**: Backend validation of template structure

## Files Modified

- `apps/crm/frontend/src/components/CannedResponseSelectorModal.vue`
- `apps/crm/frontend/src/components/Icons/ArrowLeftIcon.vue` (new)

## Testing Scenarios

1. **Template with Dynamic Fields**: Verify field detection and filling
2. **Template without Dynamic Fields**: Verify direct apply
3. **Empty Fields**: Verify validation and error messages
4. **Multiple Fields**: Verify handling of multiple placeholders
5. **Field Order**: Verify handling of non-sequential field numbers
6. **State Reset**: Verify clean state after send or cancel
7. **Back Navigation**: Verify return to template selection
8. **Modal Reset**: Verify state reset when modal closes

## Impact

- ✅ Enhanced WhatsApp template functionality with dynamic field support
- ✅ Improved user experience for complex templates
- ✅ Maintains backward compatibility with existing features
- ✅ Robust validation and error handling
- ✅ Clean and intuitive user interface
- ✅ No impact on existing canned response functionality





