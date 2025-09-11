# Messenger Migration: CRM → Frappe Messenger

## Overview
This document describes the migration of the Messenger feature from the CRM app to the standalone Frappe Messenger app. The goal is to decouple Messenger from CRM, making it accessible at `/messenger` and independent of CRM-specific features.

## What Was Migrated
- **Frontend:**
  - Messenger pages: `Messenger.vue`, `MessengerList.vue`, `MessengerDetail.vue`, `MessengerLayout.vue`, `MessengerPlaceholder.vue`
  - Messenger components: `MessengerArea.vue`, `MessengerBox.vue`, `MessageStatusIcon.vue`, `TicketTextEditor.vue`, `CannedResponseSelectorModal.vue`, `UserAvatar.vue`, `MultipleAvatar.vue`, and all icons/assets used by Messenger
  - Only composables, stores, and utils referenced by Messenger
  - Styles and theme files as needed
  - All Messenger-related public assets
- **Backend:**
  - `messenger.py` API file (moved to `frappe_messenger/api/`)
  - No changes to DocTypes (already present in Frappe Messenger)

## What Was Excluded
- Sidebar and sidebar-related components/layouts
- CRM-specific features (Leads, Deals, Tasks, Contacts, Organizations, etc.)
- Any code, store, or utility not referenced by Messenger

## Usage Instructions
- Access the Messenger UI at `/messenger`
- All Messenger features are now independent of CRM
- API endpoints are served from `frappe_messenger.api.messenger`

## Notes
- All future Messenger development should be done in the Frappe Messenger app
- For any issues or missing features, refer to this document and the README 