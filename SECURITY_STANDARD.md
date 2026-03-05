# ============================================================
# SECURITY STANDARD
# Civilization / ERP / PersonaOS
# ============================================================

Version: v1.0
Status: CANONICAL


# ============================================================
# 1. Security Philosophy
# ============================================================

Security model follows Fail-Closed principle.

Rules:

- Reject invalid input
- Never auto-correct security errors
- No implicit trust


If verification fails:

event must not be applied.


# ============================================================
# 2. Event Signature
# ============================================================

All events must be signed.

Algorithm:

Ed25519


Required fields:

event_id
event_type
event_version
schema_hash
signature
key_id


Verification must occur BEFORE event apply.


# ============================================================
# 3. Signature Validation Flow
# ============================================================

Standard order:

verify_signature
→ validate_schema
→ apply_event


If signature verification fails:

Result: DEAD


# ============================================================
# 4. Internal Token
# ============================================================

Internal service calls must use internal token.

Example header:

x-internal-token


Rules:

- Must not be logged
- Must not be returned in API responses
- Must be verified before execution


# ============================================================
# 5. Database Access
# ============================================================

Database access must use environment variables.


ERP database

DATABASE_URL


Persona / Civilization database

PERSONA_DATABASE_URL


Direct credentials in code are forbidden.


# ============================================================
# 6. Edge Function Security
# ============================================================

Edge functions must validate:

- request method
- token
- event schema


Reject requests that fail validation.


# ============================================================
# 7. Logging Restrictions
# ============================================================

Logs must never contain:

passwords
tokens
private keys


Allowed:

event_id
stage
result
error_code


# ============================================================
# 8. Key Rotation
# ============================================================

Signing keys must support rotation.

Required fields:

key_id
public_key
created_at
status


Inactive keys must not be used for verification.


# ============================================================
# 9. Access Principle
# ============================================================

Use least privilege principle.

Components must only access:

- required schemas
- required tables


Cross-domain direct access is prohibited.


# ============================================================
# 10. Forbidden Practices
# ============================================================

Forbidden:

Hardcoded secrets

Direct database mutation bypassing events

Cross-layer mutation

Implicit trust of external input


# ============================================================
# END
# ============================================================

