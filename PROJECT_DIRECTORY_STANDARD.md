# ============================================================
# PROJECT DIRECTORY STANDARD
# Workspace Folder Rules
# ============================================================

Version: v1.0
Status: CANONICAL
Owner: Boss

# ============================================================
# 1. Workspace Root
# ============================================================

All development folders must exist under the home directory.

Root:

~/


# ============================================================
# 2. ERP Structure
# ============================================================

ERP is divided into:

1) Design Repository
2) Implementation Modules


------------------------------------------------------------
ERP Design Repository
------------------------------------------------------------

~/erp-system

Purpose:

- ERP design documents
- ERP Bible
- ER diagrams
- state machines
- permission models
- architecture documents

This repository contains **design only**.

No Java or Android implementation is stored here.


------------------------------------------------------------
ERP Implementation Modules
------------------------------------------------------------

Implementation modules must follow this naming rule:

erp-<module-name>


Examples:

~/erp-sales
~/erp-purchase
~/erp-inventory
~/erp-shipping

~/erp-accounting
~/erp-billing

~/erp-hr
~/erp-asset

~/erp-audit
~/erp-governance

~/erp-foundation
~/erp-android-runtime


Rules:

- Java source code allowed
- Android XML allowed
- Each module is an independent repository
- Module name must begin with "erp-"


# ============================================================
# 3. PersonaOS
# ============================================================

PersonaOS repository:

~/persona-system


Purpose:

- Persona runtime
- persona_state
- event processing
- snapshot system
- persona visual logic


# ============================================================
# 4. Applications
# ============================================================

Applications are stored directly under the home directory.

Examples:

~/MoneySelfManager
~/PocketSecretary
~/CenterGravityPuzzle


Rules:

Application repository name = application name.


# ============================================================
# 5. Assets
# ============================================================

Assets directory:

~/assets

Example:

~/assets/asset-character


# ============================================================
# 6. Temporary Files
# ============================================================

Temporary files must be stored in:

~/tmp


# ============================================================
# 7. Backup
# ============================================================

Backup directory:

~/backup


# ============================================================
# 8. Naming Rules
# ============================================================

ERP modules:

erp-<domain>

Examples:

erp-sales
erp-inventory
erp-accounting


Applications:

<ApplicationName>

Examples:

MoneySelfManager
PocketSecretary


System repositories:

persona-system
erp-system


# ============================================================
# END
# ============================================================

