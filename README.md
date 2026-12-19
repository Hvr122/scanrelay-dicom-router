# ScanRelay — DICOM Router and AI Orchestrator

ScanRelay is a Python project for routing medical images from multiple hospitals to approved AI providers and returning results to the originating hospital. It explores how to decide when a study is ready, recover interrupted transfers, and prevent duplicate AI jobs.

**Status · Requirements and design.** This repository contains the project plan. Implementation and benchmarking are pending. All workloads are synthetic. ScanRelay is an engineering simulation for non-clinical use.

[Workflow](#proposed-workflow) · [Requirements](#functional-requirements) · [Capacity](#capacity-model) · [Reliability](#reliability-and-performance-targets) · [Roadmap](#implementation-roadmap)

## The first design problem

A hospital sends 400 CT images, pauses for 30 seconds, then sends 100 more. The test generator knows the final count is 500. The router sees only the images that have arrived.

| Time | Unique images received | What the router knows |
| --- | ---: | --- |
| 10:00:00 | 100 | The study has started arriving. |
| 10:00:05 | 300 | New images are still arriving. |
| 10:00:10 | 400 | The latest new image arrived at 10:00:10. |
| 10:00:30 | 400 | The study has been quiet for 20 seconds. |
| 10:00:40 | 450 | The pause ended exactly at the 30-second boundary. |
| 10:00:45 | 500 | Another batch arrived. The final count is still unknown to the router. |

The first integration assumes the hospital's picture archiving and communication system (PACS) sends neither a reliable expected count nor an end-of-study event. A quiet period can justify **readiness under a policy**. It cannot prove that every image has arrived.

The first experiment will vary the waiting period and measure two outcomes against the generator's record of arrivals. How often did processing start early? How long did a complete study wait? The test must exercise both event orders when a timer expires at the same instant as a new image arrives.

## Proposed workflow

The first demo will run in one Python process with a controllable clock, an in-memory store, a simulated receiver and a simulated AI worker. The diagram shows the intended responsibilities as the system grows. Each box can start as a module.

```mermaid
flowchart TD
    P["Hospital PACS"] -->|DICOM instances| I["Receive and deduplicate"]
    I --> S["Study record and image store"]
    S --> R{"Ready under site policy?"}
    R -->|Wait| W["Record reason and recheck"]
    W --> R
    R -->|Ready| D["Select allowed routes and freeze image list"]
    D -->|No eligible route| H["Hold for review"]
    D -->|Per destination| Q["Durable dispatch queue"]
    Q --> T["Transfer worker"]
    T -->|Partial or uncertain| X["Reconcile and retry"]
    X -->|Retry due| Q
    X -->|Exhausted| H
    T -->|All expected IDs confirmed| A["AI job queue and worker"]
    A --> O["Track and return result"]
    O -->|Result for the original study| P
```

**First demo acceptance test** — Given one synthetic study containing images A, B and C, a permitted destination and a simulated batch-end event, produce one transfer, one AI job and one traceable result. The event is a temporary test fixture. Milestone 04 removes that shortcut.

## Functional requirements

| ID | Responsibility | Required behaviour |
| --- | --- | --- |
| F01 | Hospital isolation | Identify the source site and sending application. Keep site configuration, studies, credentials and results separate even when two sources reuse a study label. |
| F02 | DICOM intake | Receive generated instances in batches, out of order or after reconnection. Group by source, Study Instance UID and series. Deduplicate by SOP Instance UID within the study and flag conflicting payloads. |
| F03 | Readiness | Track all arrivals, unique instances and eligible images separately. Require an eligible image, support site and modality timing rules, and enforce configured history requirements. Expose why a study is waiting. |
| F04 | Concurrent claims | Allow only one worker to claim a given dispatch version. Recheck the study version at claim time, freeze the exact image IDs and recover abandoned claims. Record late images without silently changing an active batch. |
| F05 | Routing | Check site subscriptions, modality and algorithm eligibility. Route to one or more approved destinations. Record a reason and send nothing when no destination qualifies. |
| F06 | Transfer | Track confirmed, failed and uncertain outcomes per instance and destination. Reconcile the expected and accepted IDs before declaring delivery. Resume partial transfers without losing prior successes. |
| F07 | AI and results | Track image delivery, AI execution and result delivery independently. Bind each job to its site, study version, algorithm and destination. Handle repeated and out-of-order callbacks. Return results only to the originating site. |
| F08 | Scheduling | Support configurable priority and normal traffic, concurrent workers, per-site limits and backpressure. Keep normal studies moving during priority bursts and prevent one site from monopolising capacity. |
| F09 | Recovery | Persist pending work across restarts. Retry transient failures with bounded exponential backoff. Pause calls to unavailable providers, isolate exhausted or invalid jobs and support authorised replay. |
| F10 | Operations | Let operators trace a study from intake through result delivery. Show queue age, current state, waiting reason, attempts, failed destination and last error. Audit configuration changes and manual recovery. |

**Example of a delivery bug** — A batch expects `A, B, C`. The receiver reports `A, B, B`. The count is three, yet C is missing. Delivery must remain incomplete, and the AI job must wait.

<details>
<summary>Open decisions and acceptance cases</summary>

- **Readiness clock.** Receive A at second 0, B at 10 and A again at 25. Check at 40 with a trial 30-second quiet period. Compare resetting on any arrival with resetting only on a new instance. Include missing history and zero eligible images.
- **Late images.** Receive C at second 45 after a possible claim. Compare creating a new version with holding for review. Preserve the original manifest and prevent stale results from replacing newer results.
- **Delivery uncertainty.** Stop a worker after a receiver accepts an image but before the acknowledgement is recorded. Test how receiver-side deduplication or reconciliation makes replay safe. Identify destinations that cannot provide sufficient evidence.
- **Storage pressure.** Simulate a full local buffer and a disconnected destination. Define when to slow intake, reject a transfer explicitly or alert an operator. Never acknowledge work that cannot be retained.
- **Site onboarding.** Add a site with a longer quiet period, a different provider and JSON-only results. Predict which modules change, then compare the prediction with the actual diff.

</details>

## Capacity model

The design workload covers **100 simulated hospitals**, **24,000 studies per day** and **2.16 TB of incoming payload per day**. All figures below are model inputs or calculations. Measured results will be reported separately.

| Traffic profile | Studies/hour | Images/hour | Images/second | Payload/hour | Inbound bandwidth |
| --- | ---: | ---: | ---: | ---: | ---: |
| Daily average | 1,000 | 181,200 | 50.3 | 90 GB | 200 Mbit/s |
| Peak hour | 3,000 | 543,600 | 151 | 270 GB | 600 Mbit/s |
| 10-minute burst, hourly equivalent | 6,000 | 1,087,200 | 302 | 540 GB | 1,200 Mbit/s |

The burst itself contains **1,000 studies, 181,200 images and 90 GB**. CT accounts for 30% of the studies and about 83% of incoming bytes, so the benchmark must track both studies and bytes.

<details>
<summary>Hospital mix, image sizes and assumptions</summary>

| Site group | Hospitals | Studies per site per day | Studies per day |
| --- | ---: | ---: | ---: |
| Large | 10 | 600 | 6,000 |
| Medium | 30 | 300 | 9,000 |
| Small | 60 | 150 | 9,000 |
| **Total** | **100** | | **24,000** |

| Modality | Share of studies | Images/study | MB/image | MB/study |
| --- | ---: | ---: | ---: | ---: |
| X-ray | 60% | 2 | 5 | 10 |
| CT | 30% | 500 | 0.5 | 250 |
| MRI | 10% | 300 | 0.3 | 90 |
| **Weighted mean** | **100%** | **181.2** | | **90** |

The model assumes one single-frame DICOM instance per image. It gives 4,348,800 images per day and 8.76 million studies over 365 days. Peak traffic is three times the daily average rate. The burst doubles the peak rate.

MB, GB and TB use decimal units. The model excludes protocol overhead, extra copies, retries and replication. Sending to multiple providers increases outbound traffic. The baseline recovery calculation assumes one destination per study.

</details>

### Outage drill

Stop all outbound transfers for 15 minutes while intake continues at 3,000 studies/hour. The backlog grows to **750 studies, 135,900 images and 67.5 GB**. Keep peak arrivals running after recovery.

To clear the queue in 30 minutes, the system must sustain 3,000 new studies/hour plus 750 queued studies divided by 0.5 hours. That requires **4,500 studies/hour** or **900 Mbit/s of outbound payload** before overhead. Verify the backlog drains, reconcile every accepted study and check for duplicate jobs.

## Reliability and performance targets

| Objective | Target | Evidence to collect |
| --- | --- | --- |
| Availability | 99.95% design objective | Define the observation window and successful service checks. Publish monitored uptime and failover results separately. |
| Sustained and burst load | 3,000 studies/hour for one hour and a separate 6,000/hour burst for 10 minutes | Record accepted and completed work, queue growth, errors, CPU, memory, disk and network use. |
| Routing latency | 95th percentile below 200 ms from readiness to recorded routing decision | Report by site and modality. Measure upload, quiet time, transfer and AI latency separately. |
| Replay correctness | Zero duplicate logical AI jobs in replay tests | Repeat messages, callbacks and worker restarts using stable job identities. |
| Data integrity | Zero silently lost accepted studies in failure tests | Reconcile each accepted study with a delivered, pending or explicitly failed record. |
| Worker recovery | Resume abandoned work within 60 seconds | Kill a worker during transfer and time the next valid claim. |
| Outage recovery | Drain the 15-minute backlog within 30 minutes | Run the outage drill above with live arrivals. |
| Fairness | Both traffic classes continue to progress | Compare median, p95 and maximum wait, oldest queued item and completion count per site and class. |

### Operational safeguards

- Use only synthetic identifiers and generated images. Keep patient data, credentials, private endpoints and proprietary source code out of the repository.
- Plan for least-privilege access, encrypted transport and storage, audit trails, redacted logs and a bounded retention period for temporary images.
- Exercise database replication, failover, backup restoration, rolling upgrades, backward-compatible messages and rollback. Verify recovery against the accepted-study record.
- Expose structured logs, metrics and distributed traces linked by a correlation ID. Build dashboards and alerts for stalled studies, retry volume, queue age and storage pressure.

Diagnostic viewing, long-term medical archiving, clinical interpretation and certification are outside the project scope.

## Implementation roadmap

The planned sequence spans roughly four to six months. Each milestone ends with a reproducible demonstration or a design decision supported by a test case.

| # | Milestone | Exit criteria |
| --- | --- | --- |
| 01 | Requirements and event traces | Document the actors, assumptions, guarantees and unanswered questions in the CT example. |
| 02 | Single-site Python prototype | Run the three-image demo with a fake receiver and AI worker. Add automated tests and continuous integration. |
| 03 | Study identity and intake | Replay duplicates and out-of-order arrivals across two sites without merging studies. |
| 04 | Readiness policy | Test just before, at and after the threshold with a controllable clock. Explain every hold or release. |
| 05 | Persistence and claims | Introduce a persistent store, race two workers, restart one and reject a stale claim. |
| 06 | Provider selection | Add a provider through a site policy. Demonstrate permitted, multiple and rejected routes. |
| 07 | DICOM delivery | Transfer generated files between local endpoints. Reconcile a partial transfer and a lost reply. |
| 08 | AI jobs and results | Fail AI after successful delivery, retry result delivery and replay an old callback safely. |
| 09 | Durable messaging | Save dispatch intent and an outbox entry atomically. Introduce RabbitMQ and test crashes before publication, after publication and before acknowledgement. |
| 10 | Failure recovery | Demonstrate retry limits, a dead-letter queue, operator replay, alerts and the recovery runbook. |
| 11 | Capacity and scheduling | Run repeatable load and outage tests. Compare scheduling policies and publish measurements with hardware and test settings. |
| 12 | Architecture review | Onboard a new site, demonstrate recovery and defend which modules should be deployed separately. |

### Scaling experiments

Grow from **1 site** for correctness to **5** for configuration, **20** for concurrency, **50** for recovery and **100** for the design load. Use **500 simulated sites** as a stretch test to locate bottlenecks. Report metadata simulations and full DICOM payload transfers separately.

Compare four workers under identical arrivals. One policy reserves three workers for priority and one for normal traffic. The other reserves two for priority and lets two shared workers prefer priority. Repeat with a burst and a slow destination. Record the trade-off between short priority waits and normal queue growth.

### Design and review process

Each feature starts with a GitHub issue describing the expected behaviour and a failure case. A pull request should include the design change, tests and evidence needed to review it.

- **High-level design (HLD)** covers component boundaries, data ownership, capacity, deployment, and success and failure sequences.
- **Low-level design (LLD)** covers class responsibilities, interfaces, state transitions, data structures and error handling. Apply SOLID through small contracts and interchangeable implementations. Introduce patterns such as Strategy or Adapter when a concrete change warrants them.
- **Architecture decision records (ADRs)** capture the problem, alternatives, decision, cost and reason to revisit it. Assess a local SQLite prototype and a shared database against the same storage contract before selecting a deployment model.
- **Verification** combines Python unit tests with pytest, contract tests, integration tests, crash and replay tests, and repeatable load tests. Record benchmark methodology, limitations and before-and-after measurements.

## DICOM references

- [Storage Service Class](https://dicom.nema.org/medical/dicom/current/output/chtml/part04/chapter_B.html) covers the scope of a successful C-STORE operation.
- [Storage conformance](https://dicom.nema.org/medical/dicom/current/output/chtml/part04/sect_B.4.html) explains why connection boundaries and message ordering cannot establish study completeness.
- [Additional Query/Retrieve attributes](https://dicom.nema.org/medical/dicom/current/output/chtml/part04/sect_C.3.4.html) includes the optional study instance count. A current count can aid reconciliation when available.
