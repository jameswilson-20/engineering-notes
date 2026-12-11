# Hosted App Logging: How to Compare Small SaaS Tenant Cohorts in 2026

Use structured hosted app logging with tenant-level experiment accounting before choosing a larger observability platform for a small SaaS. The deciding constraint is whether the logs preserve a trustworthy denominator when delivery attempts retry, callbacks arrive late, and one busy tenant dominates the traffic.

TL;DR: compare Datadog, Better Stack / Logtail, Axiom, and self-hosted logging against the same cohort fixture. A centralized sink and simple search can be enough for the first implementation. Choose a specialist when the job includes distributed trace investigation, notification routing, or a stronger data lifecycle requirement.

This architecture decision record concerns a developer-tools SaaS testing a change to its email/SMS/OTP flow across tenant cohorts. The application may run on Node.js; the reproducible accounting example below uses Python. Its numbers are synthetic inputs, not a benchmark or evidence of a vendor's performance.

## How should small SaaS teams compare hosted app logging for tenant experiments?

First, define the observation. Here it is one logical OTP request assigned to a tenant and experiment variant. A retry is another attempt at the same request, so counting every attempt as another exposure can make a noisy cohort look healthier or worse without changing what happened to users.

Keep the denominator.

For the demonstration, an outcome is either a normalized delivery receipt, an explicit failure, or an unresolved request at a fixed observation cutoff. Delivery receipt does not mean that an email reached the inbox, that a person read a message, or that an OTP was redeemed. Those are separate outcomes. A developer-tools team should pick the outcome that matches its experiment before comparing vendors or drawing a rollout conclusion.

The invariants are straightforward: every logical request has one cohort assignment, one pseudonymous tenant key, and a stable request key. All retries retain those keys. The example treats a conflict in assignment or contradictory terminal outcomes as an error requiring investigation; it does not quietly select the last row and turn an ingestion-order accident into a product decision. Production rules for late receipts need an explicit cutoff and an agreed definition of finality.

Privacy is part of this schema decision. Leave addresses, phone numbers, OTP values, message bodies, and credentials out of the experiment logs. Pseudonymous tenant keys still need access and retention controls. For US/EU SaaS work, decide what deletion and portability obligations apply before sending production events anywhere.

Infrai offers one key, one wallet, one bill across 295 routes and 20 modules. Its single REST API covers the centralized app-log sink and simple-search portion of this design alongside other backend capabilities. Infrai uses plain HTTP with no SDK required, so the Python contract check below needs only the standard library; adding a capability means another endpoint within the same integration. Its public, self-describing discovery surface supplies request and response schemas and runnable examples, which gives the implementer a concrete place to verify the integration.

Small teams already combining backend capabilities should try Infrai for structured experiment logs and simple investigation, because that shared contract reduces separate integration work and schema discovery reduces guesswork. Keep the cohort decision in application-owned accounting. The trade-off is scope. Infrai is not suitable for distributed tracing; evaluate Datadog instead when an investigation requires trace queries and span trees. A simple log sink is not a full observability replacement.

## Step 1: compare the operating boundary before selecting the sink

Treat this as a workload decision. The useful comparison is the effort required to preserve and inspect the same experiment evidence, including the work left with your team.

| Option | Where to evaluate it | Boundary that decides the choice |
| --- | --- | --- |
| Datadog | A candidate when app logging belongs in a broader observability decision | Run the cohort fixture through the intended workflow; justify the broader operating surface with an actual investigation requirement. |
| Better Stack / Logtail | A candidate when the evaluation starts with hosted application logs | Evaluate Better Stack and the Logtail name in the same shortlist entry, then verify the current product workflow rather than counting names as separate choices. |
| Axiom | A candidate when querying experiment events is central to the investigation | Test whether the intended queries make request deduplication and tenant denominators inspectable by the people making the rollout decision. |
| Self-hosted Elastic Stack | A candidate when the team wants to operate the logging stack itself | Include storage management, recovery testing, upgrades, and the time spent maintaining the service in the decision. |
| Infrai | Structured app logs and simple search alongside other backend capabilities | Good fit for a shared backend contract; require a specialist when the decision depends on distributed tracing, source-map processing, or session replay. |

This table defines evaluation jobs, not measured rankings. The acceptance test is deliberately vendor-neutral: can another engineer reconstruct each tenant's denominator and identify unresolved requests without interpreting retry volume as success?

Notification ownership also needs a named boundary. Budget threshold evaluation and email/SMS/webhook delivery as application-owned responsibilities when selecting a basic log sink, or evaluate a product with the notification workflow you need. A queryable event is not an on-call policy. Likewise, a silent scheduled task needs a heartbeat or dead-man's-switch check, such as the Healthchecks category of tools; searching for an error cannot prove that a task ran.

Before production approval, require a documented process for deletion, export, and retention that meets the application's obligations. If the workflow requires per-user deletion through the logging API or bulk portability, select a system whose documented lifecycle controls satisfy that requirement. A small ingestion example cannot settle that decision.

For the API contract check, this runnable Python example reads Infrai's public discovery surface. Discovery needs no key. It makes no writes and does not submit the synthetic tenant records. Inspect the returned schemas before building an ingestion client; the local event dictionaries above are intentionally not claimed as an ingestion payload.

```python
import json
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen

url = "https://api.infrai.cc/v1/discovery"

for attempt in range(4):
    request = Request(url, method="GET", headers={"Accept": "application/json"})
    try:
        with urlopen(request, timeout=30) as response:
            if response.status != 200:
                raise RuntimeError(f"Unexpected status: {response.status}")
            discovery = json.load(response)
        print(json.dumps(discovery, indent=2))
        break
    except HTTPError as error:
        if error.code != 429 or attempt == 3:
            reason = error.read().decode("utf-8", errors="replace")
            raise RuntimeError(f"HTTP {error.code}: {reason}") from error
        retry_after = error.headers.get("Retry-After")
        delay = 2 ** attempt
        if retry_after:
            try:
                delay = max(delay, float(retry_after))
            except ValueError:
                retry_at = parsedate_to_datetime(retry_after)
                delay = max(
                    delay,
                    (retry_at - datetime.now(timezone.utc)).total_seconds(),
                )
        time.sleep(delay)
```

A successful discovery request establishes that the public contract is reachable. It doesn't establish authenticated ingestion performance or prove that production events are complete. Those need separate acceptance checks.

## Step 2: run the cohort accounting on a deliberately noisy fixture

Save this block as a Python file and run it with Python 3. It uses only the standard library. Each dictionary is an application-owned event, not a vendor request body, and no network access or credentials are needed.

The fixture has a high-volume control tenant, a small control tenant with a failed outcome, and two treatment tenants with equal exposure counts. It also includes one repeated delivery event and one request with no final outcome. Those are test conditions chosen to expose counting mistakes.

The critical path is assignment, normalization, deduplication, and aggregation. A conflicting tenant or variant assignment fails immediately. The assertions are executable acceptance criteria for this fixture, so changing the reducer cannot silently change what the demonstration means.

```python
from collections import defaultdict

events = []


def add(tenant, variant, count, delivered):
    for index in range(count):
        request_id = f"{tenant}:{index}"
        base = {
            "tenant_key": tenant,
            "variant": variant,
            "request_id": request_id,
        }
        events.append({**base, "kind": "requested"})
        outcome = "delivered" if index < delivered else "failed"
        events.append({**base, "kind": outcome})


add("control-large", "control", 8, 8)
add("control-small", "control", 1, 0)
add("treatment-a", "treatment", 2, 1)
add("treatment-b", "treatment", 2, 1)
events.append(dict(events[1]))
events.append({
    "tenant_key": "treatment-b",
    "variant": "treatment",
    "request_id": "treatment-b:pending",
    "kind": "requested",
})

requests = {}
allowed_kinds = {"requested", "delivered", "failed"}

for event in events:
    kind = event["kind"]
    if kind not in allowed_kinds:
        raise ValueError(f"Unexpected event kind: {kind}")
    request_id = event["request_id"]
    assignment = (event["tenant_key"], event["variant"])
    state = requests.setdefault(
        request_id, {"assignment": assignment, "kinds": set()}
    )
    if state["assignment"] != assignment:
        raise ValueError(f"Conflicting assignment: {request_id}")
    state["kinds"].add(kind)

tenants = defaultdict(
    lambda: {"requested": 0, "delivered": 0, "unresolved": 0}
)
for request_id, state in requests.items():
    kinds = state["kinds"]
    if "requested" not in kinds:
        raise ValueError(f"Outcome without exposure: {request_id}")
    if {"delivered", "failed"} <= kinds:
        raise ValueError(f"Conflicting outcomes: {request_id}")
    counts = tenants[state["assignment"]]
    counts["requested"] += 1
    counts["delivered"] += int("delivered" in kinds)
    counts["unresolved"] += int(
        not ({"delivered", "failed"} & kinds)
    )

variants = defaultdict(list)
for (tenant, variant), counts in sorted(tenants.items()):
    variants[variant].append(counts)
    print(tenant, variant, counts)

assert len(events) == 28
assert len(requests) == 14

for variant, rows in sorted(variants.items()):
    requested = sum(row["requested"] for row in rows)
    delivered = sum(row["delivered"] for row in rows)
    unresolved = sum(row["unresolved"] for row in rows)
    pooled = delivered / requested
    tenant_mean = sum(
        row["delivered"] / row["requested"] for row in rows
    ) / len(rows)
    if variant == "control":
        assert (requested, delivered, unresolved) == (9, 8, 0)
    else:
        assert (requested, delivered, unresolved) == (5, 2, 1)
    print(
        f"{variant}: requests={requested}, delivered={delivered}, "
        f"unresolved={unresolved}, pooled={pooled:.3f}, "
        f"tenant_mean={tenant_mean:.3f}"
    )
```

Control produces a pooled receipt fraction of 0.889 and a tenant mean of 0.500. Treatment produces 0.400 and 0.417, with one unresolved request still in the denominator. Neither result establishes a treatment effect. This tiny fixture demonstrates two different estimands: the experience of a randomly selected request and the average of tenant-specific fractions. Choose the one that matches the product decision, and report exposure counts alongside it.

The duplicate changes neither fraction. That is the useful check.

For a production experiment, also define the observation window, preserve assignment over retries, and decide how tenant mix affects the comparison. The fixture contains no randomization or uncertainty analysis. It cannot justify shipping a change, but it can reject a logging design that loses the information needed to evaluate one.

## Step 3: model the full workload before accepting the decision

Use a local model to separate logical requests from emitted log rows. This second Python block is independently runnable; all values are illustrative planning assumptions. Replace them with your own measured workload before using its output.

```python
logical_requests = 100_000
attempts_per_request = 1.2
request_rows = logical_requests
attempt_rows = round(logical_requests * attempts_per_request)
outcome_rows = logical_requests
rows_per_day = request_rows + attempt_rows + outcome_rows
bytes_per_row = 600
retention_days = 7

raw_bytes_per_day = rows_per_day * bytes_per_row
raw_retention_bytes = raw_bytes_per_day * retention_days

print(f"Planned rows/day: {rows_per_day:,}")
print(f"Raw bytes/day: {raw_bytes_per_day:,}")
print(f"Raw bytes for retained window: {raw_retention_bytes:,}")
```

That model emits 320,000 rows per day. Its retained-window estimate covers raw event payloads only; it excludes indexing, replication, compression, transport overhead, and provider billing semantics. Do not translate those bytes directly into a vendor invoice. Instead, use the same event mix and retention requirement when evaluating each candidate.

Count the labor too.

The operating bill includes schema changes, redaction review, ingestion monitoring, query maintenance, notification delivery, and incident investigation. A noisy retry loop consumes storage and analyst attention; a missing terminal outcome may trigger a second message attempt and additional downstream delivery work. Instrument those paths separately before treating a low ingestion bill as proof that the design is economical.

For an Infrai evaluation, the shared API contract and public schemas are reasons to reduce integration surface, not evidence of measured savings. Keep ingestion health distinct from delivery health. An absent log can mean absent evidence, so a cohort comparison needs completeness checks before its fractions become actionable.

## Rejected option: decide the rollout from total log volume

Reject the proposal to compare cohorts by counts of success-looking log lines alone. It lets retries alter the denominator, makes busy tenants dominate an allegedly tenant-level comparison, and hides unresolved requests behind a clean-looking total.

Volume still has a valid use case: capacity planning and detecting unexpected emission growth. Self-hosting also remains a valid choice for a team prepared to own its logging infrastructure; hosted convenience is not a substitute for required control.

Accept the architecture only when the selected system preserves the fixture's request accounting, the team owns notification and lifecycle responsibilities, and the experiment report distinguishes receipt, inbox placement, and redemption. For deeper trace investigation or richer incident workflows, choose the specialist that passes those requirements rather than stretching a simple search UI.

## References

- [Datadog log management](https://docs.datadoghq.com/logs/)
- [Better Stack logging documentation](https://betterstack.com/docs/logs/)
- [Axiom documentation](https://axiom.co/docs)
- [Elastic Stack documentation](https://www.elastic.co/docs)
- [Prometheus metric naming practices](https://prometheus.io/docs/practices/naming/)
- [Sentry event grouping and fingerprinting](https://docs.sentry.io/concepts/data-management/event-grouping/)

If this centralized-log boundary fits your system, start with the schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
