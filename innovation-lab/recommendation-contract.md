# Shared recommendation contract — draft

The dashboard is an exception-driven decision inbox, not a surveillance dashboard.

Each recommendation contains: id, agent, domain, title, rationale, source references, source freshness, priority, optional deadline, proposed action, expected effect, status, created_at, expires_at, revision and deduplication key.

Domains: training, finance, email, calendar, family, goals, projects, AI operations.

Lifecycle: pending → approved / deferred / rejected / expired. Approved actions separately track execution_pending → executed / failed. Approval binds to the exact revision. Revalidate source freshness and calendar conflicts before execution; use idempotency keys and record audit events. Never treat approval as successful execution.

Pilot: compare planned training with synced Garmin activities, allow sync latency, propose rescheduling or skipping based on recovery and calendar availability. Require explicit approval before calendar writes. Email pilot: read-only triage and draft recommendations; no automatic sending. Finance pilot: use verified budget inputs, flag missing data, no transactions.

Implementation sequence: local mock inbox; schema and validation tests; read-only source adapters; authenticated approval and execution service; pilot tests; isolated preview deployment; production review. No production changes in this branch.