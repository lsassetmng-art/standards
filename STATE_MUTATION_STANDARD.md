# ============================================================
# STATE MUTATION STANDARD
# Civilization / ERP / PersonaOS
# ============================================================

Version: v1.0
Status: CANONICAL


# ============================================================
# 1. Core Principle
# ============================================================

State must never be mutated directly.

All state mutation must occur through events.

Flow:

World
 → Event
 → Verification
 → Apply Engine
 → State Update


Direct mutation is forbidden.


# ============================================================
# 2. Allowed Mutation Path
# ============================================================

Only the apply engine may mutate state.

Example:

persona_apply_engine
business_apply_engine


World systems must emit events only.


Example:

life.meal.logged
sales.order.completed


# ============================================================
# 3. Forbidden Operations
# ============================================================

Direct SQL update.

Example:

UPDATE persona_state


Cross-domain mutation.

Example:

ERP directly updating persona tables.


Manual mutation bypassing event system.


# ============================================================
# 4. Mutation Engine
# ============================================================

Mutation must occur inside controlled engines.

Examples:

apply_event_engine
persona_state_apply
business_state_apply


Responsibilities:

- validate event
- apply mutation
- log execution
- maintain idempotency


# ============================================================
# 5. Idempotency
# ============================================================

Mutation must be idempotent.

Example:

event_id must not be applied twice.


Mechanism:

growth_events table
apply_run_log table


# ============================================================
# 6. Audit Trail
# ============================================================

Every mutation must leave an audit trail.

Required logs:

event_id
stage
result
timestamp


Example:

{
 "stage":"apply",
 "event_id":"123",
 "result":"success"
}


# ============================================================
# 7. Recovery
# ============================================================

If mutation fails:

Result must be:

RETRY
or
DEAD


Retry must not break idempotency.


# ============================================================
# 8. Architecture Enforcement
# ============================================================

State mutation must be restricted to:

Apply Engines

Forbidden:

UI layer mutation
World mutation
Direct DB scripts


# ============================================================
# END
# ============================================================

