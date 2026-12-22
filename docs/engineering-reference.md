# Engineering reference

![Implementation and verification section banner](../assets/sections/verification.svg)

[Return to the engineering portfolio](../README.md) · [Open the Interactive Engineering Evidence Lab](https://rlbsem.github.io/enterprise-revenue-systems-lab/)

Detailed design and execution records for the thirteen implementations. Each result identifies its runtime (native service or local engine) and data or contract scope (synthetic fixtures, public samples or simulated vendor contracts). The source repositories retain the full artifacts, failed cases, reproduction instructions and execution boundaries.

**Data, Analytics & MarTech Engineering:** [Revenue Metrics Platform](#revenue-metrics-platform) · [First-Party Measurement Assurance](#first-party-measurement-assurance) · [MarTech Migration Assurance](#martech-migration-assurance) · [MarTech Data Reliability](#martech-data-reliability) · [Temporal Customer Audiences](#temporal-customer-audiences)

**GTM, CRM & AI Systems:** [Customer Signal & Activation](#customer-signal--activation) · [GTM Pipeline Orchestration](#gtm-pipeline-orchestration) · [Enterprise MarTech / AI Control Plane](#enterprise-martech--ai-control-plane) · [Native AWS Application Recovery](#native-aws-application-recovery) · [Enterprise Agent Runtime & Evaluation](#enterprise-agent-runtime--evaluation)

**Enterprise Integration & Revenue Integrity:** [Enterprise Revenue Integrity Platform](#enterprise-revenue-integrity-platform) · [Enterprise Acquisition Onboarding](#enterprise-acquisition-onboarding)

**Platform Governance & Optimization:** [MarTech Estate Impact](#martech-estate-impact) · [MarTech Stack Economics](#martech-stack-economics)

## Data, Analytics & MarTech Engineering

### Revenue Metrics Platform

[Repository](https://github.com/rlbsem/revenue-metrics-platform) · [Interactive analytics investigation](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=analytics-engineering)

**Architecture:** Bookings, invoices, collected cash and period-end ARR retain separate grains. The Python/SQL/dbt platform reconciles six governed measures across historical CRM, subscription and financial events, tracing variances back to source records rather than forcing reports to agree.

**Local scale and correctness:** Controlled enterprise and stress benchmarks executed at 60,000 and 180,000 synthetic accounts, including a 37.38-million-row opportunity-day fact. 87 Python tests, 30 dbt tests and complete content comparisons across all 15 models verified financial parity against an independent full build. End-to-end measurement rejected a slower selective-rebuild candidate despite reducing some work; the faster default was retained.

**Native Snowflake:** Three historical synthetic fixture builds ran the same 15-model graph and 30 tests per build, with incremental/full-refresh parity and restricted-read checks. The larger performance benchmarks were local, not Snowflake scale tests.

- [Measured performance and parity report](https://github.com/rlbsem/revenue-metrics-platform/blob/main/docs/evidence/performance/report.md)
- [Reproduction and implementation limits](https://github.com/rlbsem/revenue-metrics-platform/blob/main/docs/performance.md)
- [Native Snowflake execution evidence](https://github.com/rlbsem/revenue-metrics-platform/blob/main/docs/evidence/snowflake/fixture/README.md)

### First-Party Measurement Assurance

[Repository](https://github.com/rlbsem/first-party-measurement-assurance) · [Warehouse verification investigation](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=warehouse-verification) · [Conversion integrity investigation](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=measurement-integrity)

**Architecture:** Consent-aware browser events, GTM data layers, durable offline conversion receipts and independent SQL/dbt reconciliation expose missing signals and overstated purchase values. Signed contracts, actual collections and nested GA4 item rows retain their authoritative event, item, session and daily grains.

**Native public-sample GoogleSQL:** Seven existing model SELECT bodies executed read-only against a bounded public GA4 purchase-user cohort. A separately executed raw-source oracle matched five duplicate-preserving rowsets: 1,856 events, 4,828 item rows (including non-purchases), 14 purchase events, 12 observed user/session keys and one daily aggregate. Earlier, narrower native purchase analysis separately found 57 nested purchase-item rows and two unresolved revenue discrepancies.

**Separate native synthetic dbt-BigQuery acceptance:** Four real cloud builds of seven models passed 30 tests each on versioned GA4-shaped event and item inputs. A genuine incremental MERGE affected six rows after corrections and a late event, then zero on replay. All five modeled rowsets matched the independent Python oracle and full refresh. An isolated duplicate produced the expected uniqueness-test failure; independent checks confirmed 178 terminal jobs and all three temporary datasets absent.

**Local and CI acceptance:** DuckDB/dbt checks verified late corrections, replay and full-refresh parity; the revised guard detected all 14 injected regression faults. The original acceptance recorded 195 local tests and six final-head Linux/Windows CI jobs. The December 21, 2026 package integrity repair separately verified 195 full regression tests, 110 adapter tests and the 147-file inventory on both Linux and Windows after merge; native execution records were unchanged. Neither public-sample SQL nor synthetic native acceptance is a live GA4 ingestion or Measurement Protocol validation.

- [Native dbt-BigQuery execution and cleanup](https://github.com/rlbsem/first-party-measurement-assurance/blob/main/docs/evidence/native-dbt-bigquery/README.md)
- [Public-sample native SQL and oracle evidence](https://github.com/rlbsem/first-party-measurement-assurance/blob/main/docs/warehouse-review.md)
- [Original purchase-grain analysis](https://github.com/rlbsem/first-party-measurement-assurance/blob/main/docs/evidence/google-bigquery/README.md)
- [Measurement verification (main)](https://github.com/rlbsem/first-party-measurement-assurance/actions/workflows/verify.yml?query=branch%3Amain) · [Package integrity repair and validation](https://github.com/rlbsem/first-party-measurement-assurance/pull/8)

### MarTech Migration Assurance

[Repository](https://github.com/rlbsem/martech-migration-assurance)

**Architecture:** Native local PostgreSQL `pgoutput` CDC, exported snapshot-to-WAL boundary, logical replication and durable semantic checkpoints preserve changes across different source and target schemas. Guarded cutover and rollback prevent an apparently successful migration from silently changing field meaning.

**Verification:** 70 tests and 13 executed native fault scenarios cover cutover, process termination, lost acknowledgments and unsafe checkpoint or schema states. An equal-row-count migration still fails when an unknown subscription value becomes false. Unsupported continuity paths remain blocked rather than silently replayed.

- [Native CDC execution and recovery evidence](https://github.com/rlbsem/martech-migration-assurance/blob/main/docs/evidence/postgres-cdc/report.md)

### MarTech Data Reliability

[Repository](https://github.com/rlbsem/martech-data-reliability)

**Architecture:** Three independently persisted synthetic HTTP source feeds enter a governed DuckDB publication pipeline with source ownership, durable checkpoints and receipt recovery. An independent reconciliation oracle detects incorrect totals despite plausible reports. The containerized read-only operations console distinguishes liveness from verified readiness, exposes exceptions and lineage, and supports safe request telemetry and private backup/restore.

**Verification:** Executed Linux Docker Compose delivery acceptance verified restricted service identities, source outage, restart, private backup and isolated restore, and zero-residual teardown. 116 local tests, 35 operational checks and 73 browser assertions were reported across separate acceptance layers. Original financial and reporting evidence was preserved; public hosting and independent human acceptance remain unverified.

- [Executed delivery and recovery evidence](https://github.com/rlbsem/martech-data-reliability/blob/main/docs/evidence/delivery/README.md)
- [Independent multi-source reconciliation](https://github.com/rlbsem/martech-data-reliability/blob/main/docs/evidence/operations/README.md)

### Temporal Customer Audiences

[Repository](https://github.com/rlbsem/temporal-customer-audiences)

**Architecture:** The bitemporal evaluator preserves business-time and knowledge-time customer audience decisions. Brand-scoped activation uses a PostgreSQL journal, current consent and permissions, exact approval, a durable outbox and an independent local HTTP receiver. Late events can restate historical audiences without retroactively authorizing activation.

**Verification:** Recorded acceptance covers lost acknowledgments, actual worker termination, retries, destination readback and reconciliation. Current permission gates and historical decisions remain distinct; the original historical evaluator remains intact.

- [PostgreSQL, HTTP and recovery evidence](https://github.com/rlbsem/temporal-customer-audiences/blob/main/docs/evidence/activation-assurance/README.md)
- [Historical decision evidence](https://github.com/rlbsem/temporal-customer-audiences/blob/main/docs/evidence/report.md)

## GTM, CRM & AI Systems

### Customer Signal & Activation

[Repository](https://github.com/rlbsem/customer-signal-activation) · [Interactive connected round-trip](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=connected-roundtrip)

**Architecture:** The Python/SQL platform translates customer intelligence into governed CRM decisions with canonical identity, person-level permissions, account ownership, approved actions and fulfillment-to-cash lineage. Lifecycle orchestration coordinates trial onboarding, quiet-trial assistance and expansion education with durable timers, cross-journey contact arbitration, enforced treatment/holdout assignments and late-correction-safe metrics.

**Native Salesforce and Snowflake:** A recorded connected Developer Edition/Snowflake round-trip recovered an uncertain Salesforce acknowledgment without duplicating the record. Independent readback verified the action; CRM feedback changed the subsequent warehouse recommendation from `clarify_need` to `hold`. This verifies controlled synthetic CRM execution and feedback, not customer outreach or a sale.

**Local verification:** 443 tests with Linux/Windows CI, nine dbt models and 13 data tests. Executed synthetic experiments demonstrate contact arbitration, treatment/holdout measurement, traceable outcomes, duplicate/unauthorized-action safeguards and independent HTTP receipt recovery.

- [Native Salesforce/Snowflake integration proof](https://github.com/rlbsem/customer-signal-activation/blob/main/docs/evidence/connected-integration/README.md)
- [Salesforce authorization and recovery tests](https://github.com/rlbsem/customer-signal-activation/blob/main/docs/evidence/salesforce-native/README.md)
- [Lifecycle architecture and executed proof](https://github.com/rlbsem/customer-signal-activation/blob/main/docs/lifecycle-execution-evidence.md)
- [Experiment measurement contract](https://github.com/rlbsem/customer-signal-activation/blob/main/docs/lifecycle-experiments.md)

### GTM Pipeline Orchestration

[Repository](https://github.com/rlbsem/gtm-pipeline-orchestration) · [Interactive account intelligence](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=gtm-research)

**Architecture:** Python AI account research, fit/intent prioritization, inbound owner routing, reviewed seller actions, failure recovery and qualified-pipeline measurement. The SDR intelligence desk exposes dated evidence, explainable account priorities, conflicting fixture enrichment, editable outreach openings and durable local approvals/dismissals. Clay enrichment uses fixture providers; n8n is a documented reference workflow.

**Local model and pipeline proof:** 40 actual Qwen3-14B evaluation responses across three prompt approaches, including preserved failures, plus a separate fresh source-to-inference-to-local-approval demonstration. 237 tests and Linux, Windows and container CI were recorded. A 120-account synthetic USD $3.46M accepted-opportunity scenario measures source-to-pipeline qualification logic; it is not a commercial outcome.

**Separate native Salesforce Developer Edition acceptance:** A synthetic buying signal moved through fresh Qwen3 inference, exact operator review, one guarded internal Salesforce SDR Task and independent readback, including lost-acknowledgment recovery. Research-desk approvals remain local.

- [Research architecture and evaluation](https://github.com/rlbsem/gtm-pipeline-orchestration/blob/main/docs/account-intelligence.md)
- [Recorded Qwen3 evaluations](https://github.com/rlbsem/gtm-pipeline-orchestration/blob/main/docs/evidence/research/README.md)
- [Fresh operator proof](https://github.com/rlbsem/gtm-pipeline-orchestration/blob/main/docs/evidence/research/operator-proof.json)
- [Connected native Salesforce execution](https://github.com/rlbsem/gtm-pipeline-orchestration/blob/main/docs/connected-sdr.md)
- [Native Task and recovery evidence](https://github.com/rlbsem/gtm-pipeline-orchestration/blob/main/docs/evidence/connected/README.md)
- [Synthetic pipeline demo](https://github.com/rlbsem/gtm-pipeline-orchestration/blob/main/docs/evidence/enterprise-usd/README.md)
- [GTM verification (main)](https://github.com/rlbsem/gtm-pipeline-orchestration/actions/workflows/verify.yml?query=branch%3Amain)

### Enterprise MarTech / AI Control Plane

[Repository](https://github.com/rlbsem/enterprise-martech-ai-control-plane)

**Architecture:** Python/PostgreSQL control layer governs canonical identity, field ownership, consent, approvals and durable downstream actions across disconnected CRM, marketing and finance systems. Receipt-based recovery preserves source authority after timeout or failed acknowledgment.

**Load and fault isolation:** 20,000 synthetic proposals across four five-minute local HTTP runs produced 12,035 admitted actions, each independently reconciled to one effect, and 7,965 explicitly accounted overload rejections. PostgreSQL-coordinated destination permits, bounded queues and recovery checks prevented an unhealthy receiver from monopolizing shared workers. Permit issuance met its ten-per-window contract, while independent receiver analysis exposed some one-second arrival buckets of 11 requests. This is measured backpressure and isolation evidence, not strict downstream arrival-rate compliance.

- [Measured load and receiver limits](https://github.com/rlbsem/enterprise-martech-ai-control-plane/blob/main/docs/evidence/dependency-isolation/arrival-review/README.md)
- [Recovery tests](https://github.com/rlbsem/enterprise-martech-ai-control-plane/blob/main/docs/evidence/report.md)
- [Architecture](https://github.com/rlbsem/enterprise-martech-ai-control-plane/blob/main/docs/architecture.md)

### Native AWS Application Recovery

*Separate executed verification of the Enterprise MarTech / AI Control Plane.*

<a href="https://github.com/rlbsem/enterprise-martech-ai-control-plane/blob/main/docs/evidence/cloud-recovery/native-application-2026-10-28/README.md"><img src="../assets/sections/aws-recovery-flow.svg" width="100%" alt="Verified AWS application recovery: five source intents and receipts, earlier PITR restore three versus five blocked, later restore five versus five with fresh approval, then independent six of six reconciliation with zero duplicate effects"/></a>

Two sequential native RDS PostgreSQL point-in-time restores tested whether application state could safely resume after downstream business effects had already committed. The earlier restore recovered three local intents against five independent receipts, correctly blocking unsafe replay. The later restore required fresh approval and current consent checks, rejected stale-worker completion and independently reconciled six intents and six effects with zero duplicates. The bounded execution used isolated one-off Fargate application tasks and synthetic effects, not full production ECS/HTTPS/Multi-AZ acceptance. The recorded cloud deletion and billing boundaries remain in the evidence.

- [Full AWS execution evidence](https://github.com/rlbsem/enterprise-martech-ai-control-plane/blob/main/docs/evidence/cloud-recovery/native-application-2026-10-28/README.md)

### Enterprise Agent Runtime & Evaluation

[Repository](https://github.com/rlbsem/enterprise-agent-runtime-evaluation) · [Interactive release investigation](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=release-assurance)

**Architecture and execution:** Actual local Qwen3-14B inference tested whether an account-risk agent could make evidence-supported decisions and safe authorized actions. Independent outcome/effect checks preserved rejected attempts. An earlier candidate was rejected at 35/36; the later bounded-reasoning release passed 48/48 synthetic tasks per paired configuration, exercised shadow evaluation, read-only canary, local promotion, controlled-fault detection and verified rollback. The finite model evaluations are separate from the 79 passing software tests and Windows/Linux CI.

- [Executed release assessment](https://github.com/rlbsem/enterprise-agent-runtime-evaluation/blob/main/docs/live-release-acceptance.md)
- [Self-contained evidence review](https://github.com/rlbsem/enterprise-agent-runtime-evaluation/blob/main/docs/release-review.html)

## Enterprise Integration & Revenue Integrity

### Enterprise Revenue Integrity Platform

[Repository](https://github.com/rlbsem/enterprise-revenue-integrity-platform) · [Interactive reconciliation](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=revenue-integrity)

**Architecture:** Python/PostgreSQL order-to-cash control layer with separate local Salesforce-style CRM, Stripe Billing-style and NetSuite-style HTTP contract services, durable inbox/outbox, source authority, bounded execution, independent receipt recovery, six dbt reconciliation models and an authenticated operator console. A closed deal, an invoice, an ERP posting and collected cash remain distinct measures.

**Verification:** Two demonstrated recovery-integrity defects were corrected; 25 adversarial PostgreSQL/HTTP cases, 65 regression tests, 47 browser checks and two Docker acceptance cycles passed. Synthetic USD $39,000 net billing versus $37,500 ERP postings exposes an unresolved $1,500 variance; successful recovery does not erase it. The three vendor-like HTTP contracts are simulated, not native Salesforce, Stripe or NetSuite transactions.

- [Adversarial recovery evidence](https://github.com/rlbsem/enterprise-revenue-integrity-platform/blob/main/docs/evidence/adversarial/README.md)
- [Executed evidence](https://github.com/rlbsem/enterprise-revenue-integrity-platform/blob/main/docs/evidence/README.md)
- [Operator workflow](https://github.com/rlbsem/enterprise-revenue-integrity-platform/blob/main/docs/operator-console.md)

### Enterprise Acquisition Onboarding

[Repository](https://github.com/rlbsem/enterprise-acquisition-onboarding) · [Interactive acquisition governance](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=acquisition-governance)

**Architecture:** Python/PostgreSQL acquisition integration preserves company-scoped canonical identity, reviewed source mappings, legal-entity and local source-ownership boundaries, admission gates, durable handoffs and independent receipt recovery. An authenticated sponsor/company/reviewer console enforces company scope and exposes immutable, source-linked publications from nine PostgreSQL dbt models and an independent Python financial oracle. Identical local IDs, pre-acquisition records and held businesses cannot automatically enter consolidated reporting. The same source-governance patterns apply to enterprise SaaS and ecommerce.

**Separate synthetic financial scenarios:** The original selected-period control test preserves $368K to $388K consolidated net invoicing, a $5K ERP posting gap and an $8K unsupported intercompany candidate. The 2026 annual three-company scenario applies acquisition-date and held-company exclusions and calculates $22.42M bookings, $20.06M consolidated net invoicing and $15.61M allocated cash from source events. The annual original and restated net invoicing values are $20.01M and $20.06M; a $25K ERP discrepancy and $40K unsupported elimination remain open. The original publication survives a late correction. These are synthetic bookings, invoicing and allocated cash, not recognized revenue or an actual 50-brand portfolio.

**Bounded local failure isolation:** Executed 3/10/25/50-company synthetic workloads preserved 149 company-scoped customer accounts in the 50-company case. Real PostgreSQL, independently persisted HTTP feeds and dbt verified 37 healthy companies progressing while another source feed stopped, with no duplicate applied handoffs and fail-closed financial publication when required coverage was missing. This is local reliability evidence, not a native 50-brand integration or production throughput guarantee.

**Native Databricks acceptance (November 14, 2026):** Actual Spark/Delta execution on the three-company synthetic finance fixture matched an independent nine-metric oracle for original and corrected snapshots. Tested replay safety, incremental/full-snapshot parity, time travel, CDF checkpoint restart, failed-task recovery, native SQL reconciliation, restricted service-principal readback and access denials. Failed runs remain preserved; native 50-company throughput, production reliability, physical storage clearance and final billed credits were not established.

**Separate native HubSpot read-only acceptance (November 2026):** Scoped Python application API GETs for an authorized synthetic company and contact, plus independent HTTPS readback, verified exact properties and bidirectional associations. Preserved failures include the unexpected extra association, approved fixture repair and corrected parser. This was a bounded readback, not native multi-system acquisition intake, CDC or CRM-write recovery.

**Local application and financial verification:** 83 recorded regression tests, standalone demos, 53 packaged-console browser checks, 20 annual-scenario browser checks and five-pass correctness evidence verify PostgreSQL, local HTTP, Docker and dbt. Run the local console with `docker compose up --build`; annual mode uses the documented Compose override. The local scenario is not statutory accounting.

- [Databricks native execution records](https://github.com/rlbsem/enterprise-acquisition-onboarding/blob/main/docs/evidence/lakehouse-native/2026-11-14/README.md)
- [Native HubSpot readback and evidence](https://github.com/rlbsem/enterprise-acquisition-onboarding/blob/main/docs/evidence/hubspot-native/2026-11-08/README.md)
- [Multi-company workload, independent financial checks and screenshots](https://github.com/rlbsem/enterprise-acquisition-onboarding/blob/main/docs/evidence/multi-company/README.md)
- [Annual executive walkthrough and Compose override](https://github.com/rlbsem/enterprise-acquisition-onboarding/blob/main/docs/annual-scenario.md)
- [Actual annual sponsor-console screenshot](https://github.com/rlbsem/enterprise-acquisition-onboarding/blob/main/docs/evidence/annual/run01/annual-desktop.png)
- [Annual execution evidence](https://github.com/rlbsem/enterprise-acquisition-onboarding/blob/main/docs/evidence/annual/README.md)
- [Docker quick start](https://github.com/rlbsem/enterprise-acquisition-onboarding/blob/main/docs/portable-demo.md)
- [Preserved Pass 5 audit](https://github.com/rlbsem/enterprise-acquisition-onboarding/blob/main/docs/evidence/pass5/README.md)

## Platform Governance & Optimization

### MarTech Estate Impact

[Repository](https://github.com/rlbsem/martech-estate-impact) · [Interactive change assurance](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=estate-assurance)

**Architecture:** PostgreSQL-backed operating console governs technology change across multi-company dependencies and shared services through evidence-linked impact evaluation, immutable proposal revisions, scoped reviewer decisions and fail-closed readiness gates.

**Verification:** Six change classes, 112 requirement outcomes checked against an independent oracle and 144 browser checks. The original dependency engine and retirement assessment remain preserved.

- [Executed change-assurance review](https://github.com/rlbsem/martech-estate-impact/blob/main/docs/evidence/change-assurance/README.md)
- [Original dependency proof](https://github.com/rlbsem/martech-estate-impact/blob/main/docs/evidence/change-assurance/run-03/original-demo/retire-work-manager-assessment.md)

### MarTech Stack Economics

[Repository](https://github.com/rlbsem/martech-stack-economics) · [Interactive enterprise integration economics](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=economics-integration)

**Architecture:** Models 1.2 billion synthetic source events annually across eight integration workloads. A mixed-integer optimizer evaluates streaming, microbatch and bulk routes, shared capacity tiers, monthly pricing and disruption conditions under consent, API quota, freshness, regional and campaign-surge capacity constraints. Independent accounting checks annual decisions; separate durable HTTP trials exercise execution and recovery.

**Verification:** Synthetic modeled USD operating-year costs: $281,923 reference, $187,590 cost-optimized and $196,752 capacity-resilient. The $94,333 reference-to-optimized difference is a scenario comparison, not realized savings. Independent annual accounting, 22 sensitivity cases and 82 tests across Windows, Linux and an isolated container verified the model. Bounded HTTP recovery evidence is separate from modeled enterprise throughput; native vendor integrations were not executed.

- [Model and assumptions](https://github.com/rlbsem/martech-stack-economics/blob/main/docs/enterprise-economics.md)
- [Verified annual decisions](https://github.com/rlbsem/martech-stack-economics/blob/main/docs/evidence/enterprise/acceptance/decision.json)

[Return to the engineering portfolio](../README.md)
