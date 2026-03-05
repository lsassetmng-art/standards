# ============================================================
# COMMENT AND LOG STANDARD
# Java + Edge
# ============================================================

Version: v1.0
Status: CANONICAL


# ============================================================
# 1. Comment Structure
# ============================================================

All major modules must start with a header comment.


Example

// ==========================================================
// Persona State Apply
// Purpose:
// Applies validated event to persona_state
//
// Safety:
// Fail-closed
// Idempotent
//
// ==========================================================


# ============================================================
# 2. Function Comments
# ============================================================

Explain:

Purpose
Inputs
Outputs
Failure behaviour


Example

// Apply event to persona
// Input: event payload
// Output: updated persona state
// Failure: returns 500


# ============================================================
# 3. Log Format
# ============================================================

Logs must be structured JSON.


Example

{
 "stage":"apply",
 "event_id":"xxx",
 "result":"success",
 "latency_ms":25
}


# ============================================================
# 4. Required Log Fields
# ============================================================

stage
event_id
result
latency_ms


Optional

error
attempt
world


# ============================================================
# 5. Failure Logging
# ============================================================

All failures must log:

error_type
error_message
event_id


Example

{
 "stage":"verify",
 "event_id":"abc",
 "result":"dead",
 "error":"invalid_signature"
}


# ============================================================
# END
# ============================================================

