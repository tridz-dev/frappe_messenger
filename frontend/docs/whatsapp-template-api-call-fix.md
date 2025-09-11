# WhatsApp Template API Call Fix

## Issue Description

The WhatsApp template dynamic values feature was not working because the API call `frappe_messenger.api.messenger.get_whatsapp_template_dynamic_values` was not being made. The issue was that the `CannedResponseSelectorModal` component was not receiving the conversation data needed to make the API call.

## Root Cause

The problem was in the component prop passing chain:

1. **MessengerBox.vue** had `conversationData` but was not passing it to `CannedResponseSelectorModal`
2. **CannedResponseSelectorModal.vue** was trying to access `props.conversationData?.name` but the prop was not defined
3. This resulted in `conversationId` being `undefined`, causing the API call to be skipped

## Solution

### 1. **Updated MessengerBox.vue**

**File:** `apps/frappe_messenger/frontend/src/components/MessengerBox.vue`

**Change:** Added `conversation-data` prop to the `CannedResponseSelectorModal` component

```html
<!-- Before -->
<CannedResponseSelectorModal
  v-model="showCannedResponseModal"
  :platform="conversationData?.platform"
  @apply="handleCannedResponseSelect"
/>

<!-- After -->
<CannedResponseSelectorModal
  v-model="showCannedResponseModal"
  :platform="conversationData?.platform"
  :conversation-data="conversationData"
  @apply="handleCannedResponseSelect"
/>
```

### 2. **Updated CannedResponseSelectorModal.vue**

**File:** `apps/frappe_messenger/frontend/src/components/CannedResponseSelectorModal.vue`

**Changes:**

#### A. Added conversationData Prop
```javascript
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
```

#### B. Added Debug Logging
```javascript
// Function to handle WhatsApp template selection
async function handleWhatsAppTemplateSelect(template) {
  if (!template) return
  
  console.log('WhatsApp template selected:', template)
  
  // ... rest of the function
}

// Function to fetch dynamic values from linked doctypes
async function fetchDynamicValues(template) {
  try {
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
    
    // ... rest of the function
  } catch (error) {
    console.error('Error fetching dynamic values:', error)
  }
}
```

## Technical Details

### Data Flow

1. **MessengerDetail.vue** → **MessengerBox.vue**
   - Passes `conversationData` (full conversation object)

2. **MessengerBox.vue** → **CannedResponseSelectorModal.vue**
   - Now passes `conversationData` via `:conversation-data` prop

3. **CannedResponseSelectorModal.vue**
   - Receives `conversationData` prop
   - Extracts `conversationId` from `props.conversationData?.name`
   - Makes API call with proper conversation ID

### Debug Information

The fix includes comprehensive debug logging to help troubleshoot any future issues:

- **Template Selection**: Logs when a WhatsApp template is selected
- **Conversation Data**: Logs the conversation data structure
- **API Call Parameters**: Logs the parameters being sent to the API
- **API Response**: Logs the response from the backend
- **Error Handling**: Logs any errors that occur during the process

## Testing

### Test Cases

1. **Template Selection**
   - Select a WhatsApp template
   - Check console for "WhatsApp template selected" log
   - Verify template data is logged correctly

2. **Conversation Data**
   - Check console for "Fetching dynamic values for" log
   - Verify `conversationId` is not undefined
   - Verify `conversationData` structure is logged

3. **API Call**
   - Check console for "Making API call with" log
   - Verify parameters are correct
   - Check network tab for API call

4. **API Response**
   - Check console for "API response" log
   - Verify response structure
   - Check if values are populated correctly

### Expected Console Output

```
WhatsApp template selected: {name: "template-name", template_name: "Template Name", ...}
Fetching dynamic values for: {
  conversationId: "MSG-CONV-12345",
  templateName: "template-name",
  conversationData: {name: "MSG-CONV-12345", platform: "whatsapp", ...}
}
Making API call with: {
  conversation_id: "MSG-CONV-12345",
  template_name: "template-name"
}
API response: {
  success: true,
  message: "Values fetched from CRM Lead",
  values: ["John Doe", "Acme Corp", "john@acme.com", "+1234567890"],
  source_doctype: "CRM Lead",
  source_docname: "LEAD-001"
}
```

## Files Modified

### Frontend
- `apps/frappe_messenger/frontend/src/components/MessengerBox.vue`
  - Added `:conversation-data="conversationData"` prop to `CannedResponseSelectorModal`

- `apps/frappe_messenger/frontend/src/components/CannedResponseSelectorModal.vue`
  - Added `conversationData` prop definition
  - Added comprehensive debug logging
  - Enhanced error handling and logging

## Backward Compatibility

### Existing Features Preserved
- ✅ All existing WhatsApp template functionality maintained
- ✅ Manual field entry still works
- ✅ Template preview and editing unchanged
- ✅ Send functionality unchanged
- ✅ Canned responses functionality unchanged

### New Features Added
- ✅ Proper conversation data passing
- ✅ API call for dynamic values
- ✅ Debug logging for troubleshooting
- ✅ Enhanced error handling

## Troubleshooting

### If API Call Still Not Working

1. **Check Console Logs**
   - Look for "WhatsApp template selected" log
   - Check if `conversationId` is defined
   - Verify API call parameters

2. **Check Network Tab**
   - Look for `frappe_messenger.api.messenger.get_whatsapp_template_dynamic_values` call
   - Check request parameters
   - Check response status and data

3. **Check Backend Logs**
   - Look for error logs in Frappe
   - Check if the API function is being called
   - Verify conversation and template data

### Common Issues

1. **conversationId is undefined**
   - Check if `conversationData` prop is being passed correctly
   - Verify conversation data structure
   - Check if conversation has a `name` field

2. **API call not appearing in network tab**
   - Check if template selection is working
   - Verify `fetchDynamicValues` function is being called
   - Check for JavaScript errors in console

3. **API call failing**
   - Check backend error logs
   - Verify conversation exists in database
   - Check template configuration

## Conclusion

The fix ensures that the WhatsApp template dynamic values feature works correctly by:

1. **Proper Data Flow**: Conversation data is now properly passed through the component chain
2. **API Integration**: The API call is made with correct parameters
3. **Debug Support**: Comprehensive logging helps troubleshoot any issues
4. **Error Handling**: Graceful fallbacks when things go wrong

The feature should now work as expected, automatically populating template fields with values from linked doctypes when available.



