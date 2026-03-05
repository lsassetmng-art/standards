# ============================================================
# EVENT LOG STANDARD
# Civilization / ERP / PersonaOS
# ============================================================

Version: v1.0
Status: CANONICAL


# ============================================================
# 1. Logging Philosophy
# ============================================================

Logs must allow engineers to diagnose failures quickly.

Rules

- All critical logs must be structured
- JSON format required
- Event id must always be logged
- No silent failure


# ============================================================
# 2. Standard Log Structure
# ============================================================

All runtime logs must follow this structure.

{
  "stage": "",
  "event_id": "",
  "component": "",
  "result": "",
  "latency_ms": 0
}


Example

{
  "stage":"apply",
  "event_id":"1234",
  "component":"persona_apply",
  "result":"success",
  "latency_ms":18
}


# ============================================================
# 3. Required Fields
# ============================================================

stage
event_id
component
result


Optional

latency_ms
attempt
world
error


# ============================================================
# 4. Stage Definitions
# ============================================================

verify
dispatch
apply
retry
snapshot


Example

{
 "stage":"verify",
 "event_id":"abc",
 "result":"dead",
 "error":"invalid_signature"
}


# ============================================================
# 5. Result Types
# ============================================================

success
retry
dead


Rules

retry

temporary failure
system will retry


dead

terminal failure
event must not be retried


success

processing completed


# ============================================================
# 6. Failure Logging
# ============================================================

All failures must log error details.

Example

{
 "stage":"apply",
 "event_id":"xyz",
 "result":"retry",
 "error":"apply_timeout"
}


Example

{
 "stage":"verify",
 "event_id":"xyz",
 "result":"dead",
 "error":"invalid_signature"
}


# ============================================================
# 7. Dispatcher Logging
# ============================================================

Dispatcher must log batch processing.


Example

{
 "stage":"dispatch",
 "component":"dispatcher",
 "batch_size":25,
 "latency_ms":120
}


# ============================================================
# 8. Edge Logging
# ============================================================

Edge functions must log

- start
- verify
- apply
- finish


Example

{
 "stage":"start",
 "component":"persona_apply",
 "event_id":"123"
}


# ============================================================
# 9. Performance Logging
# ============================================================

All critical components must log latency.


Example

{
 "stage":"apply",
 "event_id":"abc",
 "latency_ms":12
}


# ============================================================
# END
# ============================================================

