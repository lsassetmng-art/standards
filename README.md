# ============================================================
# DEVELOPMENT STANDARDS
# Civilization / ERP / PersonaOS
# ============================================================

Purpose

This directory contains the shared development standards
for all projects in the Civilization ecosystem.

These rules apply to:

- ERP
- PersonaOS
- Applications
- Edge Functions
- Infrastructure scripts


# ============================================================
# Structure
# ============================================================

CIVILIZATION_DEVELOPMENT_CONSTITUTION.md

Highest authority development rule.

Defines the core architecture and development philosophy.


DEVELOPMENT_RULES.md

General coding and project structure rules.


TERMUX_SCRIPT_STANDARD.md

Rules for all scripts executed in Termux.


COMMENT_AND_LOG_STANDARD.md

Comment structure and logging format.


EVENT_LOG_STANDARD.md

Runtime logging format for events.


EVENT_NAMING_STANDARD.md

Event naming conventions across systems.


ERROR_CODE_STANDARD.md

Standardized error code system.


SECURITY_STANDARD.md

Security principles and signature verification rules.


STATE_MUTATION_STANDARD.md

Defines that all state mutations must occur via events.


# ============================================================
# Design Philosophy
# ============================================================

Architecture hierarchy

Constitution
↓
Standards
↓
Architecture
↓
Runtime
↓
Implementation


Rules

Structure > Features
Safety > Convenience
Explicit > Implicit
Fail Closed
Event Driven


# ============================================================
# Scope
# ============================================================

These standards apply to all repositories:

erp-system
persona-system
erp-* modules
applications


# ============================================================
# Authority
# ============================================================

This directory defines the shared development rules
for the Civilization platform.

All projects must comply with these standards.

# ============================================================
# END
# ============================================================

