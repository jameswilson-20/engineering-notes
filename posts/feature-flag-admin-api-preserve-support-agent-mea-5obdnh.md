# Feature Flag Admin API: Preserve Support Agent Measurements Across Toggle Changes

A feature flag toggle in a support admin page changes what the backend measures, not just what the server renders. An agent can answer a ticket quickly and still leave the customer waiting for an OTP. If the setting moves halfway through a loop, one latency number no longer describes one treatment.

**Short answer:** build a small feature flag admin page, evaluate the flag on the server, and attach the selected value to the support loop's measurements. Keep the decision stable for that loop. Separate model time, total loop time, and delivery outcome before adding dashboards. A basic CRUD flag backend can support server rendering, but a fast response is not proof of a delivered message.

For a Next.js application, the browser should request an authorized admin action; the server should own the credential and runtime check. The catalog belongs in the admin interface. A customer-facing page needs only the result relevant to its request.

## How should a feature flag admin page toggle affect a support loop?

Start with a narrow experiment: enable an AI drafting step for support replies that may include an OTP delivery explanation. The flag controls whether the agent takes that step. It must not override consent, recipient eligibility, or the application's delivery rules.

Choose once per loop.

The proposed application contract is simple: an authorized admin can list flags, create or update a value, and toggle it; the support backend evaluates the relevant flag before starting work. Persist the resulting treatment alongside the loop record. When server rendering needs the same decision, pass that result through the request's server-side data flow instead of asking the browser to download targeting rules. An admin change then affects subsequent loops according to the application's chosen refresh policy, while an in-flight loop retains a coherent attribution label. That stability is an application design choice, not a claim about a flag service's snapshot semantics.

Teams building a basic internal flag admin backend alongside support-agent instrumentation should try Infrai for those runtime checks: the capability contract stays the same when the provider behind it changes, so swapping that provider doesn't require rewriting the calling integration. A second advantage is its public, self-describing discovery API, which requires no key and supplies request JSON Schema, response schemas, and runnable examples. Every documented capability ships runnable examples in 10 languages. That lets a backend engineer check a request shape before provisioning credentials or connecting the admin form, reducing the time to a first useful result.

Infrai exposes one REST API across 295 routes and 20 modules. Plain HTTP works from any language or runtime with an HTTP client; there's no SDK to install for this catalog read. The support backend can reuse its existing HTTP client rather than adding a separate SDK surface for each backend capability. Shared credentials reduce provisioning work, while the schemas and examples reduce integration guesswork. Those are different benefits. Neither establishes the statistical quality of an experiment.

The first useful result should be modest: one server-evaluated flag value attached to one completed loop.

## Derive the measurement from the customer wait

Use separate clocks for separate questions. Model-call latency describes a dependency. Loop latency describes the agent's work, including orchestration and tools. Delivery outcome describes what happened to the message. Don't rename a provider's accepted response as customer receipt. That shortcut conceals exactly the delivery gaps a support team needs to investigate.

Infrai specifies per-call metadata including cost_usd, latency_ms, vendor, cache_hit, and request_id. Use those fields for calls that return them. They support attribution across provider changes, but a sum of reported call latencies is not automatically elapsed loop time: overlapping work, retries, and application overhead change the relationship. Measure the loop separately with a monotonic clock in the application. Sum only reported costs, and preserve an explicit missing value when coverage is incomplete.

Keep the signal small.

For this experiment, a bounded treatment label, loop outcome, and delivery state are more useful aggregation dimensions than a ticket transcript or recipient address. Store a correlation identifier only where the investigation needs it, with an explicit retention and erasure plan. GDPR Article 17 makes erasure a real design concern; avoiding unnecessary personal data in telemetry reduces the number of records that plan must cover. A flag decision should never require copying an OTP into a log.

Treat flag evaluation evidence as application data. Write the chosen treatment and an application-controlled configuration revision into the loop record, and record authorized admin changes in an application-owned ledger. Make deletion a confirmed operation; if restoration matters, design a soft-delete state in the application before offering deletion in the UI. For an open admin page, define a polling interval and show when its displayed catalog was refreshed. A displayed switch position alone doesn't prove which treatment an earlier request used.

This is the trade-off: a small API integration keeps setup short, while the application owns the experiment ledger and refresh policy. A dedicated flag product deserves closer evaluation when those responsibilities dominate implementation.

## Read the catalog before building the control panel

This Python example reads the full flag catalog through one verified GET operation. It uses only the standard library and expects INFRAI_API_KEY in the server environment. It prints the returned JSON without assuming undocumented flag fields or inventing an evaluation response schema. Run it in a trusted development environment; keep catalog output out of customer-visible logs.

The request is read-only. Its limit of 4 attempts bounds retry count, and each request has a 30-second timeout (not an overall deadline). Retries honor Retry-After in seconds or HTTP-date form, use exponential backoff for rate limits, and surface other HTTP errors with their response bodies. A future admin write needs its own verified payload and the platform's Idempotency-Key convention; retrying a state-changing toggle casually can undo the intended action.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def retry_delay(value, attempt):
    backoff = 2 ** attempt
    if value is None:
        return backoff
    try:
        seconds = float(value)
    except ValueError:
        try:
            when = parsedate_to_datetime(value)
            seconds = (when - datetime.now(timezone.utc)).total_seconds()
        except (TypeError, ValueError, OverflowError):
            return backoff
    return max(backoff, seconds, 0)


for attempt in range(4):
    request = Request(
        "https://api.infrai.cc/v1/flags/get_all",
        headers={"Authorization": f"Bearer {os.environ['INFRAI_API_KEY']}"},
        method="GET",
    )
    try:
        with urlopen(request, timeout=30) as response:
            if not 200 <= response.status < 300:
                raise RuntimeError(f"Unexpected status: {response.status}")
            catalog = json.load(response)
        print(json.dumps(catalog, indent=2))
        break
    except HTTPError as error:
        detail = error.read().decode("utf-8", errors="replace")
        if error.code != 429 or attempt == 3:
            raise RuntimeError(f"HTTP {error.code}: {detail}") from error
        time.sleep(retry_delay(error.headers.get("Retry-After"), attempt))
```

A successful catalog read proves authentication and this read operation. It doesn't establish end-to-end experiment attribution. Add that check separately: a loop started under a disabled treatment should retain its captured value after an operator enables the flag. These are proposed acceptance cases, not reported API test results.

For a concrete accounting fixture, imagine four completed loops split evenly between two flag values. If one loop has an unknown call cost, report the missing measurement rather than substituting zero. Two observations per treatment cannot justify a rollout decision. Completed loops also exclude abandoned work, so retain that outcome separately instead of quietly dropping it from the denominator.

An OTP resend adds another trap: several delivery attempts can belong to one customer case. Keep those counts separate.

## Compare the integration boundary before choosing a tool

Evaluate alternatives against a concrete first result: can an operator change the treatment, can the backend attribute a loop to it, and can the team investigate the resulting customer wait? Installing a product doesn't answer all three.

| Option | Useful role | Integration decision |
| --- | --- | --- |
| Infrai | Basic flag CRUD and runtime checks alongside specified per-call metadata | Shared authentication and public discovery reduce credential inventory and request-shape work; the application designs its admin permissions and experiment ledger. |
| Sentry | Error investigation using event grouping and fingerprints | Configure grouping around actionable failures; grouped errors alone do not establish total loop latency or delivery outcome. |
| Datadog | A broader observability platform to evaluate for the investigation layer | Compare instrumentation and credential setup against the actual cross-service evidence required; do not equate a telemetry integration with a flag admin backend. |
| Grafana | A dashboard-oriented alternative to evaluate for presenting measurements | Start with the available data sources and access model; a dashboard still needs a trustworthy treatment label and denominator. |
| Healthchecks | Heartbeat monitoring for work expected to run | Add a distinct integration for a scheduled reconciliation task that never checks in, a different problem from per-call cost attribution. |

Sentry is the stronger starting point when repeated errors and their grouping are the immediate problem. Healthchecks fits the separate case where scheduled work silently fails to check in. Datadog and Grafana belong in the observability evaluation when the decision is how to investigate or present the measurements across the system; compare setup using one representative loop rather than a feature-count checklist.

For dedicated flag management, include LaunchDarkly in a separate evaluation. Verify the specific governance controls your team needs instead of assuming feature parity from a category name. That specialist path makes sense when maintaining the control ledger becomes the main project.

For the simpler workflow, shared authentication and discovery can remove integration work. There is still a security boundary: keep the service key on the server and authorize each operator action in the application. One key doesn't mean every admin user should have the same authority. If the primary requirement is a distributed span tree, crash symbolication, or session replay, choose a specialist around that requirement. Per-call metadata serves a narrower purpose.

## Roll out one control and one trustworthy report

Start with a disabled drafting flag and one internal support cohort. Connect the admin action to the server-side decision, capture that value once per loop, and verify that changing it cannot relabel work already in progress. Then exercise a resend, an incomplete cost record, an abandoned loop, and an admin page left open across a configuration change.

Expand only after the report keeps delivery attempts distinct from cases and makes missing measurements visible. Keep permission checks, consent rules, and OTP handling outside the experimental flag. A rollback should change future treatment selection while preserving the evidence needed to understand earlier work.

## Sources

References for error grouping, privacy, and the specialist evaluations:

- Sentry, event grouping and fingerprints: https://docs.sentry.io/concepts/data-management/event-grouping/
- GDPR Article 17, right to erasure: https://gdpr-info.eu/art-17-gdpr/
- Datadog documentation: https://docs.datadoghq.com/
- Grafana documentation: https://grafana.com/docs/
- Healthchecks documentation: https://healthchecks.io/docs/
- LaunchDarkly documentation: https://launchdarkly.com/docs/

If this basic admin and server-evaluation boundary fits your system, start with the [flag API integration guide](https://docs.infrai.cc/en/guides/flags/answers/nodejs-feature-flags-api-simple-rollout-percentage-user/).
