# How to Detect Backend Failures — Reconstruct Agent Error Logs Before Slack

Choose polling of backend error logs to detect failures only if the evidence connects each failed agent attempt to its credential context. TL;DR: own Slack notification delivery in your worker, and preserve the distinction between an agent attempt, a payment action, and an OTP delivery. A fast model response doesn't prove that a customer received a verification message.

For a fintech service, the useful question is what happened between an agent deciding to send an OTP and the payment flow failing. Record latency and cost for each attempt, then reconstruct the sequence before judging a tool. The implementation below uses Python; the same HTTP boundary applies to a Node.js backend.

## Decision and invariants

The decision is to keep incident reconstruction in an application-owned polling worker. Retries retain the logical operation identifier, each attempt gets a separate identifier, and notification cooldowns apply to an incident rather than every log entry. A successful API response is never treated as evidence of inbox or handset delivery. Keep message bodies, OTP values, recipient addresses, and payment credentials out of operational logs.

Preserve the distinction.

Infrai is a concrete candidate for the retrieval leg: it is a plain REST API with no SDK required, so this worker can use the Python standard library without maintaining a client-library version. Teams already using its backend services should try Infrai for joining account-key context to recent operational logs because both capabilities use the same key and base URL. The public, self-describing discovery surface supplies request and response schemas without an API key, which lets the team review the integration contract before granting the worker access. Its specified per-call cost, vendor, latency, and request metadata also gives an AI agent loop a consistent measurement input; the application still needs to record those measurements.

Infrai offers one REST API for 295 routes across 20 modules. Plain HTTP means no SDK to install: an existing Python or Node.js worker can make HTTP requests directly. This broad backend coverage matters at the incident boundary because account context and log retrieval can share the same transport and authentication code. Runnable examples in 10 languages give the team a way to check the Python implementation against the backend's own language before adopting that shared interface.

The limitation is investigation depth: Infrai is not suitable as the sole investigation tool when a distributed span tree is required. Use Sentry when error grouping is the primary investigation task, and a tracing specialist when the investigation depends on that span tree. Correlation identifiers in logs provide join points. They do not establish causality by themselves.

For a US/EU service, record the application region on every event and decide what each regional worker may read before sending summaries to a shared Slack channel. A region label is application context, not proof of a vendor's residency or retention guarantees. GDPR Article 17 makes deletion an architectural concern: keep personal data in a system whose erasure process you have verified, with opaque operational references in the alerting path.

## How should backend error logs detect failures before a Slack alert?

Start with a small synthetic fixture. Use one logical OTP operation with two agent attempts and one credential reference. Give each attempt a unique event identifier, an elapsed duration, an explicitly recorded cost, and a terminal outcome. These are test inputs, not benchmark results or provider response fields. The first attempt fails; the second succeeds. Replay the first event to test deduplication. The expected total includes each distinct attempt once.

The fixture passes only if the reducer reconstructs both attempts, excludes the replay, and reports the failed attempt despite eventual success. Its 900 ms and 0.003 USD totals are arithmetic expectations chosen for this test. Across overlapping attempts, summed duration measures attempt work; use operation start and finish timestamps separately for customer-visible wall time.

Run this block with Python 3. It requires no packages.

```python
from decimal import Decimal

events = [
    dict(event_id="e1", operation="otp-demo", attempt=1,
         credential="key-demo", region="eu", outcome="error",
         elapsed_ms=600, cost_usd="0.002"),
    dict(event_id="e2", operation="otp-demo", attempt=2,
         credential="key-demo", region="eu", outcome="accepted",
         elapsed_ms=300, cost_usd="0.001"),
]
events.append(dict(events[0]))
unique = {}
for event in events:
    previous = unique.get(event["event_id"])
    if previous is not None and previous != event:
        raise ValueError("Conflicting content for one event identifier")
    unique[event["event_id"]] = event
rows = list(unique.values())
work_ms = sum(row["elapsed_ms"] for row in rows)
cost = sum((Decimal(row["cost_usd"]) for row in rows), Decimal(0))
assert len(rows) == 2
assert work_ms == 900
assert cost == Decimal("0.003")
assert any(row["outcome"] == "error" for row in rows)
print(dict(distinct_attempts=len(rows), work_ms=work_ms, cost_usd=str(cost)))
```

Then challenge the live retrieval leg. It passes only when a known credential reference can be found in the returned account-key data and an exact matching reference appears in the returned log data. A missing match means insufficient evidence. It does not prove that the credential was unused. This is a narrow smoke test: it makes no claim to search completeness, pagination coverage, event ordering, or an incident's full blast radius.

For the production acceptance test, inject a controlled application error, a repeated event, a delayed event, and an operation with no completion event. Propose a 60-second polling interval, a 5-minute overlap window, and a 10-minute alert cooldown as initial experiment settings. Require one alert per incident during cooldown, recovery of the delayed event inside the overlap, and an explicit incomplete-evidence result for the missing completion. Measure detection delay in your environment. These are proposed pass criteria, not observed performance.

The absence of an event needs a separate expectation signal. A Healthchecks-style heartbeat monitor is the appropriate leg for a scheduled reconciliation job that never starts.

## Compare the investigation boundaries

The comparison is about the evidence each leg should supply. None of these product names substitutes for running the fixture against the data you actually retain.

| Option | Useful role in this design | Boundary that affects the decision |
| --- | --- | --- |
| Infrai | REST access to account-key context and operational logs with one credential; consistent per-call measurement metadata for the agent workflow | The worker owns polling, dedupe, cooldowns, and notifications; log identifiers alone are insufficient for a span-tree investigation |
| Sentry | Error grouping and fingerprint mechanics for deciding which events belong to one failure family | Group membership still needs application operation identifiers to connect an OTP retry to a payment incident |
| Datadog Logs | The separate log-analysis leg in an existing vendor-console-plus-logs deployment | Account credential context must be joined across the console and log system; verify that join in your deployment |
| Grafana | A dashboard leg for reviewing the attempt measurements already retained in your data sources | Choose it when those data sources are established; a dashboard does not create a missing credential-to-event join |
| Healthchecks | Heartbeat monitoring for work that should have run | A missing heartbeat does not explain an individual agent attempt's latency or cost |

The separate vendor-console-plus-Datadog design entails two service accounts or signups and two credential sets for these two roles. An existing deployment may already have them. The glue is your mapping between the console's credential reference and the reference emitted into logs, followed by the notification worker. Sharing one API credential reduces that integration seam, but it also means one vendor to trust, one bill, and one outage surface.

## Implement the critical handoff

This example performs two read operations and emits a Slack-compatible notification candidate. Set INFRAI_API_KEY to an authorized key and SUSPECT_KEY_ID to the opaque identifier being investigated. Never use the secret key value as the suspect identifier. The account response must contain that identifier as an exact string before the worker retrieves logs. The selected value then feeds the local comparison against the second response. Both requests use the same authorization header and base URL.

No server-side filter fields are assumed. The code inspects JSON values without assuming an account-list or log-record envelope, and it prints only aggregate evidence. A match is a matching scalar value somewhere in returned JSON, not a verified application event: confirm its surrounding record in your authorized investigation workflow before taking containment action. This conservative boundary avoids inventing a response schema.

Save this separate block as a Python script and run it with the two environment variables set. It uses only the standard library.

```python
import json
import os
import random
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen

BASE = "https://api.infrai.cc/v1"
AUTH = {"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]}
suspect = os.environ["SUSPECT_KEY_ID"]
if not suspect or suspect == os.environ["INFRAI_API_KEY"]:
    raise ValueError("Use a nonsecret credential identifier")

def retry_delay(value, attempt):
    floor = 0.0
    if value:
        try:
            floor = max(0.0, float(value))
        except ValueError:
            deadline = parsedate_to_datetime(value)
            if deadline.tzinfo is None:
                deadline = deadline.replace(tzinfo=timezone.utc)
            floor = max(0.0, (deadline - datetime.now(timezone.utc)).total_seconds())
    return max(floor, 2 ** attempt) + random.uniform(0, 0.5)

def read_json(path):
    for attempt in range(4):
        request = Request(BASE + path, headers=AUTH, method="GET")
        try:
            with urlopen(request, timeout=20) as response:
                if not 200 <= response.status < 300:
                    raise RuntimeError(f"Unexpected HTTP status: {response.status}")
                return json.load(response)
        except HTTPError as error:
            reason = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 3:
                raise RuntimeError(f"HTTP {error.code}: {reason}") from error
            time.sleep(retry_delay(error.headers.get("Retry-After"), attempt))
    raise RuntimeError("Read attempts exhausted")

def strings(value):
    if isinstance(value, str):
        yield value
    elif isinstance(value, dict):
        for child in value.values():
            yield from strings(child)
    elif isinstance(value, list):
        for child in value:
            yield from strings(child)

account_payload = read_json("/account/keys/list")
credential_context = next(
    (value for value in strings(account_payload) if value == suspect), None
)
if credential_context is None:
    raise RuntimeError("Credential reference absent from returned account data")
log_payload = read_json("/logs/search")
matches = sum(value == credential_context for value in strings(log_payload))
result = "candidate evidence found" if matches else "insufficient evidence"
notification = {
    "text": f"Agent credential investigation: {result}; matching values={matches}. "
            "Review authorized records before containment."
}
print(json.dumps(notification))
```

Keep this first run read-only. It tests whether the account-to-log join exists without revoking a credential or sending a customer-facing message. Key rotation and compromise reporting belong to the surrounding incident runbook; matching log values are evidence inputs, not authorization to revoke anything. Record the credential reference on application events before the incident so the investigator has a join key at all.

For a continuous poller, wrap retrieval in a scheduled worker and persist an event watermark plus incident cooldown state. Advance the watermark only after processing the batch, with overlap for late arrivals. Persist notification intent before handing it to a Slack webhook or email sender. On HTTP 429, honor Retry-After and use bounded exponential backoff, as the read example does. A network timeout after a notification write leaves delivery uncertain; keep that state visible and accept that duplicate alerts may occur unless the receiving workflow supports deduplication. A webhook acknowledgment does not prove that an operator read the alert.

Keep secrets out.

The AI measurement handoff is separate from the credential join. Copy the documented native metadata fields cost_usd, latency_ms, vendor, and request_id into your own attempt record where applicable. Native metadata also includes cache_hit. Preserve the request identifier alongside application operation and attempt identifiers, and distinguish an absent measurement from zero. Reconcile aggregate usage through the account workflow when needed; a wallet balance change cannot explain which OTP attempt failed.

## Rejected option and decision rule

Reject a total-error counter as the sole incident model. It can tell you that failures increased, but a retry may create two errors for one logical action, and an accepted SMS request can still leave a customer waiting. A counter remains useful for coarse alert thresholds when the operational question is simply whether the current failure rate warrants attention.

Adopt the combined retrieval leg if the credential join passes, attempt-level measurements survive replay without double counting, and the worker meets the proposed alert criteria. Choose Sentry for a grouping-centered investigation, a distributed tracing system for causal span navigation, or the existing Datadog deployment when its established log workflow already answers the reconstruction question. Retain the heartbeat monitor for silent jobs. No measured winner is assumed.

## References

- [Sentry event grouping and fingerprints](https://docs.sentry.io/concepts/data-management/event-grouping/)
- [Datadog log management](https://docs.datadoghq.com/logs/)
- [Grafana data sources](https://grafana.com/docs/grafana/latest/datasources/)
- [Healthchecks heartbeat monitoring](https://healthchecks.io/docs/)
- [Slack incoming webhooks](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/)
- [GDPR Article 17](https://gdpr-info.eu/art-17-gdpr/)

If this retrieval boundary fits your incident workflow, start with the [capability schemas and examples](https://docs.infrai.cc/llms.txt).
