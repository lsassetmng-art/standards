# ============================================================
# TERMUX SCRIPT STANDARD
# ============================================================

Version: v1.0
Status: CANONICAL


# ============================================================
# 1. Script Format
# ============================================================

All scripts must be copy-paste executable.

Example format:

psql "$DATABASE_URL" <<'SQL'
SQL


# ============================================================
# 2. Directory Rules
# ============================================================

Do NOT use /tmp in Termux.

Use:

$HOME/tmp


# ============================================================
# 3. Error Handling
# ============================================================

Scripts must fail immediately on error.

Recommended:

set -e


# ============================================================
# 4. Environment Variables
# ============================================================

Use only predefined variables:

DATABASE_URL
PERSONA_DATABASE_URL


Do NOT export new DB credentials inside scripts.


# ============================================================
# 5. Logging
# ============================================================

Scripts must print execution status.

Example

echo "Starting migration..."
echo "Migration complete."


# ============================================================
# END
# ============================================================

