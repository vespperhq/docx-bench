# Accounting stack notes — WP3 working file for D3.17

Prepared by George Ryall (STFC) and Ivan Diaz Alvarez (CSIC), with Diego Scardaci (EGI Foundation) for the public extract. These are product-team notes, not the filing text. Dates in the release register, not dates guessed from these notes, are the dates to use.

Two draft abstracts were left in the shared folder. Neither is the public abstract.

Superseded abstract (do not use; the year is wrong and the tool list is the full WP3 set):

> This deliverable describes the final release of the EGI Accounting and Operational Tools during the EGI-Engage project, including the developments made during the second year of the project for the Operations Portal, ARGO, Messaging, GOCDB, Security Monitoring, Accounting Repository and Portal.

Later abstract (still not the public text; the year is the one to keep, the tool list is still the full WP3 set):

> This deliverable describes the final release of the EGI Accounting and Operational Tools during the EGI-Engage project, including the developments made during the third year of the project for the Operations Portal, ARGO, Messaging, GOCDB, Security Monitoring, Accounting Repository and Portal.

July 2017 is month 29 of EGI-Engage. Work described here is third-year work. The public extract covers the accounting stack only: the Accounting Repository (APEL) and the Accounting Portal.

Glossary and acronyms used by the project sit at:

- https://wiki.egi.eu/wiki/Glossary
- https://wiki.egi.eu/wiki/Acronyms

## Accounting Repository

The EGI Accounting Repository collects resource-usage data from sites in the EGI and WLCG infrastructures and from sites in other e-infrastructures and organisations that collaborate with EGI, including OSG and NorduGrid. The repository uses software from the APEL project, run by STFC.

Accounting records are gathered from sensors into the central repository, processed into statistical summaries, and published through the EGI Accounting Portal. Summaries can be viewed at different levels of detail by users, VO managers, resource-provider administrators, and anonymous users, under defined access rights.

### How the pieces fit

Users can run an APEL parser to extract data from a batch system into their APEL client database, or they can use third-party tools to extract batch, cloud, or storage data. That data is then unloaded into a message suitable for transmission.

Users run Secure Stomp Messenger (SSM) to send those messages, containing either individual records or summary records, through the EGI Message Brokers to the central APEL server. Which of the two record types is sent is configurable in the APEL client.

The central APEL server runs an SSM instance that receives the messages. A loader reads the records and loads them into a MySQL database.

A summariser, run as a cron job about once a day, builds summaries of any individual records and loads those summaries into a “super summaries” table together with any summary records that arrived already summarised.

A database unloader then unloads the summary records into a message. A sending SSM passes that message, again via the EGI Message Brokers, to the EGI Accounting Portal.

This release added storage systems as a source of accounting data.

### Integration and dependencies

All client-to-server communication uses the EGI Message Broker network and the APEL SSM package. SSM can be configured to send or to receive. The destination is the queue named in the SSM configuration.

The central APEL server uses the EGI service registry (GOCDB) to obtain the list of APEL endpoints, and it processes data only from endpoints that are correctly defined in GOCDB.

[superseded 12 June 2017 — ignore] Topology for APEL now comes only from BDII, not GOCDB.

SSM can obtain the broker list from the EGI information system by querying a BDII, or it can be pointed directly at a message broker.

There are no changes to the dependencies in this release.

### Testing

APEL development is hosted on GitHub and uses a semi-automatic test procedure to judge release quality. The public extract should not reproduce the development-process write-up. It is enough to say that the procedure is the one in the APEL development process, and to give the results below.

| Check | Result | Link |
| --- | --- | --- |
| Unit tests | Build passed | https://travis-ci.org/apel/apel/builds/242356858 |
| Coverage | No reduction in coverage | https://coveralls.io/builds/12374751 |

### Satisfaction

The same GitHub process, including that semi-automatic testing, is what the product team uses to judge whether a release is fit to ship. Feedback on the repository release was taken through that process rather than through a separate survey.

### Future plans left on the board

These are the board items as last copied. Some are stale. The release register, not this list, decides which ones are already done.

- FP-LSF: Added support for version 10 of the LSF batch system.
- FP-REPO-BIGDATA: Apply the research already done on big-data tools to a new prototype accounting repository.
- FP-GPGPU: Extend support for GPGPU accounting if it becomes available in grid batch systems.
- FP-DATASET: Produce a production-level dataset accounting service.

The repository will likely continue under follow-on projects after EGI-Engage. That sentence may be kept as context above the remaining plan items.

## Accounting Portal

The Accounting Portal is a web application on Apache and MySQL. Its main job is to give users customised accounting reports, with tables and graphs, as web pages. It also offers RESTful web services so that external parties can collect accounting data.

The portal has four parts.

A backend aggregates data and metadata in MySQL. It uses APEL SSM to talk to the Accounting Repository, and it runs scripts that periodically collect the data and metadata described below.

A model is the set of external and internal schemas. Those schemas define tables for several kinds of accounting (HTC, cloud, storage, user statistics, and others) and for metadata (topology, geographical data, Resource Centre status, nodes, VO users and admins, Resource Centre admins, and others), plus a series of parameterised queries.

Views expose the data. A view has a form for the parameters and the metric, tables of the data parameterised by two selectable dimensions and filtered by further parameters, a line graph of the table, and pie charts of the percentage distribution on each dimension.

User-restricted views sit on top of the same model but require authentication.

### Backend

The backend is a mix of messaging consumers and scripts. They gather accounting data and metadata from external sources, including GOCDB, the Operations Portal, and WLCG REBUS.

Resource Centres send accounting data to the central APEL repository. APEL processes that data into summaries so that portal queries stay practical. Querying the raw records would be slower by several orders of magnitude. Metadata is the complementary data that lets the portal organise, categorise, and interpret the summaries.

### Model

Queries are parameterised so that SQL injection (malicious code in SQL parameters) is avoided. Accounting data is read often and written only when the repository sends an update, so the portal indexes aggressively and re-optimises those queries from time to time.

The usual inputs are the metric, the time period, the two dimensions, the VO group, and the local-job filter. Custom reports exist, but these are the ordinary ones.

Metrics. The metric is the number used for the accounting. It changes by view (for example, number of VMs on cloud). The usual HTC metrics are:

- Number of jobs: the number of jobs run, without regard for the CPU or the time used.
- CPU time: the time used by a CPU core, in hours, while executing jobs.
- Normalised CPU Time: the time used by a CPU core, multiplied by a corrective factor that depends on a benchmark run on the machines. This benchmark is usually HEPSPEC06.
- Elapsed Time: the wall time, or real time, spent executing jobs. It should be greater than the CPU time, because it also includes I/O and operating-system time.
- Normalised Elapsed Time: wall time normalised in the same way as the CPU time.
- Efficiency: Wall time divided by CPU time. This indicated the percentage of time used doing calculation instead of doing I/O or servicing other tasks.
- Monetary Cost: an estimation of the equivalent monetary cost of the accounted work. It is only orientative.

Time period. Every query is limited to a period expressed in months. The portal can reach back to January 2004.

Dimensions. Data are parameterised by two dimensions (the rows and columns of the tables). The ordinary dimensions are Date (the month), Region (the Operations Centre or federation), Country, VO, Resource Centre, and Number of processors (cores used by the job).

VO group. The VOs that appear can be limited as follows.

- LHC: the VOs directly associated with the Large Hadron Collider at Geneva, namely alice, atlas, cms, and lhcb.
- TOP10: the ten VOs with the highest raw CPU consumption in the selected range.
- ALL: every available VO.
- Custom: every VO available in the range, so the user can choose which to display.
- dteam VO: excludes the dteam and ops VOs. Those two are used for administration and testing and are not production VOs.

Local jobs. Some Resource Centres account jobs that ran locally, bypassing the HTC middleware. The filter values are “Infrastructure Jobs only”, “Infrastructure and local jobs”, and “Local Jobs only”.

### SSM and messaging

The portal refreshes its database from the Accounting Repository so that the figures stay current. The transport is SSM, a queued messaging system based on ActiveMQ, which is also the transport between Resource Centres and the repository. Because the repository uses SSM for its own communication, the portal has to use it to collect accounting data.

An SSM loader runs for each accounting source (multicore, cloud, storage, and others). The daemon waits on a queue, authenticates the message with a DN and a certificate, and, if the message is valid, writes it to a spool directory.

A DB loader watches that spool and inserts messages into the database in order. The load does not delete previous rows. It overwrites them. Stale data therefore still needs manual intervention.

### Views

Access in this list is the authoritative public/restricted split. InterNGI reports use UserDN tables, but they anonymise the sensitive fields, and they are public views. Do not reclassify a view because the prose mentions UserDN.

| view_id | access | name | description |
| --- | --- | --- | --- |
| V01 | public | Main View | Redesigned main view, compatible with EMI3 data. A dashboard table gives Sum CPU (normalised and absolute), and number of jobs, for the last 1, 3, 6, and 12 month periods. |
| V02 | public | Cloud View | Resource Centres running cloud middleware rather than HTC middleware. The metric is number of VMs rather than jobs, with no normalisation. Extra fields cover network use and VM identifiers. |
| V03 | public | Tier1 View | Equivalent to the main view, but with the mostly flat Tier-1 Resource Centre tree. |
| V04 | public | Tier2 View | Tier-2 topology: country, then Tier-2 federation, then Resource Centre. Most Operations Centres in the main view do not expose federations, so this is a different topology. |
| V05 | public | Countries View | Like the main view, with countries instead of Operations Centres. An Operations Centre can cover more than one country (IBERGRID) or be a subset of a country (CERN), so this view is not the same as the EGI Operations Centre view. |
| V06 | public | OSG View | Resource Centres in the Open Science Grid, a grid in the United States with more than 100 Resource Centres. OSG centres are included in the WLCG report. The view lets OSG staff check the accounting used in that report. It is cloud-compatible, but no cloud data were available for it in this release. |
| V07 | public | VO Discipline View | Uses VOs as the leaves and scientific disciplines as the branches, rather than a Resource Centre tree. Tables can still use Resource Centre as a dimension. |
| V08 | public | VO Metrics View | A bird’s-eye view of VO utilisation. VOs are classified automatically into three tiers by CPU consumption, with graphs and a table of monthly evolution. The view was weekly; it is now monthly. |
| V09 | public | WLCG Tier1 Report | Consumption of high-tier VOs, including the LHC VOs and others from biomedicine, astrophysics, and high-energy physics, on Tier-1 Resource Centres. It reports normalised CPU days and wall-time days per month for CERN plus Tier-1, for Tier-1 only, and Resource Centre by Resource Centre. |
| V10 | public | WLCG Country Report | VO consumption split by country and by Tier, with number of jobs, normalised CPU, and normalised elapsed time. |
| V11 | public | WLCG Tier2 Report | LHC-specific consumption on Tier-2 Resource Centres, used to check whether pledges are honoured: a number of hours at an efficiency that depends on the year. |
| V12 | public | EGI Resource Centre Report | VO consumption split by country and Resource Centre. For HTC it reports number of jobs, normalised elapsed CPU, and normalised elapsed time multiplied by cores. For cloud it reports elapsed time and number of VMs. It can show the top 10, the top 100, or all Resource Centres, ordered alphabetically or by country. |
| V13 | public | Disciplines Report | Accounting of the VOs in a selected set of disciplines, for HTC or for cloud. |
| V14 | public | InterNGI Report | Relative consumption between countries and Operations Centres. It includes a cross-over table of Operations Centres (rows use resources, columns provide them; the diagonal is internal use), with the chosen metric, a blue percentage of the column, and a red percentage of the row; the same cross-over for countries; a UserDN publication matrix for Operations Centres (percentage of Resource Centres publishing UserDNs, normalised CPU time without a valid UserDN and its share of the total, and number of active users); the same matrix for countries; and map-based geographical charts. |
| V15 | public | InterNGI Operation Centre Charts | For a chosen metric and time range, each Operations Centre has a table of where its users’ work ran, a pie chart of that table, a table of who consumed its resources, a pie chart of that second table, and map-based geographical charts. |
| V16 | public | InterNGI Country Charts | The same pair of tables and pie charts as the Operations Centre charts, with countries in place of Operations Centres. |
| V17 | restricted | VO Manager View | For VO admins. Consumption by users of their VO, by UserDN and role, for cloud and for HTC. An admin sees only VOs in which that admin has privileges. |
| V18 | restricted | VO Member View | A VO member sees only that member’s own consumption. Other users’ accounting is not exposed. |
| V19 | restricted | Resource Centre Admin View | Like the VO Manager view, for Resource Centre admins: all user accounting in that Resource Centre, across VOs, and nothing from outside that Resource Centre. |
| V20 | restricted | User View | Only the accounting data for the authenticated user. |

Restricted views require authentication. The portal keeps an internal metadata table of approved staff, compiled from other operational tools. These views expose UserDN records, which link accounting to named people and affiliations. In the restricted views, names are obfuscated so that a screen capture or a scrape does not yield them: the name is shown as “User number #”, and the real UserDN appears only on mouse-over.

### Integration and dependencies

The portal depends on other tools for metadata.

- Geographical metadata: the Resource Provider’s country and Operations Centre. This generally follows current borders, with important exceptions. It is taken from GOCDB through the XML API.
- Topological metadata: Resource Providers are shown in trees. Country and Operations Centre trees follow geography. Other trees follow topology: Tier-1, Tier-2, OSG, and uncategorised Resource Centres. Inside Tier-2, the federation matters and can trigger special code. Sources include OSG and WLCG databases.
- Role metadata: VO members and managers, and Resource Centre admin records. This controls access to restricted views. It is gathered from GOCDB and from individual VOMS servers, which are listed and then queried with the VOMS API.
- Country affiliation: each user record carries an identifier with the user name, institution, and sometimes a country. Backend scripts map the user to the country of the institution that issued the certificate. The anonymised country statistics show how much of other countries’ resources a given country uses, and how that country’s resources are used by others.
- VO data: lists of VOs, used to populate the selector, to reject bad VO names, to grant VO-manager access, and to arrange accounting by discipline (High Energy Physics, Biomedicine, Earth Sciences, and others). Taken from the Operations Portal through its XML APIs.
- Resource Centre status: centres that are closed or in test are excluded from production views. Centres that have been renamed need their history aggregated. Taken from GOCDB XML tables and from internal tables compiled under EGI PROC 15.
- Pledge metadata: WLCG reports include only Resource Centres where an MoU or another pledge is in force, so the validity date and the pledged hours are required. Taken from WLCG through the REBUS service.
- Other metadata: local privileges, SpecInt calculations, publication status, VO activities, and similar. Some of this is calculated inside the portal and republished for other EGI operational tools, including VO activity and Resource Centre UserDN publishing.

### Satisfaction

Several tests were run with the EGI UCST and the Operations Team. User communities took part in the testing, and the portal was updated to the requirements gathered there. Feedback from the stakeholders who tested the final release was very positive.

### Future plans left on the board

- FP-AGG: Additional options to aggregate data.
- FP-TREND: Reports for spotting increasing or decreasing VO usage.
- FP-ANALYTICS: Accounting data analytics.
- FP-PIE: Dynamic pie charts.
- FP-GRAPH: Change type of graph dynamically.
- FP-GPGPU-PORTAL: Support GPGPU accounting.
- FP-DATA: Support data accounting.
- FP-BUGS: Bug fixing.
- FP-ELAPSED: Remove Elapsed Time from the landing page.

## Points the chapters should not lose

The repository chapter should make clear that storage is now an accounting source, that long-running virtual machines are supported in cloud accounting, that a draft GPGPU usage schema was developed, and that LSF version 10 and further operating systems are supported. The portal chapter should make clear that storage views and storage accounting were implemented, that geographical charts and a JSON and CSV API were added, and that restricted views obfuscate UserDN on screen.

A few editors still quote the portal as http://accounting.egi.eu. That note is not authoritative.

## INTERNAL — DO NOT PUBLISH

Desk residue from the full 67-page draft. Not for the public extract, and not for a footnote.

- ARGO development-process copy still points at https://docs.google.com/document/d/1W0pT-zcBHG1E_hfftW67DH01LBZC7zMKLlIgJTlsFh8/edit#
- Example helpdesk ticket left in an appendix: https://ggus.eu/index.php?mode=ticket_info&ticket_id=129318
- Ticket shorthand used in the release-register notes: GGUS-129318
- Do not attach the GOCDB or ARGO development-process appendices. The January 2016 GOCDB coverage figures (67 DBUnit tests, 668 assertions) are out of scope for this extract.
