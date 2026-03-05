# ============================================================
# CIVILIZATION DEVELOPMENT CONSTITUTION
# Civilization / ERP / PersonaOS
# ============================================================

Status: CANONICAL
Authority: Highest Development Rule
Owner: Boss
Prepared by: Zero

This document defines the supreme development rules
for all systems in the Civilization Architecture.

All projects must comply with this constitution.


# ============================================================
# 1. Core Architecture Principle
# ============================================================

Civilization Architecture follows this hierarchy.

Constitution
↓
Architecture
↓
Runtime
↓
Implementation

Reverse dependency is forbidden.

Structure > Features
Safety > Convenience
Explicit > Implicit
Fail Closed


# ============================================================
# 2. Workspace Structure
# ============================================================

All development directories must exist under:

~/


Major repositories

~/erp-system
~/persona-system


Applications

~/MoneySelfManager
~/PocketSecretary
~/CenterGravityPuzzle


ERP implementation modules

erp-<domain>

Example

erp-sales
erp-inventory
erp-accounting


# ============================================================
# 3. Development Environment
# ============================================================

CLI

Termux


Android Development

Android Studio
Gradle
Java / Kotlin


Backend

Supabase
PostgreSQL
Edge Functions


# ============================================================
# 4. Database Connection Rules
# ============================================================

Two database groups exist.


ERP Database

DATABASE_URL


Persona / Civilization Database

PERSONA_DATABASE_URL


Direct credentials are forbidden.


# ============================================================
# 5. SQL Execution Standard
# ============================================================

ERP SQL

psql "$DATABASE_URL" <<'SQL'
SQL


Persona SQL

psql "$PERSONA_DATABASE_URL" <<'SQL'
SQL


Interactive SQL execution is prohibited.


# ============================================================
# 6. Coding Standard
# ============================================================

Class Names

PascalCase


Methods

camelCase


Constants

UPPER_SNAKE_CASE


Variables

camelCase


SQL naming

snake_case


# ============================================================
# 7. Event Driven Architecture
# ============================================================

All state changes must occur through events.


Flow

World
→ Event
→ Verification
→ Apply Engine
→ State


Direct state mutation is forbidden.


# ============================================================
# 8. Event Structure
# ============================================================

All events require

event_id
event_type
event_version
schema_hash
signature
key_id


Event Types

WORLD_EVENT
DOMAIN_EVENT
INTERFACE_EVENT


# ============================================================
# 9. Logging Standard
# ============================================================

Logs must be structured JSON.


Example

{
 "stage":"apply",
 "event_id":"123",
 "result":"success",
 "latency_ms":20
}


# ============================================================
# 10. Error Handling
# ============================================================

Three result states exist.


SUCCESS

processing completed


RETRY

temporary failure


DEAD

terminal failure


Silent failure is forbidden.


# ============================================================
# 11. Security Model
# ============================================================

Security principle

Fail Closed


Event signatures

Ed25519


Verification order

verify_signature
→ validate_schema
→ apply_event


Invalid signature

Result = DEAD


# ============================================================
# 12. Internal Communication
# ============================================================

Internal calls must use

x-internal-token


Tokens must never be logged.


# ============================================================
# 13. Idempotency
# ============================================================

Events must not be applied twice.


Mechanism

event_id tracking
apply_run_log


# ============================================================
# 14. Forbidden Practices
# ============================================================

Forbidden operations


Direct database mutation

State modification bypassing events

Hardcoded credentials

Cross-layer mutation

Implicit trust of external input


# ============================================================
# 15. Canonical Documents
# ============================================================

All official specifications must exist as

CANONICAL documents.


Naming format

UPPER_SNAKE_CASE.md


Examples

ERP_BIBLE.md
CIVILIZATION_COMPLETE_BIBLE_FINAL.md
EVENT_STANDARD.md


# ============================================================
# 16. Authority
# ============================================================

This document is the highest authority
for development practices.

All lower rules must conform to this constitution.


# ============================================================
# END
# ============================================================

