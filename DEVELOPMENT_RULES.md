# ============================================================
# DEVELOPMENT RULES
# Coding + Directory Standard
# ============================================================

Version: v1.1
Status: CANONICAL
Owner: Boss

# ============================================================
# 1. Workspace Root
# ============================================================

All development repositories must be placed directly under:

~/


# ============================================================
# 2. ERP Structure
# ============================================================

ERP Design Repository

~/erp-system

Contains:

- ERP Bible
- architecture documents
- ER diagrams
- state machines
- permission models


ERP Implementation Modules

erp-<domain>

Examples:

erp-sales
erp-purchase
erp-inventory
erp-shipping

erp-accounting
erp-billing

erp-hr
erp-asset

erp-audit
erp-governance

erp-foundation
erp-android-runtime


Rules:

Each ERP module is an independent repository.

Java / XML implementation exists only inside erp-* modules.


# ============================================================
# 3. PersonaOS
# ============================================================

PersonaOS repository:

~/persona-system

Contains:

- persona runtime
- persona_state
- event processing
- snapshot engine


# ============================================================
# 4. Applications
# ============================================================

Applications are stored directly under the home directory.

Examples:

MoneySelfManager
PocketSecretary
CenterGravityPuzzle


# ============================================================
# 5. Assets
# ============================================================

Assets directory:

~/assets


# ============================================================
# 6. Temporary Files
# ============================================================

Temporary files must be placed in:

~/tmp


# ============================================================
# 7. Backup
# ============================================================

Backup directory:

~/backup


# ============================================================
# 8. Coding Rules
# ============================================================

Java / Kotlin


Class Name

PascalCase

Example

InventoryService
EventDispatcher


Method Name

camelCase

Example

applyEvent()
verifySignature()


Constants

UPPER_SNAKE_CASE

Example

MAX_RETRY
EVENT_VERSION


Variables

camelCase


# ============================================================
# 9. SQL Naming Rules
# ============================================================

Tables

snake_case

Example

persona_state
event_outbox


Columns

snake_case

Example

event_id
created_at


Functions

verb_object

Example

claim_event_batch
mark_event_done


# ============================================================
# 10. Database Connection
# ============================================================

ERP Database

DATABASE_URL


Persona / Civilization Database

PERSONA_DATABASE_URL


Direct DB credentials must not be used.


# ============================================================
# END
# ============================================================

