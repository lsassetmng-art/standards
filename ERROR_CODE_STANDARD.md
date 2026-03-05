# ============================================================
# ERROR CODE STANDARD
# Civilization / ERP / PersonaOS
# ============================================================

Version: v1.0
Status: CANONICAL


# ============================================================
# 1. Philosophy
# ============================================================

All runtime failures must use standardized error codes.

Purpose:

- fast diagnosis
- consistent logging
- automated monitoring


Error codes must appear in:

logs
metrics
alerts


# ============================================================
# 2. Error Code Format
# ============================================================

Format:

<category>-<number>


Example:

VERIFY-001
APPLY-002
DISPATCH-003


# ============================================================
# 3. Categories
# ============================================================

VERIFY
APPLY
DISPATCH
DATABASE
NETWORK
SYSTEM


# ============================================================
# 4. VERIFY Errors
# ============================================================

VERIFY-001

invalid_signature

Result:

DEAD


VERIFY-002

schema_mismatch

Result:

DEAD


VERIFY-003

unknown_event_type

Result:

DEAD


# ============================================================
# 5. APPLY Errors
# ============================================================

APPLY-001

apply_500

Result:

RETRY


APPLY-002

apply_timeout

Result:

RETRY


APPLY-003

invalid_internal_token

Result:

RETRY or DEAD


# ============================================================
# 6. DISPATCH Errors
# ============================================================

DISPATCH-001

claim_rpc_failed


DISPATCH-002

mark_retry_failed


DISPATCH-003

dispatcher_crash


# ============================================================
# 7. DATABASE Errors
# ============================================================

DB-001

connection_failed


DB-002

deadlock_detected


DB-003

transaction_timeout


# ============================================================
# 8. NETWORK Errors
# ============================================================

NET-001

http_timeout


NET-002

dns_failure


NET-003

connection_reset


# ============================================================
# 9. Logging Example
# ============================================================

Example

{
 "stage":"verify",
 "event_id":"123",
 "error_code":"VERIFY-001",
 "error":"invalid_signature",
 "result":"dead"
}


Example

{
 "stage":"apply",
 "event_id":"123",
 "error_code":"APPLY-002",
 "error":"apply_timeout",
 "result":"retry"
}


# ============================================================
# 10. Rules
# ============================================================

Every failure log must include:

error_code
error_message


Silent failure is forbidden.


# ============================================================
# END
# ============================================================

