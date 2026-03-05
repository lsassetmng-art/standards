# ============================================================
# EVENT NAMING STANDARD
# Civilization / ERP / PersonaOS
# ============================================================

Version: v1.0
Status: CANONICAL


# ============================================================
# 1. Event Philosophy
# ============================================================

All systems communicate through events.

Worlds do not mutate Persona state directly.

Worlds emit events.
Persona validates and applies.


Event Types:

WORLD_EVENT
DOMAIN_EVENT
INTERFACE_EVENT


# ============================================================
# 2. Naming Format
# ============================================================

Event name format:

<source>.<domain>.<action>


Examples:

life.meal.logged
business.sale.completed
inventory.stock.updated
persona.growth.triggered


# ============================================================
# 3. WORLD_EVENT
# ============================================================

Produced by world systems.

Examples:

life.exercise.logged
life.sleep.recorded
life.meal.logged

streaming.stream.started
game.level.completed


Rule:

WORLD_EVENT cannot mutate persona_state directly.


# ============================================================
# 4. DOMAIN_EVENT
# ============================================================

Produced by ERP domains.

Examples:

sales.order.created
sales.order.completed

purchase.order.created

inventory.stock.updated

accounting.transaction.posted


Rule:

DOMAIN_EVENT represents business domain state change.


# ============================================================
# 5. INTERFACE_EVENT
# ============================================================

Used for cross-system communication.

Examples:

erp.sale.completed

erp.invoice.issued

persona.reward.granted


Rule:

INTERFACE_EVENT bridges domains and PersonaOS.


# ============================================================
# 6. Event Structure
# ============================================================

Every event must contain:

event_id
event_type
event_version
schema_hash
signature


# ============================================================
# 7. Event Versioning
# ============================================================

Version format:

v<major>


Example:

v1
v2


Rules:

Major change required if schema changes.


# ============================================================
# 8. Event Registry
# ============================================================

All events must be registered.

Registry fields:

event_type
event_version
schema_hash
severity


# ============================================================
# 9. Forbidden Patterns
# ============================================================

Direct state mutation.

Example:

persona_state update without event.


Cross-layer mutation.

Example:

ERP directly updating persona tables.


Silent event modification.


# ============================================================
# END
# ============================================================

