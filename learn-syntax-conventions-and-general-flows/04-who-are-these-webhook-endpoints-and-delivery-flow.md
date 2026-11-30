# Who Are These Webhook Endpoints? Destinations, Architecture, and Outbound Flow

This guide breaks down **outbound webhook endpoints** in PulseForge. It answers **who and what these endpoints actually are**, where customer alert payloads travel, and how the entire cryptographic delivery and retry pipeline operates.

---

## 1. Mental Model: Inbound vs. Outbound Webhooks

To understand webhook endpoints, first distinguish between the two directions webhooks travel:

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│ 1. INBOUND WEBHOOK (PulseForge as the Consumer / Receiver)                             │
│                                                                                         │
│   Stripe Billing Server ────────► POST /api/webhooks/stripe ────────► PulseForge App    │
│   "Someone upgraded plan"                                            (Handles Event)    │
└─────────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────────┐
│ 2. OUTBOUND WEBHOOK (PulseForge as the Producer / Sender)                               │
│                                                                                         │
│   PulseForge App ───────────────► POST https://hooks.slack.com/... ─► Slack Channel     │
│   "Monitor is DOWN!"              (Signed with HMAC-SHA256)           (Alerts Engineers)│
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

When line 250 in `03-incident-lifecycle-urls-and-flows.md` says:
> *"Pushes an outbound HTTP POST to all active webhook endpoints registered for that tenant..."*

**PulseForge is acting as the Outbound Producer.** Just like GitHub sends a webhook to your CI/CD server whenever you push code, PulseForge sends an HTTP POST request to external destinations whenever an incident opens or resolves.

---

## 2. Who Are These Endpoints? (Every Destination Option)

A **Webhook Endpoint** is an external HTTP/HTTPS URL registered by a workspace customer (tenant). When configuring PulseForge, developers and DevOps teams plug in endpoints that connect into five primary categories:

```
                               ┌──────────────────────────────────┐
                               │     PulseForge Outbound Alert    │
                               └────────────────┬─────────────────┘
                                                │
         ┌──────────────────┬───────────────────┼───────────────────┬──────────────────┐
         ▼                  ▼                   ▼                   ▼                  ▼
┌─────────────────┐┌─────────────────┐┌───────────────────┐┌─────────────────┐┌─────────────────┐
│ Team Chat & Ops ││ On-Call Paging  ││ Observability & APM││ No-Code / iPass ││ Custom Backends │
│ • Slack         ││ • PagerDuty     ││ • Datadog         ││ • Zapier        ││ • Auto-Scaling  │
│ • Discord       ││ • OpsGenie      ││ • New Relic       ││ • Make (Integ.) ││ • Failover Bots │
│ • MS Teams      ││ • Splunk OnCall ││ • Grafana OnCall  ││ • n8n           ││ • Maintenance UI│
└─────────────────┘└─────────────────┘└───────────────────┘└─────────────────┘└─────────────────┘
```

### Category 1: Team Chat & Collaboration (Instant Alert Channels)
These are the most common destinations. An incoming webhook URL posts rich alert cards directly into team chat:
* **Slack**: e.g., `https://hooks.slack.com/services/T00/B00/XXXXX`
  - Posts an alert message into `#engineering-incidents` or `#devops-oncall`.
  - Turns red when an incident opens, green when resolved.
* **Discord**: e.g., `https://discord.com/api/webhooks/123456789/XXXXX`
  - Posts an embedded alert card into a dedicated server channel.
* **Microsoft Teams**: e.g., `https://acme.webhook.office.com/webhookb2/...`
  - Sends an Adaptive Card into an enterprise Teams channel.

### Category 2: Incident Management & On-Call Paging Platforms
For mission-critical outages where engineers must be woken up in the middle of the night:
* **PagerDuty**: e.g., `https://events.pagerduty.com/v2/enqueue`
  - Immediately pages on-call SREs via phone call, SMS, or mobile push notification when a `critical` incident opens.
* **OpsGenie (Atlassian)**: e.g., `https://api.opsgenie.com/v2/alerts`
  - Manages on-call rotations and escalates alerts through schedules.
* **Splunk On-Call (VictorOps)**:
  - Automates on-call triage and acknowledgment workflows.

### Category 3: Observability, APM, and Status Dashboards
* **Datadog / New Relic**:
  - Ingests the downtime event into an APM timeline so engineers can correlate downtime with CPU spikes or deployment history.
* **Grafana OnCall**:
  - Drops event annotations directly onto Grafana metric dashboards.
* **Public Status Pages (Statuspage.io, Instatus, Cachet)**:
  - Updates the public customer-facing status page (e.g., `status.acme.com`) from "All Systems Operational" to "Major Outage".

### Category 4: No-Code & Workflow Automation (iPaaS)
* **Zapier / Make (Integromat) / n8n**:
  - Automatically creates a Jira bug ticket or Linear issue whenever an incident opens.
  - Adds an entry to a Google Sheet or Notion outage log.
  - Sends an SMS via Twilio to executive stakeholders.

### Category 5: Customer Custom Internal Backends & Automated Remediation
Many tech companies write their own webhook handlers to automate healing:
* **Automated DNS Failover**: An internal endpoint receives the `incident.opened` alert and calls Cloudflare's API to divert traffic away from a failing data center.
* **Automated Maintenance Mode**: Switches customer frontend apps into a friendly maintenance mode screen.
* **Container Restart Trigger**: Triggers a Kubernetes pod restart or AWS Lambda function to attempt self-healing.

### Category 6: Developer Staging & Testing Sinks
During local development and staging:
* **Webhook.site**: (e.g. `https://webhook.site/demo-pulseforge-sink`)
  - A free web service that catches HTTP requests in real-time, letting developers inspect the JSON headers and HMAC signatures.

---

## 3. Database Architecture in PulseForge

PulseForge organizes webhooks using two dedicated Eloquent models:

### A. The Endpoint Registration: `WebhookEndpoint`
Located at [`app/Models/WebhookEndpoint.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Models/WebhookEndpoint.php):

| Attribute | PHP Type | Description |
| :--- | :--- | :--- |
| `id` | `int` | Primary Key. |
| `tenant_id` | `int` | Scoped to the workspace tenant via [`BelongsToTenant`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Traits/BelongsToTenant.php). |
| `url` | `string` | The external target URL (e.g., Slack, PagerDuty, or Webhook.site). |
| `secret` | `string` | A unique cryptographic secret (e.g., `whsec_9a8f...`) used to sign payloads. |
| `events` | `array` | JSON list of subscribed events (`['incident.opened', 'incident.resolved']` or `['*']`). |
| `is_active` | `bool` | Toggle flag; if `false`, notifications are suppressed. |
| `description` | `string\|null` | Human-friendly name (e.g., *"Production Slack #devops"*). |

### B. The Audit Log & Delivery State: `WebhookDelivery`
Located at [`app/Models/WebhookDelivery.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Models/WebhookDelivery.php):

Every attempt to push an alert creates a `WebhookDelivery` record to ensure full observability:
* `status`: Backed Enum [`WebhookDeliveryStatus`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Enums/WebhookDeliveryStatus.php) (`Pending`, `InFlight`, `Delivered`, `Failed`).
* `attempts`: Integer tracking retry count (0 to 4).
* `response_status_code`: The HTTP code returned by the destination (e.g., `200`, `404`, `503`).
* `response_body`: Truncated response body (up to 1,000 characters) for debugging.
* `error_message`: Connection timeouts or SSL errors.

---

## 4. Complete Outbound Execution Lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant IncidentAction as ProcessMonitorFailureAction
    participant QueueAction as QueueWebhookForEventAction
    participant DB as MySQL Database
    participant Worker as Redis Queue (SendWebhookDeliveryJob)
    participant DispatchAction as DispatchWebhookDeliveryAction
    participant Signer as WebhookSigner (HMAC)
    participant Target as External Subscriber (Slack / PagerDuty / Customer API)

    IncidentAction->>QueueAction: execute(tenant, WebhookEvent::IncidentOpened, payload)
    QueueAction->>DB: Query active WebhookEndpoints for tenant
    loop For each subscribed endpoint
        QueueAction->>DB: Create WebhookDelivery (status: pending, attempts: 0)
        QueueAction->>Worker: Dispatch SendWebhookDeliveryJob
    end

    Note over Worker,DispatchAction: Queued background execution
    Worker->>DispatchAction: execute(delivery)
    DispatchAction->>DB: Atomic claim: status = in_flight, attempts = attempts + 1
    alt Race Condition (0 rows updated)
        DispatchAction-->>Worker: Abort (Already claimed by another worker)
    else Successfully Claimed
        DispatchAction->>Signer: sign(jsonPayload, endpoint.secret)
        Signer-->>DispatchAction: Returns sha256 HMAC hash
        DispatchAction->>Target: HTTP POST {payload} with X-PulseForge-Signature
        alt External Server Returns HTTP 2xx (Success)
            Target-->>DispatchAction: HTTP 200 OK
            DispatchAction->>DB: Update delivery (status: delivered)
        else External Server Fails / Times out (HTTP 5xx)
            Target-->>DispatchAction: HTTP 500 / Connection Timeout
            DispatchAction->>DB: Update delivery (status: pending / failed)
            DispatchAction-->>Worker: Release job with exponential backoff delay (10s, 60s, 300s, 1800s)
        end
    end
```

---

## 5. Security Deep Dive: Why `X-PulseForge-Signature` Is Critical

### The Security Vulnerability:
Anyone on the public internet can send an HTTP POST request to a customer's webhook URL:
```bash
# An attacker sends a fake outage payload to trigger panic
curl -X POST https://api.customer.com/webhooks \
  -d '{"title": "Critical Outage: Core Database is DEAD"}'
```
Without authentication, the customer's server might page all on-call engineers, wake up executives, or automatically restart production servers based on a forged request!

### The Solution: HMAC-SHA256 Cryptographic Signing
PulseForge signs every outbound payload using [`WebhookSigner`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Services/Webhooks/WebhookSigner.php):

```php
// app/Services/Webhooks/WebhookSigner.php
public function sign(string $payload, string $secret): string
{
    return hash_hmac('sha256', $payload, $secret);
}
```

1. **PulseForge computes**: `hash_hmac('sha256', $rawJsonPayload, $endpoint->secret)`.
2. **PulseForge sends the header**:
   ```http
   X-PulseForge-Signature: sha256=4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945
   ```
3. **The Customer Verifies**: The customer's backend runs the exact same function on the raw body using their secret. If the signatures match in constant time (`hash_equals`), the payload is guaranteed to be authentic and untampered.

#### Example Customer Verification Code (PHP):
```php
$signature = $_SERVER['HTTP_X_PULSEFORGE_SIGNATURE'] ?? '';
$payload = file_get_contents('php://input');

$computedSignature = 'sha256=' . hash_hmac('sha256', $payload, $myWebhookSecret);

if (! hash_equals($computedSignature, $signature)) {
    http_response_code(401);
    exit('Invalid signature! Unauthorized.');
}

// Signature is valid! Safe to process incident alert.
```

---

## 6. Resilience: The Exponential Backoff Retry Matrix

External services frequently suffer brief hiccups or rate limits. If a customer's Slack bot or server fails to respond, PulseForge **does not drop the alert**.

In [`DispatchWebhookDeliveryAction`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Actions/Webhooks/DispatchWebhookDeliveryAction.php#L22):
```php
public const array BACKOFF_MATRIX = [10, 60, 300, 1800];
```

* **Attempt 1:** Fails $\rightarrow$ Job released with a **10-second** delay.
* **Attempt 2:** Fails $\rightarrow$ Job released with a **60-second** (1 min) delay.
* **Attempt 3:** Fails $\rightarrow$ Job released with a **300-second** (5 min) delay.
* **Attempt 4:** Fails $\rightarrow$ Job released with an **1800-second** (30 min) delay.
* **Attempt 5:** Fails $\rightarrow$ Marked permanently as `WebhookDeliveryStatus::Failed` with the exact error message recorded in `webhook_deliveries.error_message`.

---

## 7. Race Condition Defense: Atomic In-Flight Claiming

If multiple queue workers pick up the same queued delivery job simultaneously, PulseForge prevents duplicate HTTP POST dispatches using **Atomic Row Updates**:

```php
// app/Actions/Webhooks/DispatchWebhookDeliveryAction.php (Lines 34-46)
$affected = WebhookDelivery::query()
    ->where('id', $delivery->id)
    ->where('status', WebhookDeliveryStatus::Pending->value)
    ->update([
        'status' => WebhookDeliveryStatus::InFlight->value,
        'last_attempt_at' => now(),
        'attempts' => DB::raw('attempts + 1'),
    ]);

if ($affected === 0) {
    // Another concurrent worker already claimed this delivery; exit immediately
    return false;
}
```
Only the single worker that successfully updates the row from `pending` to `in_flight` is allowed to dispatch the HTTP request!

---

## 8. Summary Table: Webhook Ecosystem in PulseForge

| Component | Class / Location | Responsibility |
| :--- | :--- | :--- |
| **Model** | [`WebhookEndpoint.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Models/WebhookEndpoint.php) | Stores external destination URLs (Slack, PagerDuty, custom APIs). |
| **Model** | [`WebhookDelivery.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Models/WebhookDelivery.php) | Audit log recording HTTP status codes, payloads, timestamps, and error traces. |
| **Trigger Action** | [`QueueWebhookForEventAction.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Actions/Webhooks/QueueWebhookForEventAction.php) | Filters active endpoints by event subscription and queues delivery jobs. |
| **Background Job** | [`SendWebhookDeliveryJob.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Jobs/SendWebhookDeliveryJob.php) | Executes on the `webhooks` Redis queue with exponential backoff handling. |
| **Sender Action** | [`DispatchWebhookDeliveryAction.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Actions/Webhooks/DispatchWebhookDeliveryAction.php) | Performs atomic claiming, executes HTTP POST, and records response logs. |
| **Cryptography** | [`WebhookSigner.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Services/Webhooks/WebhookSigner.php) | Generates random secrets and produces HMAC-SHA256 signatures. |
