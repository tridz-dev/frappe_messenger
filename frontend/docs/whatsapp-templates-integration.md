# WhatsApp Templates Integration in CRM Messenger

## Overview

This document describes the integration of WhatsApp Templates into the CRM Messenger's Canned Response feature. The implementation allows users to access both Canned Responses and WhatsApp Templates when messaging on WhatsApp platform, while maintaining the existing functionality for other platforms.

## Features Added

### 1. Tabbed Interface for WhatsApp Platform
- When the conversation platform is WhatsApp, the Canned Response modal displays two tabs:
  - **Canned Responses**: Existing canned responses functionality
  - **WhatsApp Templates**: New WhatsApp templates from the `WhatsApp Templates` doctype
- For non-WhatsApp platforms, the modal displays only Canned Responses (existing behavior)

### 2. WhatsApp Templates Integration
- Fetches approved WhatsApp templates from the `WhatsApp Templates` doctype
- Displays template label as the title and template content in the preview
- Stores the actual template name for future use
- Supports search functionality within WhatsApp templates

### 3. Dynamic Modal Behavior
- Modal title changes based on platform: "Templates & Responses" for WhatsApp, "Canned Responses" for others
- Search placeholder updates based on the active tab
- Automatic tab switching and focus management

## Technical Implementation

### Backend Changes

#### File: `apps/crm/crm/api/messenger.py`

**New API Endpoint:**
```python
@frappe.whitelist()
def get_whatsapp_templates():
    """Get WhatsApp templates for the canned response modal."""
    try:
        templates = frappe.get_all(
            "WhatsApp Templates",
            fields=["name", "template_name", "template", "actual_name"],
            filters={"status": "Approved"},  # Only get approved templates
            order_by="template_name asc"
        )
        
        return templates
    except Exception as e:
        frappe.log_error("Get WhatsApp Templates Error", str(e))
        return []
```

### Frontend Changes

#### File: `apps/crm/frontend/src/components/CannedResponseSelectorModal.vue`

**Key Changes:**
1. **New Props:**
   - Added `platform` prop to detect WhatsApp conversations

2. **Tab System:**
   - Added tab navigation for WhatsApp platform
   - Separate content areas for Canned Responses and WhatsApp Templates

3. **Resource Management:**
   - Added `whatsappTemplates` resource to fetch WhatsApp templates
   - Conditional loading based on platform

4. **Template Handling:**
   - Separate handlers for canned responses and WhatsApp templates
   - WhatsApp templates include `template_name` and `actual_name` for future use

#### File: `apps/crm/frontend/src/components/MessengerBox.vue`

**Key Changes:**
1. **New Props:**
   - Added `conversationData` prop to receive full conversation object

2. **Platform Passing:**
   - Passes conversation platform to the CannedResponseSelectorModal

#### File: `apps/crm/frontend/src/pages/MessengerDetail.vue`

**Key Changes:**
1. **Data Flow:**
   - Passes `currentConversation` as `conversationData` to MessengerBox
   - Enables platform detection in the modal

## Usage

### For WhatsApp Conversations
1. Click the canned response button in the message input area
2. The modal opens with two tabs: "Canned Responses" and "WhatsApp Templates"
3. Switch between tabs to access different template types
4. Search within the active tab
5. Click on any template to insert it into the message

### For Other Platforms
1. Click the canned response button in the message input area
2. The modal opens with only "Canned Responses" (existing behavior)
3. Search and select canned responses as before

## Data Structure

### WhatsApp Template Object
```javascript
{
  name: "template-doc-name",
  template_name: "Template Label", // Display title
  template: "Template content with variables", // Display content
  actual_name: "actual_template_name" // For future use
}
```

### Canned Response Object (unchanged)
```javascript
{
  name: "canned-response-doc-name",
  title: "Response Title",
  message: "Response content"
}
```

## Future Enhancements

The implementation stores the `actual_name` (template name) from WhatsApp templates, which can be used for:
- Template variable replacement
- Template validation
- Advanced template processing
- Integration with WhatsApp Business API

## Backward Compatibility

- All existing functionality remains unchanged
- Non-WhatsApp platforms continue to work exactly as before
- No breaking changes to existing APIs or components
- Cached resources ensure optimal performance

## Error Handling

- Graceful fallback if WhatsApp Templates doctype doesn't exist
- Error logging for debugging template fetching issues
- Empty state handling for both template types
- Search functionality works independently for each tab

## Testing

The implementation has been tested to ensure:
- Existing canned response functionality works unchanged
- WhatsApp template integration works correctly
- Platform detection works properly
- Tab switching and search work as expected
- No performance impact on existing features
