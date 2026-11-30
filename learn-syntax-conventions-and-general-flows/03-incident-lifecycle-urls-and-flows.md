# Incident Architecture: Related URLs, Triggers, and Complete Request Lifecycles

This guide documents how **downtime incidents** operate inside PulseForge. It maps out **every related URL, API endpoint, WebSocket channel, background trigger, and the complete step-by-step lifecycle** from the initial detection of a failed check to incident creation, war room live chat, automated recovery, and AI-driven post-mortem generation.

---

## 1. Mental Model: What is an Incident in PulseForge?

An incident is **not** created merely because a single HTTP request failed or timed out. In distributed systems, temporary network latency spikes, packet drops, or transient restarts can cause isolated check failures. 

To prevent alert fatigue and false alarms, PulseForge treats incidents through a **state machine** governed by:
1. **The Anti-Flapping Threshold**: An incident is only declared after a configured number of consecutive failures (e.g. 3 consecutive failed checks).
2. **Worker Stampede Protection**: Parallel background workers checking the same monitor use **Redis Distributed Atomic Locks** and **Database Row Locks (`lockForUpdate()`)** so that only one unique incident record is opened.
3. **Multi-Channel Fan-Out**: Once an incident opens, events are broadcasted in real-time over WebSockets (Reverb), queued as emails to workspace members, and pushed via signed webhooks (HMAC-SHA256) to third-party endpoints.
4. **Auto-Resolution & AI Post-Mortem**: The moment the monitored service responds with a healthy HTTP status, the incident is automatically marked `Resolved`, and if the tenant is on a Pro/Enterprise tier, Google Gemini generates a Root Cause Analysis (RCA).

---

## 2. Directory of Related URLs, Endpoints, and Triggers

Here is the complete inventory of all routes and entry points that interact with incidents:

### A. Web UI Routes (Browser / Session Authenticated)
| HTTP Method | URL / Path | Controller / Route Handler | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/demo/realtime` | Inline route in [`routes/web.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/routes/web.php#L48-L98) | Renders the live monitoring dashboard, displays open incidents, active monitor statuses, and war room chat. |
| `POST` | `/demo/realtime/messages` | [`SendIncidentChatMessageAction`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Actions/Incidents/SendIncidentChatMessageAction.php) | Submits a new message into the live Incident War Room chat. |
| `POST` | `/demo/realtime/trigger-check` | [`PerformMonitorCheckAction`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Actions/Monitors/PerformMonitorCheckAction.php) | Manually triggers an immediate health check on a monitor; kicks off failure or recovery processing. |

### B. RESTful API Routes (Header / Token / Tenant Authenticated)
| HTTP Method | URL / Path | Route Handler | Purpose |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/incidents` | Inline route in [`routes/api.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/routes/api.php#L62-L64) | Returns all historical and active incidents scoped to the requesting tenant. |

### C. Real-Time WebSocket Channels (Laravel Reverb)
| Channel Name | Channel Definition | Payload / Event | Purpose |
| :--- | :--- | :--- | :--- |
| `private-tenant.{tenantId}` | [`routes/channels.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/routes/channels.php#L16-L18) | `IncidentCreatedEvent`, `IncidentResolvedEvent`, `MonitorCheckedEvent` | Pushes instant status updates and badge color transitions across all connected tenant screens. |
| `private-tenant.{tenantId}.incident.{incidentId}` | [`routes/channels.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/routes/channels.php#L23-L34) | `IncidentChatMessageSentEvent` | Powers the real-time Incident War Room live chat between engineers responding to the outage. |

### D. Background & CLI Triggers
| Trigger Source | Class / Command | Purpose |
| :--- | :--- | :--- |
| **Scheduler (CRON)** | `php artisan monitors:dispatch-checks` ([`DispatchMonitorChecksCommand`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Console/Commands/DispatchMonitorChecksCommand.php)) | Scans due monitors across all active tenants and pushes `CheckMonitorJob` instances onto the Redis queue. |
| **Redis Queue Worker** | [`CheckMonitorJob`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Jobs/CheckMonitorJob.php) | Executes the HTTP probe, captures latency and status codes, and executes failure or recovery actions. |

### E. Outbound Webhook Delivery
| Outbound Event | Action & Job | Purpose |
| :--- | :--- | :--- |
| `incident.opened` | [`QueueWebhookForEventAction`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Actions/Webhooks/QueueWebhookForEventAction.php) & [`SendWebhookDeliveryJob`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Jobs/SendWebhookDeliveryJob.php) | Dispatches signed HMAC-SHA256 JSON payloads to customer-registered webhook URLs. |
| `incident.resolved` | [`QueueWebhookForEventAction`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Actions/Webhooks/QueueWebhookForEventAction.php) & [`SendWebhookDeliveryJob`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Jobs/SendWebhookDeliveryJob.php) | Notifies external third-party services that the monitor is back online. |

---

## 3. High-Level Sequence Diagram: The Incident Lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant Target as External Service (Target URL)
    participant Worker as Background Worker (CheckMonitorJob)
    participant Action as ProcessMonitorFailureAction
    participant Redis as Redis (Atomic Locks & Reverb)
    participant DB as MySQL Database
    participant Listeners as Event Listeners & Notifications
    participant Gemini as Google Gemini AI (Pro Tier)

    Note over Worker,Target: Step 1: Health Check Fails
    Worker->>Target: HTTP GET /health (e.g. 500 Internal Server Error)
    Target-->>Worker: HTTP 500 (Fail)
    Worker->>Action: execute(monitor, resultDTO)

    Note over Action,Redis: Step 2: Concurrency Lock & Threshold Check
    Action->>Redis: Cache::lock("incident:monitor:{id}", 10)
    Action->>DB: DB::transaction() + Monitor::lockForUpdate()
    Action->>DB: Increment consecutive_failures
    alt Consecutive Failures < Threshold (e.g. 1 of 3)
        Action-->>Worker: Return null (Transient blip, no incident yet)
    else Consecutive Failures >= Threshold (e.g. 3 of 3)
        Action->>DB: Check for existing open incident
        alt Existing Open Incident Found
            Action-->>Worker: Return existing incident (Worker stampede prevented)
        else No Open Incident
            Action->>DB: Update Monitor status = Down
            Action->>DB: Insert Incident (status: Investigating, severity: Major)
            Action->>Redis: Broadcast IncidentCreatedEvent to private-tenant.{id}
            Action->>Listeners: Dispatch SendIncidentCreatedAlertListener (Emails)
            Action->>Listeners: QueueWebhookForEventAction (incident.opened)
        end
    end

    Note over Target,Worker: Step 3: Service Recovers on Future Check
    Worker->>Target: HTTP GET /health (200 OK)
    Target-->>Worker: HTTP 200 (Success)
    Worker->>DB: ProcessMonitorRecoveryAction: Reset failures = 0, status = Healthy
    Worker->>DB: Update Incident (status: Resolved, resolved_at: now())
    Worker->>Redis: Broadcast IncidentResolvedEvent to private-tenant.{id}
    Worker->>Gemini: GenerateIncidentPostMortemAction (Analyze logs & write RCA)
```

---

## 4. Deep Dive: Phase by Phase Request Lifecycles

---

### Phase 1: Detection & The Anti-Flapping Threshold

When an HTTP check fails (due to a connection timeout, SSL invalidity, or non-matching status code), [`CheckMonitorJob`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Jobs/CheckMonitorJob.php) passes the [`MonitorCheckResultDTO`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/DTOs/MonitorCheckResultDTO.php) into [`ProcessMonitorFailureAction`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Actions/Incidents/ProcessMonitorFailureAction.php).

#### Why We Do Not Open an Incident Immediately
```php
// app/Actions/Incidents/ProcessMonitorFailureAction.php (Lines 50-60)
$lockedMonitor->consecutive_failures += 1;
$lockedMonitor->last_checked_at = now();

if ($lockedMonitor->consecutive_failures < $lockedMonitor->consecutive_failure_threshold) {
    // Temporary blip; threshold not yet met, keep healthy/degraded without opening an incident
    $lockedMonitor->save();

    return null;
}
```
* **Failure Count Increments**: Each failing probe increases `$lockedMonitor->consecutive_failures` by `1`.
* **The Threshold Guard**: If `threshold = 3` and this is failure #1 or #2, the system records the log entry in `monitor_check_results` and exits cleanly. **No incident is opened, no emails are dispatched, and no alarms sound.**

---

### Phase 2: Worker Stampede Defense (Redis Distributed Locks)

In a high-throughput SaaS, several workers might attempt to check the same failing service at the same moment. If 3 workers execute concurrently, a classic race condition could cause all 3 to create duplicate incident rows.

PulseForge solves this with a two-tier locking strategy:

```php
// app/Actions/Incidents/ProcessMonitorFailureAction.php (Lines 27-36)
$lockKey = sprintf('incident:monitor:%d', $monitor->id);

$incident = Cache::lock($lockKey, 10)->block(5, function () use ($monitor, $dto): ?Incident {
    return DB::transaction(function () use ($monitor, $dto): ?Incident {
        $lockedMonitor = Monitor::query()
            ->where('id', $monitor->id)
            ->lockForUpdate()
            ->firstOrFail();
```

1. **Redis Atomic Lock (`Cache::lock`)**: Prevents any other worker on any server from executing this logic for monitor `X` for 10 seconds (with a 5-second waiting queue).
2. **Database Row Lock (`lockForUpdate()`)**: Acquires an exclusive database lock on the `monitors` row inside an atomic MySQL transaction.
3. **Double-Check Lock Check**:
   ```php
   $existingIncident = Incident::query()
       ->where('monitor_id', $lockedMonitor->id)
       ->whereNull('resolved_at')
       ->lockForUpdate()
       ->first();

   if ($existingIncident !== null) {
       // Outage already acknowledged and tracked; prevent worker stampede duplication
       return $existingIncident;
   }
   ```
   If another worker just finished creating the incident milliseconds earlier, the second worker acknowledges the existing incident and gracefully exits without inserting a duplicate.

---

### Phase 3: Incident Creation & Model Lifecycle

Once the failure threshold is verified and no unresolved incident exists, the action opens the incident:

```php
// app/Actions/Incidents/ProcessMonitorFailureAction.php (Lines 78-96)
$lockedMonitor->status = MonitorStatus::Down;
$lockedMonitor->last_status_change_at = now();
$lockedMonitor->save();

$newIncident = Incident::create([
    'tenant_id' => $lockedMonitor->tenant_id,
    'monitor_id' => $lockedMonitor->id,
    'title' => sprintf('Service Outage: %s', $lockedMonitor->name),
    'status' => IncidentStatus::Investigating,
    'severity' => IncidentSeverity::Major,
    'description' => sprintf(
        'Monitor [%s] failed %d consecutive checks. Reason: %s',
        $lockedMonitor->url,
        $lockedMonitor->consecutive_failures,
        $dto->errorMessage ?? 'Unknown HTTP error'
    ),
    'started_at' => now(),
]);
```

#### Key Database Fields on `incidents`:
* `status`: Set to `IncidentStatus::Investigating` (`'investigating'`).
* `severity`: Defaults to `IncidentSeverity::Major` (`'major'`).
* `started_at`: Marked with the current timestamp.
* `resolved_at`: Starts as `NULL`. An incident remains active as long as `resolved_at IS NULL`.

---

### Phase 4: Multi-Channel Alert & Dispatch Pipeline

Immediately after `Incident::create()`, the system fires notifications across 3 isolated communication channels:

```
                  ┌───────────────────────────────┐
                  │ IncidentCreatedEvent Dispatch │
                  └───────────────┬───────────────┘
                                  │
         ┌────────────────────────┼────────────────────────┐
         ▼                        ▼                        ▼
┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│  Laravel Reverb  │    │ Queue Listener   │    │ Outbound Webhook │
│  (WebSocket)     │    │ (Email Alerts)   │    │ (HMAC Signed)    │
└────────┬─────────┘    └────────┬─────────┘    └────────┬─────────┘
         │                       │                       │
         ▼                       ▼                       ▼
  private-tenant.{id}     IncidentOpened-        QueueWebhookForEvent-
  Instant UI Red Badge     Notification           Action (Job Queue)
```

1. **Real-Time WebSocket Push**:
   `IncidentCreatedEvent::dispatch($newIncident);`
   - Broadcasts onto `private-tenant.{tenantId}` via Laravel Reverb.
   - Any engineer with the dashboard open at `/demo/realtime` sees the monitor card flash red and an active incident banner appear instantly without refreshing the page.

2. **Email Alert Dispatch**:
   [`SendIncidentCreatedAlertListener`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Listeners/SendIncidentCreatedAlertListener.php) implements `ShouldQueue`:
   ```php
   $users = $tenant->users()->get();
   if ($users->isNotEmpty()) {
       Notification::send($users, new IncidentOpenedNotification($event->incident));
   }
   ```
   - Sends formatted email alerts to all members registered to that workspace tenant.

3. **Signed Outbound Webhook**:
   ```php
   app(QueueWebhookForEventAction::class)(
       $lockedMonitor->tenant,
       WebhookEvent::IncidentOpened,
       [
           'incident_id' => $newIncident->id,
           'monitor_id' => $lockedMonitor->id,
           'title' => $newIncident->title,
           'severity' => $newIncident->severity->value,
           'timestamp' => now()->toIso8601String(),
       ]
   );
   ```
   - Pushes an outbound HTTP POST to all active webhook endpoints registered for that tenant with header `X-PulseForge-Signature: sha256=...`.

---

### Phase 5: The Incident War Room (Live Chat Workflow)

While an incident is active, engineers collaborate directly inside the incident war room:

#### 1. The HTTP Request
* **Endpoint**: `POST /demo/realtime/messages`
* **Headers**: `X-CSRF-TOKEN`, `Accept: application/json`
* **Payload**:
  ```json
  {
    "incident_id": 14,
    "message": "Investigating upstream database connection pool saturation."
  }
  ```

#### 2. Route Authorization & Tenancy Guard
In [`routes/web.php`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/routes/web.php#L100-L125):
```php
$incident = Incident::withoutGlobalScopes()->findOrFail($validated['incident_id']);
$tenant = Tenant::query()->findOrFail($incident->tenant_id);

if (! $user->is_platform_admin && ! $user->belongsToTenant($tenant)) {
    return response()->json(['error' => 'Unauthorized tenant access.'], 403);
}
```
* Ensures users cannot post messages into other tenants' incidents.

#### 3. Persistence & Broadcast
[`SendIncidentChatMessageAction`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Actions/Incidents/SendIncidentChatMessageAction.php):
```php
$chatMessage = IncidentChatMessage::create([
    'tenant_id' => $incident->tenant_id,
    'incident_id' => $incident->id,
    'user_id' => $user->id,
    'message' => trim($message),
]);

IncidentChatMessageSentEvent::dispatch($chatMessage);
```
* Persists the chat message to MySQL.
* Broadcasts [`IncidentChatMessageSentEvent`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Events/IncidentChatMessageSentEvent.php) to the private channel `tenant.{tenantId}.incident.{incidentId}`.
* Every connected engineer's screen renders the chat message in real time.

---

### Phase 6: Recovery, Auto-Resolution & AI Post-Mortem

When the monitored server recovers, the next health check returns `isSuccessful = true`. [`CheckMonitorJob`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Jobs/CheckMonitorJob.php) triggers [`ProcessMonitorRecoveryAction`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Actions/Incidents/ProcessMonitorRecoveryAction.php).

#### 1. Counter Reset & Incident Closure
```php
// app/Actions/Incidents/ProcessMonitorRecoveryAction.php (Lines 50-66)
$lockedMonitor->consecutive_failures = 0;

$openIncident = Incident::query()
    ->where('monitor_id', $lockedMonitor->id)
    ->whereNull('resolved_at')
    ->lockForUpdate()
    ->first();

if ($openIncident !== null) {
    $openIncident->update([
        'status' => IncidentStatus::Resolved,
        'resolved_at' => now(),
    ]);

    $lockedMonitor->status = MonitorStatus::Healthy;
    $lockedMonitor->save();
```
* **Consecutive failures reset to 0**.
* **Monitor status restored to `Healthy`**.
* **Incident marked `Resolved`** with `resolved_at = now()`.
* **Dispatches `IncidentResolvedEvent`** (triggers resolution email notifications and turns the dashboard badge green).

#### 2. AI Post-Mortem Generation (Google Gemini)
Immediately after incident resolution:
```php
// app/Actions/Incidents/ProcessMonitorRecoveryAction.php (Line 74)
app(GenerateIncidentPostMortemAction::class)($openIncident);
```

[`GenerateIncidentPostMortemAction`](file:///e:/PulseForge-Project-n-Documentation/PulseForge-L13/app/Actions/Incidents/GenerateIncidentPostMortemAction.php):
1. **Plan Gating**: Checks `$tenant->plan->hasAiPostMortem()`. If the workspace is on the **Free** tier, AI post-mortems are skipped.
2. **Telemetry Extraction**: Gathers the last 3 failure logs, status codes, and exact outage duration in minutes.
3. **Gemini API Call**: Dispatches a structured prompt to the Google Gemini API to analyze the failure pattern.
4. **Storage**: Writes the resulting Root Cause Analysis (RCA) directly into `$incident->post_mortem_report`.

---

## 5. Quick Reference: Incident State Machine Cheat Sheet

```
               ┌───────────────────────────┐
               │    Monitor Healthy (Up)   │
               └─────────────┬─────────────┘
                             │
                  1st & 2nd Failed Checks
                  (Under Failure Threshold)
                             │
                             ▼
               ┌───────────────────────────┐
               │     Temporary Blip        │ ◄─── Next Check Passes (No Incident)
               └─────────────┬─────────────┘
                             │
                  3rd Consecutive Failure
                  (Threshold Reached)
                             │
                             ▼
               ┌───────────────────────────┐
               │  Incident: Investigating  │ ◄─── IncidentCreatedEvent (Reverb + Email + Webhook)
               └─────────────┬─────────────┘
                             │
                     Engineers Discuss
                     in War Room Chat
                             │
                             ▼
               ┌───────────────────────────┐
               │  Incident: Identified     │ ◄─── Status updated during triage
               └─────────────┬─────────────┘
                             │
                     Service Recovers
                     (Next Check: 200 OK)
                             │
                             ▼
               ┌───────────────────────────┐
               │    Incident: Resolved     │ ◄─── IncidentResolvedEvent (Reverb + Webhook)
               └─────────────┬─────────────┘
                             │
                     Tenant on Pro/Enterprise
                             │
                             ▼
               ┌───────────────────────────┐
               │ AI Post-Mortem Generated  │ ◄─── Gemini API Root Cause Analysis
               └───────────────────────────┘
```

---

## 6. Testing Incident Lifecycles in Local Development

To simulate and observe the entire incident lifecycle in your local environment:

### Step 1: Open the Real-Time Dashboard
Navigate to `http://localhost:8080/demo/realtime` and log in with:
* **Email:** `learner.den5556@gmail.com`
* **Password:** `password`

### Step 2: Manually Trigger a Failing Check
Click the **Trigger Check** button next to any monitor configured with an unreachable URL or 500 error endpoint.

### Step 3: Observe Real-Time Transitions
1. Watch the check result appear instantly in the **Check Logs** table.
2. Once consecutive failures cross the threshold, observe the monitor card turn red and the **Incident War Room** appear.
3. Type a message in the war room chat box and observe instant delivery over Reverb WebSocket.
4. Trigger a successful check to observe automatic resolution and AI post-mortem generation!
