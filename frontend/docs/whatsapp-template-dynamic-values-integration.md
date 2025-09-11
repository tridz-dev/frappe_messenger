# WhatsApp Template Dynamic Values Integration

## Overview

This feature automatically populates WhatsApp template dynamic fields with values from linked doctypes in Messenger conversations. When a WhatsApp template is selected, the system checks if the template is configured for a specific doctype and automatically fetches field values from the linked document.

## Features

### 1. **Automatic Value Population**
- When a WhatsApp template is selected, the system automatically attempts to populate dynamic fields
- Values are fetched from the doctype linked to the Messenger conversation
- Supports both direct field access and nested field access (e.g., `lead.lead_name`)

### 2. **Multi-Doctype Support**
- Supports any doctype that can be linked to Messenger conversations
- Common supported doctypes:
  - `CRM Lead`
  - `CRM Deal`
  - `Messenger Conversation` (conversation itself)
  - Any custom doctype with `reference_doctype` and `reference_name` fields

### 3. **Visual Feedback**
- Shows success indicator when values are auto-loaded
- Shows warning when no matching data is found
- Displays the source doctype for transparency

### 4. **Error Handling**
- Graceful fallback when dynamic values cannot be fetched
- Detailed error logging for debugging
- User-friendly error messages

## Technical Implementation

### Backend API

#### New Function: `get_whatsapp_template_dynamic_values`

**Location:** `apps/crm/crm/api/messenger.py`

**Parameters:**
- `conversation_id` (str): Messenger Conversation ID
- `template_name` (str): WhatsApp Template name

**Returns:**
```json
{
  "success": true/false,
  "message": "Status message",
  "values": ["value1", "value2", ...],
  "source_doctype": "CRM Lead",
  "source_docname": "LEAD-001"
}
```

**Process:**
1. Gets conversation details and available doctypes
2. Checks if template's `for_doctype` matches available doctypes
3. Parses `field_names` from template (comma-separated)
4. Fetches field values from the linked document
5. Handles nested fields (e.g., `lead.lead_name`)
6. Returns values in the same order as field names

### Frontend Integration

#### Updated Function: `handleWhatsAppTemplateSelect`

**Location:** `apps/crm/frontend/src/components/CannedResponseSelectorModal.vue`

**Changes:**
- Made function `async` to support API calls
- Added call to `fetchDynamicValues()` after template selection
- Maintains existing functionality while adding new features

#### New Function: `fetchDynamicValues`

**Process:**
1. Gets conversation ID from props
2. Calls backend API to fetch dynamic values
3. Populates field values if successful
4. Sets visual indicators for user feedback
5. Handles errors gracefully

### WhatsApp Template Configuration

Templates must be configured with:

1. **`for_doctype`**: The doctype to fetch values from
2. **`field_names`**: Comma-separated list of field names to fetch

**Example Configuration:**
- `for_doctype`: "CRM Lead"
- `field_names`: "lead_name,company_name,email,mobile_no"

**Nested Field Support:**
- `field_names`: "lead_name,company_name,lead.lead_name,deal.deal_name"

## Usage Examples

### Example 1: CRM Lead Template

**Template Configuration:**
- `for_doctype`: "CRM Lead"
- `field_names`: "lead_name,company_name,email,mobile_no"
- `template`: "Hello {{1}}, your company {{2}} has been contacted. Email: {{3}}, Phone: {{4}}"

**Result:**
- Field 1: Lead name from `lead_name` field
- Field 2: Company name from `company_name` field
- Field 3: Email from `email` field
- Field 4: Mobile from `mobile_no` field

### Example 2: CRM Deal Template

**Template Configuration:**
- `for_doctype`: "CRM Deal"
- `field_names`: "deal_name,deal_value,lead.lead_name,lead.email"
- `template`: "Deal {{1}} worth {{2}} for {{3}} ({{4}}) is ready for review"

**Result:**
- Field 1: Deal name from `deal_name` field
- Field 2: Deal value from `deal_value` field
- Field 3: Lead name from `lead.lead_name` (nested field)
- Field 4: Lead email from `lead.email` (nested field)

### Example 3: Messenger Conversation Template

**Template Configuration:**
- `for_doctype`: "Messenger Conversation"
- `field_names`: "sender_name,last_message,status"
- `template`: "Conversation with {{1}} - Last message: {{2}} - Status: {{3}}"

**Result:**
- Field 1: Sender name from conversation
- Field 2: Last message from conversation
- Field 3: Status from conversation

## Configuration Guide

### Step 1: Configure WhatsApp Template

1. Go to WhatsApp Templates doctype
2. Set `for_doctype` to the target doctype (e.g., "CRM Lead")
3. Set `field_names` to comma-separated field names (e.g., "lead_name,company_name,email")
4. Ensure template has corresponding `{{1}}`, `{{2}}`, etc. placeholders

### Step 2: Link Conversation to Doctype

1. In Messenger Conversation, set `reference_doctype` to the target doctype
2. Set `reference_name` to the specific document name
3. The system will automatically use this link for value fetching

### Step 3: Test the Integration

1. Open a Messenger conversation linked to the configured doctype
2. Select a WhatsApp template with dynamic fields
3. Verify that fields are auto-populated
4. Check the status indicator for confirmation

## Error Handling

### Common Scenarios

1. **No Linked Doctype**
   - Shows warning: "No matching data found for [doctype]"
   - User can manually enter values

2. **Field Not Found**
   - Logs error for debugging
   - Leaves field empty for manual entry

3. **API Error**
   - Logs error for debugging
   - Gracefully falls back to manual entry

4. **Template Not Configured**
   - No dynamic values attempted
   - Normal template behavior

## Benefits

### 1. **Improved Efficiency**
- Reduces manual data entry
- Faster template completion
- Less prone to errors

### 2. **Better User Experience**
- Automatic value population
- Visual feedback on data source
- Seamless integration with existing workflow

### 3. **Flexible Configuration**
- Supports any doctype
- Handles nested fields
- Easy to configure and maintain

### 4. **Robust Error Handling**
- Graceful fallbacks
- Detailed logging
- User-friendly messages

## Files Modified

### Backend
- `apps/crm/crm/api/messenger.py`
  - Added `get_whatsapp_template_dynamic_values()` function
  - Updated `get_whatsapp_templates()` to include `for_doctype` and `field_names`

### Frontend
- `apps/crm/frontend/src/components/CannedResponseSelectorModal.vue`
  - Updated `handleWhatsAppTemplateSelect()` to be async
  - Added `fetchDynamicValues()` function
  - Added visual indicators for dynamic values status
  - Added state variables for tracking dynamic values

## Testing

### Test Cases

1. **Template with Matching Doctype**
   - Configure template for "CRM Lead"
   - Link conversation to a Lead
   - Verify values are auto-populated

2. **Template with Non-Matching Doctype**
   - Configure template for "CRM Deal"
   - Link conversation to a Lead
   - Verify warning message is shown

3. **Template without Configuration**
   - Use template without `for_doctype` or `field_names`
   - Verify normal behavior (no dynamic values)

4. **Nested Field Access**
   - Configure template with nested fields (e.g., "lead.lead_name")
   - Verify nested values are fetched correctly

5. **Error Handling**
   - Test with invalid field names
   - Test with missing documents
   - Verify graceful error handling

## Future Enhancements

### Potential Improvements

1. **Field Mapping UI**
   - Visual interface for mapping template fields to doctype fields
   - Drag-and-drop field mapping

2. **Multiple Doctype Support**
   - Support for templates that can work with multiple doctypes
   - Automatic doctype detection

3. **Advanced Field Types**
   - Support for date formatting
   - Support for currency formatting
   - Support for custom field transformations

4. **Template Validation**
   - Validate field names against doctype schema
   - Show available fields for selection

## Conclusion

The WhatsApp Template Dynamic Values Integration provides a powerful way to automatically populate template fields with data from linked doctypes. This feature significantly improves the user experience by reducing manual data entry and ensuring data accuracy. The implementation is robust, flexible, and maintains backward compatibility with existing functionality.



