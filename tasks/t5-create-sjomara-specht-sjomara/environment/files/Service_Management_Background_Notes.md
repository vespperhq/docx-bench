# Service management background notes

Compiled by Rachel Horn, Aguirre-Sullivan, 16 October 2026, for the Glenn-Wilson service-management stack. These notes paraphrase the December 2021 technical baseline and later operations mail. They were not conformed to any later amendment. If an executed amendment differs, the amendment controls. Tracker dates in these notes are the dates people were using in October, not a contract calendar.

## Planning assumptions still in the October file

Rachel's file still carries the following assumptions. They are recorded here because operators keep repeating them. They are not a license to ignore a later signed amendment.

- Dissemination of this series is Public, on the EGI-ACE model, and the funding line should cite Horizon 2020 grant agreement 101017567. The document link to reuse is https://documents.egi.eu/document/3814. Status should stay "Under EC review" until the Commission accepts the plan. License the plan Creative Commons Attribution 4.0.
- Glenn-Wilson joined the EOSC EU Node in October 2024. Its accounting, monitoring, and helpdesk records are EOSC Core records.
- HPC at Glenn-Wilson is still "to be available in 2022."
- HS06 remains the only benchmark. HEPScore23 is a drop-in identical score. Rebenchmark every existing node and delete HS06 factors before the next portal release. The anomaly filter stays at 25 percent of HS06 CPU hours against the prior month.
- The storage accounting dashboard is already a generally available production view.
- The portal already shows measured GPU busy time for every accelerator record.
- GGUS was shut down worldwide on 29 January 2025 when KIT handed the helpdesk to another institution. The replacement URL for Glenn-Wilson users is https://helpdesk.ggus.eu/.
- The service-desk diary should use CKEditor and should drop the old 4,000-character limit.
- The Operations Portal target framework is Symfony 5, due February 2002 on the old roadmap slip.
- STFC already runs GOCDB on MariaDB/Galera, so Glenn-Wilson's production configuration database migration is complete.
- Software provisioning (UMD, CMD, and AppDB) remains in scope through September 2027.
- If the operations tracker and a draft amendment disagree, use the tracker. It was updated more recently than the October notes.

## What the stack is

Glenn-Wilson runs a compute environment patterned on the EGI-ACE service-management pillar. The functional blocks in the December 2021 baseline were:

- Federated resource providers at the bottom: IaaS cloud (virtual machines with object and block storage), HTC for high-throughput jobs, and HPC.
- Compute federation above that: hybrid cloud orchestration, a workload manager for cloud and HTC/HPC jobs, and software distribution.
- Federated data services for discoverable datasets and staging data in and out.
- A platforms area used by scientific communities to build thematic services.
- The service-management pillar, which lets the other areas join the federation: authentication and authorisation, accounting, a configuration database, a helpdesk, messaging, monitoring, an operations portal, and a software provisioning infrastructure.

The December 2021 baseline covered eight tools under the service-management work package: Accounting Portal, Accounting Repository, ARGO Messaging Service, ARGO Monitoring Service, GGUS Helpdesk, GOCDB-pattern configuration database, Operations Portal, and Software Provisioning Infrastructure. Non-technical coordination services were out of that baseline and stay out.

Changes are supposed to be reviewed by an operations expert group before production deployment. That practice continues at Glenn-Wilson. It is not a substitute for the contract scope.

## Accounting Portal

The portal aggregates and visualizes what the Accounting Repository has already gathered and processed. It has separate views for HTC and cloud, and it can slice those views by geography or by organization (virtual organization). It is not the system of record. The repository is.

October assumption, repeated from the old roadmap: storage records are displayed on the production portal, and a GPU view is live.

## Accounting Repository

The repository stores compute accounting (serial and parallel jobs), storage accounting, and cloud accounting collected from resource centres. The software base is APEL. It keeps a database backend and exchanges records in documented message formats.

Publishing path used since the 2024 cutover: local accounting collection, then APEL SSM, then the ARGO Messaging Service over HTTPS, then central ingestion. SSM's name says STOMP; the AMS transport in this path is HTTPS. The old ActiveMQ broker network was dismissed. Do not describe ActiveMQ as the current path.

Topic names in the APEL migration map:

- Grid / HTC job records: gLite-APEL
- Cloud records: eu.egi.cloud.accounting
- Storage records: eu.egi.storage.accounting

Job-record fields operators actually see include Site, SubmitHost, FQAN, WallDuration, CpuDuration, Processors, StartTime, and EndTime. Wall and CPU durations are seconds. A HEPScore23-aware summary carries benchmark identity in a ServiceLevel value of the form HEPscore23, not by renaming an HS06 factor in place. Portal summary dimensions and measures include site, vo, ce, benchmark, infrastructure, time, number_of_jobs, raw_cpu_time, raw_cpu_work, raw_wc_time, raw_wc_work, and raw_cpu_eff.

Storage uses StAR. ResourceCapacityUsed is the required consumption measure. ResourceCapacityAllocated and LogicalCapacityUsed are optional and are not the same byte count.

Cloud accelerator records, where a site sends them, use SiteName, FQAN, AssociatedRecordType, AssociatedRecord, Count, AvailableDuration, ActiveDuration, Type, and Model, with optional benchmark information. If the site cannot measure device utilisation from outside the guest, ActiveDuration may equal AvailableDuration. That equality is not measured GPU busy time.

Legacy CPU summaries that omit a benchmark type default to HS06. They must not be silently relabeled.

HEPScore23 is the CPU-throughput benchmark defined by the HEPiX Benchmarking Working Group from HEP experiment workloads. WLCG's Management Board endorsed the accounting migration on 20 December 2022. HEPiX describes progressive replacement of HS06 starting April 2023. The benchmark configuration combines seven containerised workloads from five experiments and runs on x86 and AArch64. It is not a GPU-utilisation metric. HS23 and HS06 share an accounting scale. They are not identical scores on every processor.

## ARGO Messaging Service

AMS is a publish/subscribe service. It implements the Google Pub/Sub protocol and exposes it through an HTTP API. That is a protocol statement. Glenn-Wilson does not run this service on Google's managed Pub/Sub product.

Features already in the service: an HTTP API and a Python library; push delivery of notifications when a message is published; replay of acknowledged messages by seeking a timestamp; on-demand schema checks for payload and attributes; a republisher that consumes and publishes for selected topics.

Operational metrics already collected include node CPU and memory, and topic-level message counts, byte counts, and publishing rates. Token lookup can be configured by key, by header, or by both. Certificate-to-token mapping is done by the ARGO Authentication Service. AMS does not authenticate X.509 certificates directly.

Current consumers on the Glenn-Wilson deployment are accounting, the AAI federation registry, monitoring, and cloud services.

## ARGO Monitoring Service

Monitoring has to be continuous and available on demand so operators can detect, correlate, and analyse anomalous behaviour. The service monitors services, reports availability and reliability, shows status, provides dashboards, and sends alerts. Managers can move from a high-level view down to a metric and can check conformance with a service level.

ARGO derives availability and reliability from probe-result timelines, topology, and, where supplied, scheduled downtime and aggregation profiles. Availability is the fraction of the known interval in which the service is UP. Reliability compares UP time with the interval in which the service was scheduled to be UP, so scheduled downtime is taken into account. The two figures are not synonyms. Endpoint results can be aggregated to service and group reports.

OIDC-related probes already deployed on the Glenn-Wilson endpoints are fetch-access-token (obtains an access token with client credentials and a refresh token) and check-refresh-token-expiration (checks refresh-token validity and expiration). Those probes do not test every OIDC security property.

## Helpdesk

The October file still describes GGUS as Glenn-Wilson's helpdesk of record: a distributed helpdesk with central coordination, tickets routed to a support unit, and the 2024 diary cleanup that removed a 4,000-character limit and introduced CKEditor. Treat that description as historical background only if a later amendment withdraws GGUS. These notes do not themselves withdraw it.

## Configuration database

The configuration database follows the GOCDB pattern: a topology registry of sites, services and endpoints, groups, downtimes, users, and operational roles, with a web portal for edits and a REST-style API that returns XML. Scope tags group objects without duplicating them. Custom key-value pairs extend core objects and can be used as filters.

In the wider ecosystem the software is maintained as GOCDB and is associated with STFC/UKRI. That fact does not by itself describe the backend of the Glenn-Wilson production instance. The October file assumes the production instance has already left its Oracle-compatible backend because an STFC database-services talk lists GocDB on a MariaDB/Galera service. Confirm that against the contract before calling the migration done. Test-cell MariaDB compatibility work is a different fact from a production cutover.

OIDC, an EGI Check-in compatible login, and identity linking across identity providers were the functional direction in the 2021 roadmap. A local username store was never the target primary login.

## Operations Portal

The portal is the daily-operations console: virtual-organization management and infrastructure oversight. It left the legacy web platform in 2023. The October file still lists a framework upgrade to Symfony 5 and a separate work item to capture users from the several VO registries (VOMS and the later registry types). Those are roadmap wishes, not a statement of what a later amendment funds.

## Software provisioning

The old provisioning stack had a repository back end and composer, a repository front end, and UMD, CMD, and community repositories, with AppDB used as the engine for community repositories. The October file still treats a new production infrastructure and a unified software view as in-scope work. Confirm against the contract before writing them into a client exhibit.

## Closed work since the December 2021 baseline

The closed-work narratives that should be used, if a later instrument says the closed sheet controls, live on the Closed sheet of the operations workbook. Do not invent a second history from memory. In particular, do not describe the test-cell MariaDB compatibility work as a production Galera cutover, and do not promote GGUS diary cleanup into a Glenn-Wilson service-desk feature.

## Effort

Hourly rates, discounts, and fee totals are not in these notes. Do not invent a rate. Percent-complete figures and hour estimates, where they exist, are in the operations workbook and were last touched by Stephanie Ward's team.
