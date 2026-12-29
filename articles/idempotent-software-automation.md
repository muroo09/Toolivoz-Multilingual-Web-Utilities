# Reliable software automation: idempotent jobs, retries and durable state

**Murat Sönmez · Software architecture and automation · 29 December 2026**

A client submits a document-conversion job. The network drops just after the service saves the job but before its response reaches the client. The client retries. Should the service create a second conversion?

This ordinary scenario captures a central challenge in custom software and automation: the caller may not know whether its first attempt succeeded. Reliable systems need explicit semantics for repeated requests, durable job state and evidence that the planned behavior survives failures.

*Türkçe özet:* Otomasyon işlemlerinde tekrar denemelerinin aynı işi çoğaltmaması için kimlik anahtarı, içerik parmak izi, işlemsel kayıt ve ayrı işçi durumları kullanılabilir.

## 1. Give a logical job its own identity

A transport request, a logical job and an individual processing attempt are different objects.

| Object | Identifier | Lifetime |
| --- | --- | --- |
| Client request | Request/trace ID | One HTTP attempt |
| Logical job | Tenant-scoped idempotency key and job ID | Across retry attempts |
| Worker attempt | Attempt ID or lease token | One processing attempt |
| Output | Artifact identifier | According to retention policy |

Have the authenticated caller generate an idempotency key for one intended operation. The service should not reuse a key across unrelated operations. Scope the key to the authorized tenant and compare the request parameters. If the same key arrives with different parameters, reject the mismatch rather than silently returning an unrelated result.

The API should document its retention window. If the record is removed after a time limit, later retries may create a new job; that is a contract choice, not a permanent guarantee of deduplication.

## 2. Make job acceptance a database transaction

A naive approach checks whether a key exists, then performs an independent insert. Two concurrent requests can both observe “missing” before either inserts. A unique database constraint and transactional write avoid relying on timing.

The following example uses SQLite, a single local database, and a small validated JSON payload containing a string `input_ref` and a string `format`. It deliberately limits the API to this schema so the fingerprint has clear meaning. A real service should include every parameter and immutable input identifier that affects output, enforce authorization and normalize options consistently.

```python
import hashlib
import json
import sqlite3
import uuid

SCHEMA = """
CREATE TABLE IF NOT EXISTS jobs (
    id TEXT PRIMARY KEY,
    tenant TEXT NOT NULL,
    idem_key TEXT NOT NULL,
    fingerprint TEXT NOT NULL,
    payload TEXT NOT NULL,
    state TEXT NOT NULL DEFAULT 'queued'
        CHECK (state IN ('queued', 'running', 'succeeded', 'failed')),
    UNIQUE (tenant, idem_key)
);
"""

def accept_job(db, tenant, idem_key, payload):
    # tenant must come from authenticated server-side context.
    if not tenant or not idem_key or len(idem_key) > 128:
        raise ValueError("Invalid tenant or idempotency key")
    if set(payload) != {"input_ref", "format"}:
        raise ValueError("Unexpected payload keys")
    if any(type(payload[k]) is not str or not payload[k] for k in payload):
        raise ValueError("Invalid payload values")
    body = json.dumps(payload, sort_keys=True,
                      separators=(",", ":"), ensure_ascii=False)
    digest = hashlib.sha256(
        ("conversion-v1\n" + body).encode("utf-8")
    ).hexdigest()

    # Use a connection with isolation_level=None.
    # Keep the write transaction short; do not perform conversion in it.
    db.execute("BEGIN IMMEDIATE")
    try:
        db.execute("""
            INSERT INTO jobs (id, tenant, idem_key, fingerprint, payload)
            VALUES (?, ?, ?, ?, ?)
            ON CONFLICT (tenant, idem_key) DO NOTHING
        """, (uuid.uuid4().hex, tenant, idem_key, digest, body))
        row = db.execute("""
            SELECT id, fingerprint, state FROM jobs
            WHERE tenant = ? AND idem_key = ?
        """, (tenant, idem_key)).fetchone()
        if row[1] != digest:
            raise ValueError("Idempotency key reused with different payload")
        db.execute("COMMIT")
        return {"job_id": row[0], "state": row[2]}
    except BaseException:
        if db.in_transaction:
            db.execute("ROLLBACK")
        raise
```

The unique constraint ensures the same tenant/key pair identifies a single row. The fingerprint helps detect a caller accidentally reusing a key. The payload is stored durably along with the queued state, so a worker can discover a committed job without a separate best-effort notification. A random candidate ID can be discarded on conflict; the returned ID comes from the stored row.

This example does not define the service's authentication layer, payload storage security, retention, complete state machine or worker implementation. SQLite's write concurrency is finite; plan for bounded handling of busy errors and use an appropriate database/queue architecture for the workload.

## 3. Test retries and concurrent requests

The following tests use an isolated temporary database, concurrent threads with independent connections, and synthetic identifiers. Save the code below with the example above.

```python
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "jobs.sqlite"
    def connect():
        return sqlite3.connect(path, isolation_level=None, timeout=5)

    db = connect()
    db.executescript(SCHEMA)
    sample = {"input_ref": "sha256:example-object", "format": "pdf"}

    first = accept_job(db, "tenant-A", "request-1", sample)
    retry = accept_job(db, "tenant-A", "request-1", sample)
    other = accept_job(db, "tenant-B", "request-1", sample)
    assert first["job_id"] == retry["job_id"]
    assert first["job_id"] != other["job_id"]
    try:
        accept_job(db, "tenant-A", "request-1",
                   {**sample, "format": "png"})
    except ValueError:
        pass
    else:
        raise AssertionError("Conflicting idempotency key accepted")

    def send(_):
        connection = connect()
        try:
            return accept_job(connection, "tenant-A",
                              "concurrent-1", sample)["job_id"]
        finally:
            connection.close()

    with ThreadPoolExecutor(max_workers=8) as pool:
        ids = list(pool.map(send, range(24)))
    assert len(set(ids)) == 1
    assert db.execute("SELECT count(*) FROM jobs").fetchone()[0] == 3
    db.close()
    print("Idempotency and concurrency fixture checks passed.")
```

These tests establish duplicate acceptance behavior within the example's database, not the full crash safety of a distributed system. Add failure-injection tests where the process dies immediately after committing, during processing and after uploading an artifact but before recording success.

## 4. A durable job is not exactly-once execution

A worker can crash after performing an external side effect, such as writing a file, but before acknowledging completion. Retries can then execute the same operation again.

A practical architecture may support at-least-once attempts with:

- A bounded worker claim with expiry and an attempt identifier.
- A token checked by conditional updates so a superseded attempt cannot mark a newer attempt complete.
- Unique per-attempt staging artifacts and one authorized final output reference.
- Retry limits and an explicit failed/dead-letter state.
- Reconciliation of orphaned outputs and ambiguous third-party responses.

If workers call an external service, a local database transaction does not make that remote operation atomic. Where available, use the remote service's durable idempotency contract and reconcile uncertain outcomes. A lease alone does not stop a stale worker from writing; the external resource must enforce the relevant fence or use an isolated attempt output.

## 5. Operate and measure the failure modes

Keep safe, structured logs with job IDs, attempt numbers, state transitions, duration and categorized failures. Avoid logging sensitive payloads or raw credentials. Distinguish errors that may succeed later from invalid inputs that require correction. Apply bounded backoff with jitter for transient failures, and preserve enough evidence to diagnose a job without exposing private user files.

Before deploying, test client retries, duplicate keys, tenant separation, malformed input, concurrent requests, cancellation, timeout, and recovery after restart. No single successful request proves a reliable service.

**Technical references:** [SQLite transaction control](https://www.sqlite.org/lang_transaction.html) and [SQLite conflict handling](https://www.sqlite.org/lang_conflict.html).

## About the author — Murat Sönmez

**Murat Sönmez** is a software developer from Türkiye and the creator of Toolivoz at Sönmez Yazılım Teknolojileri. His technical interests include artificial intelligence, audio and image technologies, automation, and custom software development. This educational article was prepared with AI assistance for the project; illustrative examples are not production source code or claims about deployed model performance.

**Official websites and social media**

- Website: [Toolivoz](https://toolivoz.com/en/)
- Instagram: [@officialmuratsonmez](https://www.instagram.com/officialmuratsonmez/)
- YouTube: [@officialmuratsonmez](https://www.youtube.com/@officialmuratsonmez)
- Facebook: [Murat Sönmez](https://www.facebook.com/profile.php?id=100066331803062)
- Threads: [@officialmuratsonmez](https://www.threads.net/@officialmuratsonmez)
- GitHub: [muroo09](https://github.com/muroo09) · [Toolivoz project information](https://github.com/muroo09/Toolivoz-Multilingual-Web-Utilities)
