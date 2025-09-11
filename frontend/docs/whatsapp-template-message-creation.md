# WhatsApp Template Message Creation Implementation

## Overview

This document describes the implementation of WhatsApp template message creation functionality in the CRM Messenger system. The feature allows users to send WhatsApp template messages directly from the messenger interface, creating proper `Messenger Message` records with template-specific fields.

## Feature Description

### Current Behavior (Canned Responses)
- When a canned response is selected, the message content is copied to the message input field
- User can edit the message before sending
- Message is sent as a regular text message

### New Behavior (WhatsApp Templates)
- When a WhatsApp template is selected and "Send Template Message" is clicked, a `Messenger Message` record is created directly
- The message includes template-specific fields: `use_template`, `template`, and `template_parameters`
- Template parameters are stored as a JSON array in the correct order
- The processed message content (with dynamic fields replaced) is stored in the `message` field

## Technical Implementation

### 1. **CannedResponseSelectorModal.vue Changes**

#### A. New Event Emission
**File:** `apps/crm/frontend/src/components/CannedResponseSelectorModal.vue`

**Changes:**
- Added new emit event: `apply-template`
- Modified `sendTemplateMessage()` function to emit template-specific data

```javascript
// New emit definition
const emit = defineEmits(['apply', 'apply-template'])

// Updated sendTemplateMessage function
function sendTemplateMessage() {
  // ... validation logic ...
  
  // Create template parameters array in the correct order
  const templateParameters = fieldValues.value.map(value => value || '')
  
  // Emit template-specific event with all required data
  emit('apply-template', {
    message: cleanMessage,
    template_name: selectedTemplate.value.actual_name || selectedTemplate.value.name,
    template_parameters: templateParameters,
    use_template: true,
    title: selectedTemplate.value.template_name || 'Unnamed Template'
  })
  
  // ... reset state ...
}
```

#### B. Template Parameters Format
The `template_parameters` field is formatted as a JSON array:
```javascript
// Example: ["John Doe", "Acme Corp", "john@acme.com", "+1234567890"]
const templateParameters = fieldValues.value.map(value => value || '')
```

### 2. **MessengerBox.vue Changes**

#### A. New Event Handler
**File:** `apps/crm/frontend/src/components/MessengerBox.vue`

**Changes:**
- Added `@apply-template` event listener to `CannedResponseSelectorModal`
- Created `handleTemplateMessageSelect()` function to handle template messages

```html
<!-- Updated component usage -->
<CannedResponseSelectorModal
  v-model="showCannedResponseModal"
  :platform="conversationData?.platform"
  :conversation-data="conversationData"
  @apply="handleCannedResponseSelect"
  @apply-template="handleTemplateMessageSelect"
/>
```

```javascript
// New handler function
function handleTemplateMessageSelect(templateData) {
  // For WhatsApp templates, we need to create a Messenger Message directly
  // instead of just copying to the message box
  emit('send', {
    conversation: props.conversation,
    message: templateData.message,
    content_type: 'text',
    attach: '',
    reply_to: reply.value?.name || '',
    // WhatsApp template specific fields
    use_template: templateData.use_template,
    template: templateData.template_name,
    template_parameters: JSON.stringify(templateData.template_parameters)
  })
  
  // Reset states
  reply.value = {}
  showCannedResponseModal.value = false
}
```

### 3. **MessengerDetail.vue Changes**

#### A. Enhanced Message Creation
**File:** `apps/crm/frontend/src/pages/MessengerDetail.vue`

**Changes:**
- Updated `handleSendMessage()` function to include WhatsApp template fields
- Added support for `use_template`, `template`, and `template_parameters` fields

```javascript
const newMessage = {
  doctype: 'Messenger Message',
  message: messageData.message,
  conversation: messageData.conversation,
  message_direction: 'Outgoing',
  recipient_id: conv.sender_id,
  timestamp: serverTime || timestamp,
  content_type: messageData.content_type || 'text',
  attach: messageData.attach || '',
  reply_to: messageData.reply_to || '',
  status: 'Sent',
  // WhatsApp template specific fields
  use_template: messageData.use_template || 0,
  template: messageData.template || '',
  template_parameters: messageData.template_parameters || ''
}
```

## Data Flow

### 1. **Template Selection Flow**
```
User selects WhatsApp template
    ↓
CannedResponseSelectorModal.handleWhatsAppTemplateSelect()
    ↓
Template edit page opens with dynamic fields
    ↓
User fills fields and clicks "Send Template Message"
    ↓
CannedResponseSelectorModal.sendTemplateMessage()
    ↓
Emits 'apply-template' event with template data
```

### 2. **Message Creation Flow**
```
MessengerBox.handleTemplateMessageSelect() receives template data
    ↓
Emits 'send' event with enhanced message data
    ↓
MessengerDetail.handleSendMessageWithServerTime()
    ↓
MessengerDetail.handleSendMessage() creates newMessage object
    ↓
sendMessageResource.submit() creates Messenger Message record
```

### 3. **Database Record Structure**
```javascript
{
  doctype: 'Messenger Message',
  message: 'Hello John Doe, welcome to Acme Corp!',
  conversation: 'MSG-CONV-12345',
  message_direction: 'Outgoing',
  recipient_id: 'user123',
  timestamp: '2024-01-15 10:30:00',
  content_type: 'text',
  attach: '',
  reply_to: '',
  status: 'Sent',
  use_template: 1,                    // NEW: Indicates this is a template message
  template: 'welcome_template',       // NEW: Template name
  template_parameters: '["John Doe", "Acme Corp", "john@acme.com", "+1234567890"]'  // NEW: JSON array of parameters
}
```

## Template Parameters Format

### Structure
The `template_parameters` field stores a JSON string containing an array of parameter values in the order they appear in the template.

### Example
```javascript
// Template: "Hello {{1}}, welcome to {{2}}! Your email is {{3}} and phone is {{4}}."
// Field values: ["John Doe", "Acme Corp", "john@acme.com", "+1234567890"]
// Result: '["John Doe", "Acme Corp", "john@acme.com", "+1234567890"]'
```

### Implementation
```javascript
// In CannedResponseSelectorModal.vue
const templateParameters = fieldValues.value.map(value => value || '')

// In MessengerBox.vue
template_parameters: JSON.stringify(templateData.template_parameters)
```

## Backward Compatibility

### Existing Features Preserved
- ✅ **Canned Responses**: Continue to work exactly as before
- ✅ **Regular Messages**: No changes to normal message sending
- ✅ **File Attachments**: Unaffected by template changes
- ✅ **Reply Functionality**: Works with both canned responses and templates
- ✅ **Message History**: All existing messages remain unchanged

### New Features Added
- ✅ **WhatsApp Template Messages**: New message type with template fields
- ✅ **Direct Message Creation**: Templates create messages directly without user editing
- ✅ **Template Parameter Storage**: Dynamic field values stored in correct order
- ✅ **Template Metadata**: Template name and usage flag stored

## Error Handling

### Validation
- **Dynamic Fields**: All required dynamic fields must be filled before sending
- **Template Selection**: Template must be valid and approved
- **Parameter Order**: Parameters are stored in the exact order of dynamic fields

### Fallbacks
- **Empty Parameters**: Empty strings are used for unfilled fields
- **Missing Template**: Falls back to regular message if template data is missing
- **API Errors**: Standard error handling for message creation failures

## Testing Scenarios

### 1. **Canned Response Flow (Unchanged)**
1. Select a canned response
2. Message appears in input field
3. User can edit and send
4. Regular message is created

### 2. **WhatsApp Template Flow (New)**
1. Select a WhatsApp template
2. Template edit page opens
3. Fill dynamic fields (if any)
4. Click "Send Template Message"
5. Message is created directly with template fields

### 3. **Template with Dynamic Fields**
1. Select template with `{{1}}`, `{{2}}`, `{{3}}`
2. Fill fields: "John", "Acme Corp", "john@acme.com"
3. Send template message
4. Verify `template_parameters` contains `["John", "Acme Corp", "john@acme.com"]`

### 4. **Template without Dynamic Fields**
1. Select template without dynamic fields
2. Click "Send Template Message"
3. Verify `template_parameters` contains `[]`

## Database Schema Impact

### Messenger Message Fields Used
- `use_template` (Check): Set to 1 for template messages
- `template` (Link): References WhatsApp Templates doctype
- `template_parameters` (Small Text): JSON array of parameter values
- `message` (Text): Processed message with dynamic fields replaced

### No Schema Changes Required
All fields already exist in the `messenger_message.json` schema, so no database migrations are needed.

## Files Modified

### Frontend Components
1. **`apps/crm/frontend/src/components/CannedResponseSelectorModal.vue`**
   - Added `apply-template` emit event
   - Modified `sendTemplateMessage()` function
   - Enhanced template data structure

2. **`apps/crm/frontend/src/components/MessengerBox.vue`**
   - Added `@apply-template` event listener
   - Created `handleTemplateMessageSelect()` function
   - Enhanced message data structure

3. **`apps/crm/frontend/src/pages/MessengerDetail.vue`**
   - Updated `handleSendMessage()` function
   - Added template field support to message creation

### No Backend Changes Required
The implementation uses existing Frappe framework capabilities and the existing `Messenger Message` doctype schema.

## Performance Considerations

### Optimizations
- **Direct Message Creation**: Templates bypass the input field, reducing UI interactions
- **Efficient Data Structure**: Template parameters stored as compact JSON
- **Minimal API Calls**: Single message creation call per template send

### Memory Usage
- **Template Data**: Minimal memory footprint for template parameters
- **Event Handling**: Efficient event emission and handling
- **State Management**: Proper cleanup of template state after sending

## Security Considerations

### Data Validation
- **Template Parameters**: JSON string validation
- **Template Names**: Validated against existing templates
- **User Permissions**: Uses existing message creation permissions

### Input Sanitization
- **Dynamic Fields**: User input is properly sanitized
- **Template Content**: Template content is processed safely
- **JSON Encoding**: Proper JSON encoding/decoding for parameters

## Future Enhancements

### Potential Improvements
1. **Template Preview**: Show template preview before sending
2. **Parameter Validation**: Validate parameter types and formats
3. **Template History**: Track template usage statistics
4. **Bulk Template Sending**: Send templates to multiple conversations
5. **Template Scheduling**: Schedule template messages for later sending

### API Extensions
1. **Template Analytics**: Track template performance
2. **Parameter Suggestions**: Suggest parameter values based on conversation context
3. **Template Versioning**: Support for template updates and versioning

## Conclusion

The WhatsApp template message creation feature successfully integrates with the existing CRM Messenger system while maintaining full backward compatibility. The implementation provides a seamless user experience for sending template messages while properly storing all necessary metadata in the database.

### Key Benefits
- **User Experience**: Streamlined template sending process
- **Data Integrity**: Proper storage of template metadata and parameters
- **Backward Compatibility**: No impact on existing functionality
- **Extensibility**: Foundation for future template-related features
- **Performance**: Efficient message creation and data storage

The feature is now ready for production use and provides a solid foundation for future WhatsApp template enhancements.


