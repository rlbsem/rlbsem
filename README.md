# Richard Butts

**Data & Analytics Engineering | MarTech | GTM & AI Systems | Enterprise Integration | Revenue Integrity**

I design and build enterprise data, analytics, integration, MarTech/GTM and AI systems for SaaS, ecommerce and multi-company operating environments. The architecture centers on governed source authority, canonical identity, stateful middleware, financial reconciliation, data activation and controlled AI decisions.

**Execution evidence:** Native AWS RDS recovery, Salesforce, Snowflake, BigQuery/dbt, Databricks Spark/Delta and scoped HubSpot readback, alongside local PostgreSQL, dbt and Qwen3 execution. The linked records distinguish native services, local engines, synthetic fixtures, public samples and simulated vendor contracts.

[Evidence Lab](#interactive-engineering-evidence-lab) · [Implementations](#engineering-implementations) · [Execution evidence](#selected-execution-evidence) · [Systems & controls](#systems-technologies-and-control-patterns) · [Technical reference](docs/engineering-reference.md)

## Interactive Engineering Evidence Lab

![Interactive engineering evidence section banner](assets/sections/interactive-lab.svg)

**[Open the Interactive Engineering Evidence Lab](https://rlbsem.github.io/enterprise-revenue-systems-lab/)** · [Lab source and reproduction](https://github.com/rlbsem/enterprise-revenue-systems-lab)

Explore **14 browser-based investigations across 24 evidence cases**. Trace source records, decisions, failures, recoveries and verification artifacts in a read-only evidence explorer.

<a href="https://rlbsem.github.io/enterprise-revenue-systems-lab/"><img src="https://raw.githubusercontent.com/rlbsem/enterprise-revenue-systems-lab/617dfe52a6fb6c64246e321c95db4aedb5ffa4d4/docs/images/integration-economics/font-fix/economics-integration-desktop.png" alt="Actual Engineering Evidence Lab interface showing enterprise integration architecture and cost decisions" width="760"/></a>

*Captured integration economics investigation from an earlier Lab version.*

**Explore by engineering focus**

- **Enterprise architecture and integration:** [Integration economics](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=economics-integration) · [Change assurance](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=estate-assurance) · [Acquisition governance](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=acquisition-governance)
- **Data and analytics:** [GA4 warehouse verification](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=warehouse-verification) · [Model correctness and performance](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=analytics-engineering)
- **Revenue and enterprise systems:** [Revenue integrity](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=revenue-integrity) · [Salesforce and Snowflake integration](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=connected-roundtrip)
- **AI and GTM systems:** [AI model release](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=release-assurance) · [Account intelligence](https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=gtm-research)

## Architecture & Engineering Portfolio

<img src="assets/capability-map.svg" width="100%" alt="Capability map of thirteen engineering implementations covering enterprise integration, revenue systems, data architecture, MarTech, GTM, and applied AI"/>

## Engineering implementations

**13 core implementations across four technical disciplines.** Native AWS application recovery is a separate verification of the Control Plane, not an additional implementation.

[Data & analytics](#data-analytics--martech-engineering) · [GTM, CRM & AI](#gtm-crm--ai-systems) · [Enterprise integration](#enterprise-integration--revenue-integrity) · [Platform governance](#platform-governance--optimization)

Each card links to source code, selected evidence and its full technical record in the [engineering reference](docs/engineering-reference.md).

### Data, Analytics & MarTech Engineering

Model correctness, source reliability, conversion integrity, migration and temporal state.

<table>
<tr>
<td valign="top" width="50%"><a href="https://github.com/rlbsem/revenue-metrics-platform"><img src="assets/projects/revenue-metrics.svg" width="100%" alt="Revenue Metrics Platform architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/revenue-metrics-platform">Revenue Metrics Platform</a></strong></p>
<p>Separate pipeline, bookings, invoicing, cash and ARR at their correct grains. SQL/dbt models reconcile source records and validate performance against complete outputs.</p>
<p><strong>Evidence:</strong> Native 15-model Snowflake synthetic fixture; 87 Python and 30 dbt tests.</p>
<p><a href="https://github.com/rlbsem/revenue-metrics-platform/blob/main/docs/evidence/snowflake/fixture/README.md">Snowflake evidence</a> · <a href="docs/engineering-reference.md#revenue-metrics-platform">Technical details</a></p></td>
<td valign="top" width="50%"><a href="https://github.com/rlbsem/first-party-measurement-assurance"><img src="assets/projects/measurement-assurance.svg" width="100%" alt="First-Party Measurement Assurance architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/first-party-measurement-assurance">First-Party Measurement Assurance</a></strong></p>
<p>Connect consent-aware browser events and durable receipts to signed contracts and payments. Model GA4 event, item, session and daily grains.</p>
<p><strong>Evidence:</strong> Native dbt-BigQuery on synthetic inputs: MERGE six rows, zero on replay; five-rowset parity. Separate public-sample SQL.</p>
<p><a href="https://github.com/rlbsem/first-party-measurement-assurance/blob/main/docs/evidence/native-dbt-bigquery/README.md">BigQuery evidence</a> · <a href="docs/engineering-reference.md#first-party-measurement-assurance">Technical details</a></p></td>
</tr>
<tr>
<td valign="top" width="50%"><a href="https://github.com/rlbsem/martech-migration-assurance"><img src="assets/projects/migration-assurance.svg" width="100%" alt="MarTech Migration Assurance architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/martech-migration-assurance">MarTech Migration Assurance</a></strong></p>
<p>Use PostgreSQL snapshot-to-WAL change capture, semantic checkpoints and guarded cutover to prevent silent data loss during migration.</p>
<p><strong>Evidence:</strong> Native CDC and 13 executed fault scenarios.</p>
<p><a href="https://github.com/rlbsem/martech-migration-assurance/blob/main/docs/evidence/postgres-cdc/report.md">CDC evidence</a> · <a href="docs/engineering-reference.md#martech-migration-assurance">Technical details</a></p></td>
<td valign="top" width="50%"><a href="https://github.com/rlbsem/martech-data-reliability"><img src="assets/projects/data-reliability.svg" width="100%" alt="MarTech Data Reliability architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/martech-data-reliability">MarTech Data Reliability</a></strong></p>
<p>Govern three independent HTTP sources through durable checkpoints, source authority, DuckDB reconciliation and a read-only operations console.</p>
<p><strong>Evidence:</strong> Executed Docker Compose outage, restart, restricted identities and isolated restore.</p>
<p><a href="https://github.com/rlbsem/martech-data-reliability/blob/main/docs/evidence/delivery/README.md">Recovery evidence</a> · <a href="docs/engineering-reference.md#martech-data-reliability">Technical details</a></p></td>
</tr>
<tr>
<td valign="top" colspan="2" width="100%"><a href="https://github.com/rlbsem/temporal-customer-audiences"><img src="assets/projects/temporal-audiences.svg" width="420" alt="Temporal Customer Audiences architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/temporal-customer-audiences">Temporal Customer Audiences</a></strong></p>
<p>Preserve business-time and knowledge-time audience decisions, then enforce current permissions, approvals and brand scope through a durable activation journal.</p>
<p><strong>Evidence:</strong> PostgreSQL/HTTP acceptance with lost-acknowledgment recovery and worker termination.</p>
<p><a href="https://github.com/rlbsem/temporal-customer-audiences/blob/main/docs/evidence/activation-assurance/README.md">Activation evidence</a> · <a href="docs/engineering-reference.md#temporal-customer-audiences">Technical details</a></p></td>
</tr>
</table>

### GTM, CRM & AI Systems

Governed CRM decisions, account intelligence, durable delivery and model release.

<table>
<tr>
<td valign="top" width="50%"><a href="https://github.com/rlbsem/customer-signal-activation"><img src="assets/projects/customer-signal.svg" width="100%" alt="Customer Signal &amp; Activation architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/customer-signal-activation">Customer Signal &amp; Activation</a></strong></p>
<p>Resolve customer identity, permission and CRM ownership; coordinate lifecycle journeys and controlled experiments with warehouse feedback.</p>
<p><strong>Evidence:</strong> Native Salesforce and Snowflake synthetic round-trip; 443 local tests.</p>
<p><a href="https://github.com/rlbsem/customer-signal-activation/blob/main/docs/evidence/connected-integration/README.md">Native integration evidence</a> · <a href="docs/engineering-reference.md#customer-signal--activation">Technical details</a></p></td>
<td valign="top" width="50%"><a href="https://github.com/rlbsem/gtm-pipeline-orchestration"><img src="assets/projects/gtm-pipeline.svg" width="100%" alt="GTM Pipeline Orchestration architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/gtm-pipeline-orchestration">GTM Pipeline Orchestration</a></strong></p>
<p>Turn dated buying signals and AI research into evidence-backed account priorities, reviewed seller actions, routing and measurable pipeline.</p>
<p><strong>Evidence:</strong> Actual Qwen3 evaluation; one separately verified native internal Salesforce Task.</p>
<p><a href="https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=gtm-research">Lab case</a> · <a href="docs/engineering-reference.md#gtm-pipeline-orchestration">Technical details</a></p></td>
</tr>
<tr>
<td valign="top" width="50%"><a href="https://github.com/rlbsem/enterprise-martech-ai-control-plane"><img src="assets/projects/martech-control-plane.svg" width="100%" alt="Enterprise MarTech / AI Control Plane architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/enterprise-martech-ai-control-plane">Enterprise MarTech / AI Control Plane</a></strong></p>
<p>Govern canonical identity, field ownership, consent and durable actions through PostgreSQL, bounded queues and independent receiver receipts.</p>
<p><strong>Evidence:</strong> 12,035 admitted synthetic actions independently reconciled; fault isolation and receiver limits measured.</p>
<p><a href="https://github.com/rlbsem/enterprise-martech-ai-control-plane/blob/main/docs/evidence/dependency-isolation/arrival-review/README.md">Load evidence</a> · <a href="docs/engineering-reference.md#enterprise-martech--ai-control-plane">Technical details</a></p></td>
<td valign="top" width="50%"><a href="https://github.com/rlbsem/enterprise-agent-runtime-evaluation"><img src="assets/projects/agent-runtime.svg" width="100%" alt="Enterprise Agent Runtime &amp; Evaluation architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/enterprise-agent-runtime-evaluation">Enterprise Agent Runtime &amp; Evaluation</a></strong></p>
<p>Evaluate actual model responses against evidence and action rules; stage releases through shadow, canary, promotion and rollback.</p>
<p><strong>Evidence:</strong> Local Qwen3-14B: 48/48 synthetic tasks per configuration; verified rollback.</p>
<p><a href="https://rlbsem.github.io/enterprise-revenue-systems-lab/?case=release-assurance">Lab case</a> · <a href="docs/engineering-reference.md#enterprise-agent-runtime--evaluation">Technical details</a></p></td>
</tr>
<tr>
<td valign="top" colspan="2" width="100%"><a href="https://github.com/rlbsem/enterprise-martech-ai-control-plane/blob/main/docs/evidence/cloud-recovery/native-application-2026-10-28/README.md"><img src="assets/projects/aws-application-recovery.svg" width="420" alt="Native AWS recovery flow: first RDS restore blocked at three intents against five receipts; later restore permitted fresh approval and independent six of six reconciliation"/></a><p><strong><a href="https://github.com/rlbsem/enterprise-martech-ai-control-plane/blob/main/docs/evidence/cloud-recovery/native-application-2026-10-28/README.md">Native AWS Application Recovery</a></strong><br/><em>Executed validation of Enterprise MarTech / AI Control Plane</em></p>
<p>Restore PostgreSQL without replaying business effects already committed downstream. Two native RDS point-in-time restores used receipt checks, fresh approvals, current consent and stale-worker fencing.</p>
<p><strong>Evidence:</strong> Earlier restore blocked at 3 intents/5 receipts; later reconciled 6/6 synthetic effects with zero duplicates in isolated Fargate tasks.</p>
<p><a href="https://github.com/rlbsem/enterprise-martech-ai-control-plane/blob/main/docs/evidence/cloud-recovery/native-application-2026-10-28/README.md">AWS evidence</a> · <a href="docs/engineering-reference.md#native-aws-application-recovery">Technical details</a></p></td>
</tr>
</table>

### Enterprise Integration & Revenue Integrity

Order-to-cash reconciliation, company-scoped integration and consolidated reporting.

<table>
<tr>
<td valign="top" width="50%"><a href="https://github.com/rlbsem/enterprise-revenue-integrity-platform"><img src="assets/projects/revenue-integrity.svg" width="100%" alt="Enterprise Revenue Integrity Platform architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/enterprise-revenue-integrity-platform">Enterprise Revenue Integrity Platform</a></strong></p>
<p>Reconcile source-owned order-to-cash events across local CRM, billing and ERP HTTP contracts. Recover uncertain writes without erasing financial discrepancies.</p>
<p><strong>Evidence:</strong> 25 adversarial cases and 65 regression tests; unresolved synthetic USD $1,500 ERP variance.</p>
<p><a href="https://github.com/rlbsem/enterprise-revenue-integrity-platform/blob/main/docs/evidence/adversarial/README.md">Adversarial evidence</a> · <a href="docs/engineering-reference.md#enterprise-revenue-integrity-platform">Technical details</a></p></td>
<td valign="top" width="50%"><a href="https://github.com/rlbsem/enterprise-acquisition-onboarding"><img src="assets/projects/acquisition-onboarding.svg" width="100%" alt="Enterprise Acquisition Onboarding architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/enterprise-acquisition-onboarding">Enterprise Acquisition Onboarding</a></strong></p>
<p>Preserve company identity, source mappings, legal-entity admission and versioned financial reporting. Separate local workload and native provider acceptance.</p>
<p><strong>Evidence:</strong> Native Databricks Spark/Delta nine-metric parity (three-company fixture), native HubSpot readback, separate local 50-company failure isolation.</p>
<p><a href="https://github.com/rlbsem/enterprise-acquisition-onboarding/blob/main/docs/evidence/lakehouse-native/2026-11-14/README.md">Databricks evidence</a> · <a href="https://github.com/rlbsem/enterprise-acquisition-onboarding/blob/main/docs/evidence/hubspot-native/2026-11-08/README.md">HubSpot evidence</a> · <a href="docs/engineering-reference.md#enterprise-acquisition-onboarding">Technical details</a></p></td>
</tr>
</table>

### Platform Governance & Optimization

Technology dependencies, change assurance, cost and capacity decisions.

<table>
<tr>
<td valign="top" width="50%"><a href="https://github.com/rlbsem/martech-estate-impact"><img src="assets/projects/estate-impact.svg" width="100%" alt="MarTech Estate Impact architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/martech-estate-impact">MarTech Estate Impact</a></strong></p>
<p>Evaluate platform retirement and consolidation across multi-company dependencies, immutable proposals, scoped reviews and fail-closed readiness gates.</p>
<p><strong>Evidence:</strong> 112 independent requirement outcomes; 144 browser checks.</p>
<p><a href="https://github.com/rlbsem/martech-estate-impact/blob/main/docs/evidence/change-assurance/README.md">Change evidence</a> · <a href="docs/engineering-reference.md#martech-estate-impact">Technical details</a></p></td>
<td valign="top" width="50%"><a href="https://github.com/rlbsem/martech-stack-economics"><img src="assets/projects/stack-economics.svg" width="100%" alt="MarTech Stack Economics architecture diagram"/></a><p><strong><a href="https://github.com/rlbsem/martech-stack-economics">MarTech Stack Economics</a></strong></p>
<p>Optimize integration routes and capacity across consent, API limits, freshness, regions and campaign surges; reconcile costs independently.</p>
<p><strong>Evidence:</strong> 1.2B synthetic annual events across eight workloads; 22 sensitivity cases, separate HTTP recovery.</p>
<p><a href="https://github.com/rlbsem/martech-stack-economics/blob/main/docs/enterprise-economics.md">Economics model</a> · <a href="docs/engineering-reference.md#martech-stack-economics">Technical details</a></p></td>
</tr>
</table>

## Selected execution evidence

![Execution evidence section banner](assets/sections/execution-evidence.svg)

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/rlbsem/martech-estate-impact/blob/main/docs/evidence/change-assurance/README.md"><img width="100%" alt="Actual local PostgreSQL enterprise change assurance console" src="https://raw.githubusercontent.com/rlbsem/martech-estate-impact/11890321d8cd6c164da236cad7896d00b6e0938e/docs/evidence/change-assurance/run-03/browser/estate-desktop.png"/></a><p><strong>Enterprise change assurance</strong><br/>Actual local PostgreSQL console; multi-company dependencies and review gates.</p></td>
<td width="50%" valign="top"><a href="https://github.com/rlbsem/enterprise-agent-runtime-evaluation/blob/main/docs/live-release-acceptance.md"><img width="100%" alt="Actual local AI model release evidence viewer" src="https://raw.githubusercontent.com/rlbsem/enterprise-agent-runtime-evaluation/eeb3ab51b10c4e2dd5aa6f01254042f5a5990b4d/docs/images/live-release/release-review-desktop.png"/></a><p><strong>AI release and rollback</strong><br/>Actual local model evaluation evidence viewer with preserved failures.</p></td>
</tr>
</table>

The screenshots show executed local synthetic workflows. For measured results, rejected cases, source records and distinct native acceptance lanes, see the [implementation and verification reference](docs/engineering-reference.md).

## Systems, technologies, and control patterns

**Enterprise platforms and business systems:** Salesforce · HubSpot · Salesforce Marketing Cloud · Marketing Cloud Account Engagement (Pardot) · Segment · Clay · LinkedIn Sales Navigator · HighLevel (GoHighLevel) · LMN · Aspire · QuickBooks · NetSuite · Google Analytics 4 (GA4) · Google Tag Manager (GTM) · Tableau · Power BI · Vapi · Dialpad · Make · n8n · Workato · Zapier

**Adobe Experience Cloud and content supply chain:** Adobe Workfront · Adobe GenStudio · Adobe Experience Platform (AEP) · Adobe Real-Time CDP · Adobe Journey Optimizer · Adobe Customer Journey Analytics · Adobe Analytics · Adobe Marketo Engage

**Content supply chain and marketing operations:** Work management · Campaign workflows · Creative request intake · Proofing and approvals · Content version governance · Brand-aligned content production · Enterprise marketing integration

**Engineering, data platforms and cloud:** Python · SQL · JavaScript / TypeScript · PostgreSQL · Snowflake · BigQuery · Databricks (Spark, Delta Lake) · Supabase · dbt · DuckDB · SQLite · FastAPI · Streamlit · Airflow · Git · GitHub Actions / CI/CD · Docker · Terraform · AWS architecture (ECS/Fargate, RDS, ECR, IAM/OIDC)

**Data architecture and integration:** Dimensional modeling · SCD Type 2 · Bitemporal data · Multi-entity architecture · Acquisition systems integration · Portfolio data consolidation · Holding-company data governance · Governed metrics · Data contracts · Schema evolution · ETL / ELT · Reverse ETL / warehouse-to-CRM activation · Incremental processing · Backfills · REST APIs · Webhooks · OAuth 2.0 · Canonical identity · Entity resolution · Source lineage

**GTM and measurement:** GTM engineering · Lead scoring and routing · SDR/AE workflow automation · Sales engagement systems · Pipeline attribution · Meta Conversions API · Google Enhanced Conversions · Offline conversion tracking · Server-side measurement

**Reliability and governance:** Source authority · Field ownership · No-Regress Logic · Stateful middleware · Idempotency · Replay safety · Retry/backoff · Exception queues · RBAC · Consent governance · Audit logging · Revenue reconciliation · Failure recovery

**AI systems:** OpenAI / LLM APIs · Anthropic Claude · Qwen local inference · llama.cpp · Model Context Protocol (MCP) · Prompt engineering · Tool/function calling · Structured outputs · LLM evaluation · Release gates · Human approval controls

**Tools execute. The control layer determines what is true.**
