# WORKING PAPER — NOT AN EXECUTION COPY

Technical baseline extract from D3.16
Final report on EGI Service Registry and Marketplace
Prepared for counsel’s closing file. This extract preserves passages from the 8 August 2017 deliverable that may bear on Schedule 2. It is not an outline of Schedule 2. Amendment No. 2, Section 8, states what the memorandum must contain. Passages not called for by that section are background only.

Do not treat 2017 future-plan bullets as Contract Year 2026 milestones.

## 1. Document identity (historical)

| Field | Recorded value |
| --- | --- |
| Title | Final report on EGI Service Registry and Marketplace |
| Deliverable | D3.16 |
| Date on delivery slip | 08 August 2017 |
| Activity | WP3 |
| Lead Partner | SWING |
| Document status | FINAL |
| Document link | https://documents.egi.eu/document/3030 |
| Funding | European Union Horizon 2020 programme, Grant number 654142 (EGI-Engage) |
| Project lifetime stated in the executive summary | March 2015 – August 2017 |
| Licence notice | Creative Commons Attribution 4.0 International License. Material by Parties of the EGI-Engage Consortium. |

Document log (historical; not the approval block for any 2026 schedule):

| Issue | Date | Comment | Author/Partner |
| --- | --- | --- | --- |
| v.1 | 14 July 2017 | Full draft ready for internal review | Diego Scardaci/EGI F.-INFN |
| v.2 | 17 July 2017 | Added section on Open IRIS, review and editing | Dean Flanders / SWING |
| v. 3 | 25 July 2017 | Document updated according to the reviewers’ comments | Diego Scardaci/EGI F.-INFN |
| FINAL | 9 August 2017 | Final version | (blank in the source table) |

Delivery slip names, for provenance only: From Diego Scardaci (EGI F.-INFN/JRA1), 14 July 2017. Moderated by Malgorzata Krakowian (EGI Foundation). Reviewed by Yannick Legre, Małgorzata Krakowian, and Jan Bot. Approved by AMB and PMB.

## 2. What the Marketplace was for

The EGI Marketplace was described as the platform where an ecosystem of EGI-related services, delivered by EGI providers and partners, could be promoted, discovered, ordered, and accessed. The activity ran for the project lifetime (March 2015 – August 2017).

Work proceeded from a concept definition, to a technology assessment, to two prototypes, to a technical architecture (workflows, data model, and customisations), and then to the Marketplace as a tool to automate service order management in relation to the EGI Integrated Management System (IMS). A Service Design and Transition Package (SDTP) was created for evaluation, design, delivery, and transition planning.

The production path taken after the prototypes was to enhance the PrestaShop-based prototype toward production, including beta under EGI IMS. Open IRIS was not selected for the EGI Marketplace.

The closing sentence of the executive summary looked ahead to the European Open Science Cloud (EOSC): the Marketplace was expected to facilitate discovery, order, and access of a large set of services. That sentence is 2017 aspiration, not a Contract Year 2026 milestone.

## 3. Benefits matrix (copy statements verbatim)

Stakeholder columns: End-users (scientists, researchers, etc.); Resource providers; Service providers. A blank cell means the source table did not mark that stakeholder.

| Benefits | End-users | Resource providers | Service providers |
| --- | --- | --- | --- |
| Ensure efficient resource usage at the institutional, national, and international level. | | Yes | |
| Allow cost sharing with accounting, billing, and enabling of fair usage of resources. | Yes | Yes | Yes |
| Facilitate resource discovery at the institutional and inter-institutional level. | Yes | | |
| Facilitate service order and access. | Yes | | |
| Allow researchers and institutions to focus on value creation as opposed to maintaining redundant resources. | | | Yes |
| Researchers can discover expertise that can be tapped into based on usage of resources registered. | Yes | | |
| Remove administrative burdens from technology platforms allowing them to focus on technology delivery. | | | Yes |
| Increase competitiveness by providing a low cost of entry to expensive technologies for small academic institutions and businesses. | Yes | | |
| Facilitate inter-disciplinary research by providing access to technologies typically considered outside of a particular field. | Yes | | |
| Avoid re-developing the same solution (tool duplication). | | | Yes |
| Provide opportunities for collaborative improvements of services and resources. | | Yes | Yes |
| Possible reduce costs by facilitating complex application implementation and integration (e.g. issuing of persistent identifiers, providing links between resources and services). | | | Yes |

The last benefit statement is ungrammatical in the source (“Possible reduce costs”). It is recorded here as printed.

## 4. Technology assessment and the production choice

Solutions considered: AppDB, GOCDB, FIWARE Marketplace Generic Enabler, Open IRIS, PrestaShop, and WooCommerce / WordPress. They were grouped as (i) EGI tools that could be extended (GOCDB and AppDB), (ii) technologies supported by other initiatives (Open IRIS and FIWARE), and (iii) generic web tools (WooCommerce, WordPress, PrestaShop).

Assessment factors included adequacy against requirements, licence and support cost, expertise inside the EGI collaboration, and the size of each tool’s user base.

Two prototypes were built, one on PrestaShop and one on Open IRIS, to compare features. Both covered the then-current specifications. The choice between them turned on long-term sustainability, availability of expertise, and ready-to-use features. The production path selected was the PrestaShop prototype. Open IRIS was not selected for the EGI Marketplace. It was retained as a tool for instrument and resource management.

Prototype URLs recorded in the exploitation table:

- PrestaShop prototype: http://marketplace.egi.eu/
- Open IRIS prototype: http://egi-iris.stfc.ac.uk/ (recorded in D3.16 as the Open IRIS prototype URL; if a later instrument does not call for URLs, do not invent a replacement)

## 5. Data model — hierarchy

The Marketplace data model reflects the EGI service catalogue. It is a three-level hierarchy:

1. Service areas (categories in the Marketplace).
2. Services (sub-categories).
3. Service options (what the customer can order).

Each service is linked to one or more providers.

### 5.1 Seven-area catalogue (exploitation table — use this if the amendment says so)

| Service area | Services |
| --- | --- |
| Compute | Cloud Compute, Cloud Container Compute and High-Throughput Compute |
| Storage | Online Storage, Archive Storage |
| Data | Data transfer, Content Distribution |
| Operations | Configuration Database, Service Monitoring |
| Security | Check-in, Attribute Management |
| Training | Training Infrastructure, FitSM |
| Applications | Applications on Demand |

### 5.2 Demonstrator subset — not the full catalogue

A shorter table in the demonstrator appendix listed only Compute, Storage, Data, Training, and Applications, and shortened Data to “Data transfer” (no Content Distribution). It omitted Operations and Security. Descriptions in that shorter table:

| Service area | Description in the demonstrator subset |
| --- | --- |
| Compute | Services for processing data supporting different computing models |
| Storage | Services for storing/retrieving files |
| Data | Services for moving or distributing data |
| Training | Services for skills development |
| Applications | Applications for researchers and innovators |

That subset is not the catalogue to restate if the amendment directs use of the seven-area list.

### 5.3 Customer / user profile attributes

Source column is the system that supplies the attribute.

| Attributes | From | Mandatory/Optional |
| --- | --- | --- |
| Name | CheckIn service | Mandatory |
| Surname | CheckIn service | Mandatory |
| e-mail | CheckIn service | Mandatory |
| Display name | CheckIn service | Mandatory |
| EGI unique identifier | CheckIn service | Mandatory |
| Country | Marketplace | Mandatory |
| Institution | Marketplace | Mandatory |
| Department | Marketplace | Mandatory |
| Departmental web page | Marketplace | Optional |
| Linkedin profile | Marketplace | Optional |
| ResearchGate profile | Marketplace | Optional |
| Supervisor name | Marketplace | Optional |
| Supervisor profile | Marketplace | Optional |

Additional information gathered for order management (not the same table as the profile attributes above):

| Attributes | Note |
| --- | --- |
| Customer type (single user, research group/community/project/private company) | Customer classification enabling an appropriate service order management. Different procedures will be executed according to the customer type. |
| Reason to request access to the EGI services | Information gathered to identify the customer needs and adopt the better support strategy. |
| Research group/project/ community or company name (only if the customer represents a research group/ community/project or a private company) | Allow to identify if the request is related to an existing or new project. It maps to the VO name. |
| Additional Information on the project (only if the customer represents a research group/ community/project or a private company) | Additional information on the project that will be used as input for the technical support and resource allocation activities. If the project already uses the EGI infrastructure, information can be automatically retrieved from the operations portal. |

Order-side customer fields used at check-out (wording as printed, including the source’s grammar):

| Attributes | Mandatory/Optional | Note |
| --- | --- | --- |
| Customer typology | Mandatory | single user representing a research community/project representing a private company |
| Reason to request access to the EGI services | Mandatory | Free text |
| User group name | Optional (Only if the customer represents a research community/project or a private company, leave empty in the other case) | It is a text that maps to the VO name. In the case the customers is already using the EGI infrastructure (VO list not empty), the VO name could be chosen from a drop down menu listing all the customer VOs (retrieved during the authentication) plus the option to specify a new VO. |
| Information on the project | Optional (Only if the customer represents a research community/project or a private company, leave empty in the other case) | Project name: text. Project web site: URL. To be expanded in the feature. It could be automatically filled in querying the Operations Portal (if the project is already using the EGI infrastructure). |

There is no credit-hold attribute in the D3.16 data model.

### 5.4 Service-order attributes recorded to the backend

| Attributes | Mandatory/Optional | Note |
| --- | --- | --- |
| Order reference number | Mandatory | Same value of the Marketplace order reference |
| Order status | Mandatory | Possible values: New, Approved, Rejected, Suspended. Default value: “New”. |
| AoDs | Mandatory | Yes/NO. Flag to identify orders that have to be served by the AoDs platform. |
| SLA | Optional | The Marketplace leaves this attribute empty. It will contain a link to the SLA document (manually provided by an operator) when available. This attribute is mandatory for “Approved” orders. |

## 6. Workflows

### 6.1 Authentication and user enrolment

| Step | Conditions | Tool | Action |
| --- | --- | --- | --- |
| 1 | N/A | Marketplace | Redirect the customers to the CheckIn service. Only required to complete the order process. |
| 2 | N/A | CheckIn service | Authenticate the customers and provide the Marketplace with personal customer information (including the unique EGI identifier) and VO membership list. |
| 3 | After successful authentication and during first login | Marketplace | Complements the personal customer information already provided by the CheckIn service. The Marketplace asks the customer to complete a form with the missing attributes. Additional attributes are stored in the Marketplace and the customer will not be required again to provide them. Customers can update their profile at any time. |
| 4 | Successful authentication | Marketplace | After the customer has successfully logged in, the Marketplace shows their name on its web interface. |

CheckIn integration for this flow: perform the customer authentication on behalf of the Marketplace and provide it with the customer’s identity attributes.

### 6.2 Discover services

| Step | Conditions | Tool | Action |
| --- | --- | --- | --- |
| 1 | N/A | Marketplace | The customer navigates through the service catalogue published in the Marketplace. |
| 2 | N/A | Marketplace | The customer selects one or more services specifying a set of service options. |

### 6.3 Check-out (D3.16 numbering — do not renumber unless an amendment inserts a step and says to keep these identifiers)

| Step | Condition | Tool | Action |
| --- | --- | --- | --- |
| 1 | Only if the customer is not authenticated. | Marketplace CheckIn | Automatically starts the authentication process redirecting the customers to the CheckIn service. |
| 2 | Successful authentication. | Marketplace | Presents to the customers the selected service options and their profile, as gathered during the authentication process, and requests them to fill in a form with the following fields: Customer: single user; representing a research group/community/project; representing a private company. Reason to request access to the EGI services. |
| 3 v1 | Only if the customer represents a research community/project or a private company | Marketplace Ops Portal | Request to the customer to fill in an additional form with the following fields: User group name: It maps to the VO name. In the case the customers is already using the EGI infrastructure (VO list not empty), the VO name could be chosen from a drop down menu listing all the customer VOs (retrieved during the authentication) plus the option to specify a new VO. Information on the project will be automatically filled in by querying the operations portal if the customer select an existing VO in the User group name field. |
| 3 v2 | Only if the customer is a single user | Marketplace | Check if the amount of resources requested by the customer is less than the threshold defined to access the applications on demand platform: If yes, mark the customer as user eligible for the applications on demand platform. If no, mark the customer as a normal user. |
| 4 | Completion of step 3 (v1 or v2) | Marketplace | Submit/record the service order and the customer profile to a backend system |
| 5 | Completion of step 3 (v1 or v2) | Marketplace | Send a confirmation e-mail to the customers: “your order is being processed…” |

Check-out integrations:

| Tool | Integration |
| --- | --- |
| CheckIn | Authenticate the customer when needed. |
| Operations Portal | Provide the Marketplace with information related to already existing projects (VOs). |
| Marketplace backend | Receive the service request and the customer profile from the Marketplace backend. |

The last integration sentence is printed as it appears in D3.16, including the circular “from the Marketplace backend”.

## 7. Automatic-approval thresholds in D3.16 (baseline maxima)

These are the thresholds used at check-out step 3 v2 to decide whether a single-user order is eligible for the applications-on-demand fast path. They are not the same thing as the fixed default attribute values printed on a service option (see section 9).

### 7.1 Cloud Compute and Cloud Container Compute, and block/object storage

| Thresholds | Max value | Involved Services | Description |
| --- | --- | --- | --- |
| Total number of CPU cores | 20 cores | Cloud Compute and Cloud Container Compute | Include all the ordered cores for the General Purpose Instance options of Cloud Compute and Cloud Container Compute services. |
| Total amount of RAM | 40 GB | Cloud Compute and Cloud Container Compute | Consider the total amount of memory ordered for the General Purpose Instance options of Cloud Compute and Cloud Container Compute services. |
| Total block storage capacity | 100 GB | Online Storage | Consider the total amount of ordered block storage. |
| Total object storage capacity | 100 GB | Online Storage | Consider the total amount of ordered object storage. |

### 7.2 HTC Compute and file storage

| Thresholds | Max value | Involved Services | Description |
| --- | --- | --- | --- |
| Total number of CPU hours | 1000 CPU.hour | HTC Compute | Total amount of CPU/hours ordered for Base HTC. |
| Amount of RAM per CPU core | 4 GB/core | HTC Compute | All the orders related to HTC compute must require not more than 4 GB per CPU core. |
| Total file storage capacity | 100 GB | Online Storage | Consider the total amount GB per of ordered file storage |

D3.16 did not state an automatic-approval threshold for GPU cores. GPU capacity appears only as a catalogue attribute of the GPU instance (section 9).

## 8. Pay-for-use options considered in 2017

Three options were defined.

1. EGI acts as a broker / or individual provider offers listed separate, but aggregated on the service level: under service level, differentiate each option according to the access mode, for free or for pay. Then, for example, for Cloud Compute, the Marketplace will expose the options “General purpose instance” and “General purpose instance for pay”.
2. EGI acts as a broker: add the pay-for-use attributes directly in the service options (the product in the Marketplace). A flag “for pay” will be added as an extra attribute. If this option is selected the access policies will change accordingly.
3. Direct contracts between customers and providers: an additional category, related to the pay-for-use providers, will be added in the first level of the data model hierarchy (service categories). Under this category, all the providers will be listed. Under each provider, all its products will be listed.

The Pay-for-Use working group adopted the second solution. EGI’s role as broker is to facilitate the process between demand and offer: analyse the customer’s requirements, advise, give technical support, and identify providers. A clear explanation of “for free” and “for pay” access policies was to be included in the service-option descriptions. Access to a large resource set “for free” requires agreements with the NGIs correlated with the national research infrastructure roadmap of each country.

The 2017 text said pay-for-use would be tested in the NextGEOSS project, where EGI would support use cases and identify Cloud providers of the EGI Federation. That is historical context, not a statement that NextGEOSS is a Contract Year 2026 customer.

## 9. Catalogue options and fixed defaults (not thresholds)

### 9.1 Cloud Compute instance types

General purpose instance. Base performance instance type. Features: accessible in opportunistic or reserved ways; CPU cores could be overcommitted. Ideals for: web services, micro-services, development environments, building server, small database, test environments. Attributes: Number of CPU cores: [1, 2, 4, 8]. Amount of RAM per CPU core (GB): [1, 2, 4]. Local disk (GB): [10, 20, 40].

Compute-intensive instance. Optimised instance for computing tasks. Features: high performance CPU cores; until 64 CPU cores; real CPU cores (non-overcommitted); low latency network; reserved instances. Ideals for: batch computing, high-performance applications and web services, distributed analysis, video encoding. Attributes: Number of CPU cores: [8, 12, 16, 20, 24, 28, 32, 64]. Amount of RAM per CPU core (GB): [2, 4, 8]. Local disk (GB): [10, 20, 40]. Note 1: some CPU cores/RAM per core combinations are not permitted. Maximum total RAM available for 1 instance is 240 GB. Note 2: only reserved instances admissible.

High-memory instance. Optimised instances for tasks that require more memory relative to virtual CPUs. Features: high amount of RAM per CPU core; up to 240 GB of RAM in total; reserved instances. Ideal for: running in-memory database; running in-memory stores (for example redis, memcached); in-memory big data processing engines (for example Apache Spark). Attributes: Number of CPU Cores: [2, 4, 8, 12, 16]. Amount of RAM per CPU core (GB): [16, 32, 48, 64, 80, 96, 112, 120]. Local disk (GB): [10, 20, 40]. Note 1: some combinations are not permitted. Maximum total RAM available for 1 instance is 240 GB. Note 2: only reserved instances admissible.

GPU instance. GPU-enabled instances. Features: 1 or 2 GPU cores; 8 CPU cores for each GPU core; large memory. Ideals for: graphics and general purpose GPU compute applications. Attributes: Number of GPU cores: [1, 2]. Number of CPU cores per GPU core: [8]. Amount of RAM (GB): [24, 50]. Local disk (GB): [280]. Note 1: the amount of RAM will be 24 GB with 1 GPU core or 50 GB with 2 GPU cores. Note 2: only reserved instances admissible.

The word “Ideals” is printed in D3.16 for several of these descriptions. Do not silently “correct” it when quoting the catalogue description.

### 9.2 Online Storage options (capacity choices, not the automatic-approval maxima)

| Service option | Description | Attributes |
| --- | --- | --- |
| Block storage | Block-level storage used to expand instance storage. | Storage capacity [TB]: [1, 5, 10, other] |
| Object storage | Data managed as objects. | Storage capacity [TB]: [1, 5, 10, other]. Interfaces: [CDMI, POSIX, SWIFT] |
| File storage | Highly scalable storage system accessible from anywhere, assigning global identifiers to files. | Storage capacity [TB]: [1, 5, 10, other]. Technology: [DPM, DCache, STORM, …, any]. |

The automatic-approval maxima in section 7 are in GB, for the check-out eligibility test. The option attributes above are the order form’s capacity choices, in TB. Do not merge the two.

### 9.3 HTC service options

| Service option | Description | Attributes |
| --- | --- | --- |
| Base | Execution of large numbers of independent or loosely coupled tasks. | Number of CPU cores: [1–32]. Amount of RAM per CPU core (GB): [4–8]. |
| MPI | Parallel computing with MPI protocol and libraries. | Number of CPU cores: [1–256]. Amount of RAM per CPU core (GB): [4–8]. |

### 9.4 Applications on Demand — fixed default attribute values

The D3.16 appendix labels one row “HCT Compute based applications”. That label is a transcription error for HTC. The application names and the fixed defaults are as printed.

Cloud Compute based applications: GNU Octave, Galaxy, NAMD, Apache Tomcat, Gnuplot, Docker, Hadoop, Marathon, Chronos, Jupyter, AutoDock Vina. Fixed defaults printed on the option: Number of CPU cores (20 cores as fixed default value); Total amount of RAM (40 GB as fixed default value); Storage capacity (100 GB as fixed default value).

HTC Compute based applications (source label “HCT”): The R Project for Statistical Computing, The Semantic Search Engine (SSE), Chipster, ClustalW2. Fixed defaults printed on the option: Number of CPU hours (1000 CPU/hour as fixed default value); Amount of RAM per CPU core (4 GB as fixed default value); Storage capacity (100 GB as fixed default value).

These fixed defaults are what the option displays. They are not the automatic-approval maxima, and a later change to a maximum does not, by itself, change the printed default.

Applications already named in the narrative as integrated in AoDs for Life Sciences: Galaxy, ClustalW2, Chipster, NAMD, and AutoDock Vina. The appendix lists are the fuller orderable sets.

## 10. Requirements to expose services

Two categories:

- Services in the EGI catalogue: community platforms (scientific applications / VREs) introduced in the EGI service catalogue. EGI financially supports operations. If the supplier is also a technology provider, the supplier retains intellectual property in the software.
- External services: ownership and funding stay with the organisation that develops and operates the service. The service may be promoted in the Marketplace as an “EGI powered” community service, operated by a partner, under a partnership agreement.

| Requirements | Services in the EGI Catalogue | External services (from external partner’s catalogues) |
| --- | --- | --- |
| Belongs to EGI catalogue | Yes (EGI is the provider) | No (partner is the provider) |
| Published in EGI marketplace | Yes | Yes, if requirements in this table are met and if the partner agrees |
| Agreement type | OLA or UA (underpinning agreement) established | Contract between the EGI Foundation and the Service Provider including: motivation of the collaboration; acceptance of the requirement list; if the service uses EGI services, an SLA between the service provider and EGI |
| Readiness | TRL 8 or higher | TRL 8 or higher |
| Service targets | Minimum availability/reliability (thresholds defined by EGI). Minimum incident and service-request response time (thresholds defined by EGI). | Minimum availability/reliability (thresholds defined by the service provider). Minimum incident and service-request response time (thresholds defined by the service provider). |
| Monitoring | Service is monitored and registered in GOCDB | Minimal monitoring in place by EGI (where possible) to ensure online services are up and running |
| Support | Mandatory via the EGI support system (GGUS) | Mandatory (support channel defined by the provider) |
| Acknowledgement policy | EGI acknowledgement mandatory | EGI acknowledgement mandatory if the service relies on components provided by EGI |
| Annual report on scientific publications and users | Mandatory for services where it is applicable | Mandatory if the service relies on components provided by EGI |
| Service Performance Report | Mandatory (requires report from supplier) | No |
| Interoperation levels | Level 2 (mandatory). Level 1 is AAI. Level 2 is AAI, accounting, monitoring, service registration. | Level 1 (mandatory where applicable) |
| Compliance to EGI policies | Mandatory | Compliant to generic security policies and EC regulations |
| Terms of use | Service: Acceptable Use Policy and Conditions of Use. Content (where applicable): depends on the service. Software (where applicable): licensed under terms that depend on the service, and available upon request. | Defined by provider |

The source also said services published in the Marketplace should guarantee a level of quality and be compliant with generic security policies and EC regulations, including GDPR. That sentence is the narrative gloss on the compliance row. It does not add a separate row.

## 11. Open IRIS — instrument evaluation, not the Marketplace

Open IRIS was not selected for the EGI Marketplace. It remained a tool for instrument and resource management. Use grew during the project. In each of the last two years of the project, users and resource requests doubled. The list below is partial. Organisations evaluating or using the system without direct contact included some in Brazil, Singapore, and Qatar; those are not rows in the table.

The source table’s third-column header is the word “Pilot”. The values in that column are countries. Status strings are copied as printed, including the capitalised “Pilot” on one row, and including the source’s spelling of organisation names.

| Organization | Status | Country (source header was “Pilot”) |
| --- | --- | --- |
| BioImaging Center in Bordeaux | pilot | France |
| Centre d'Immunologie de Marseille-Luminy | production | France |
| Colledge de France | production | France |
| École Normale Supérieure | production | France |
| ETH Zurich | partner | Switzerland |
| Harvard | production | United States |
| Institut Curie | partner | France |
| Institute of Photonic Sciences | pilot | Spain |
| Institut du Cerveau et de la Moelle Epinière | pilot | France |
| Leibniz Institute on Aging | pilot | Germany |
| Max Delbrück Center for Molecular Medicine | production | Germany |
| Paul Scherer Institute | partner | Switzerland |
| Sainsbury Wellcome Centre | pilot | England |
| Thermo Fisher Scientific | partner | Germany |
| University of Basel | partner | Switzerland |
| University of Goettingen | pilot | Germany |
| University of Helsinki | pilot | Finland |
| University of Los Andes | Pilot | Columbia |
| University Pierre and Marie Curie | pilot | France |

Metrics recorded as “current statistics” in D3.16:

| Metric | Status |
| --- | --- |
| Users registered | 4708 |
| Organizations represented by users | 196 |
| Countries of organizations | 48 |
| Logins per day | 300 |
| Resource providers registered | 248 |
| Resources registered | 1717 |
| Resource requests per month | 10000 |

These figures are Open IRIS statistics. They are not Marketplace production KPIs and they are not Contract Year 2026 volumes.

## 12. Exploitation notes (2017) — background

| Item | Recorded text |
| --- | --- |
| Name of the result | EGI Marketplace |
| Category of result | Software & service innovation |
| Target groups | Research infrastructures, international research collaborations, single users, industry/SMEs, service providers |
| Key message | Discover and access EGI services with a few clicks. |
| Channels | EGI web site, EGI newsletter, participation in conferences |
| Protection | Prototypes available to others to use freely. Open-source components. |
| Success criteria (2017) | Effectiveness monitored by counting the number of accesses and orders. Not a Contract Year 2026 fee input. |

## 13. Production-plan activities (historical, completed or planned by August 2017)

- Service order pre-processing.
- First version of the service order management tool, recording orders and profiling information in the EGI RT system.
- Integration with the Applications on Demand service.
- Semi-automatic workflows to serve AoDs orders.
- Customisation of the PrestaShop customer dashboard.
- Integration with the EGI website (the one item that might slip, so that customer feedback could be collected first).

Do not convert this 2017 list into the Contract Year 2026 milestone table.

## 14. Flagged source quirks (so they are not “cleaned up” by accident)

- “Possible reduce costs” in the benefits matrix.
- “HCT Compute based applications” should be read as HTC only if the amendment says to correct that label. The application names stay.
- Open IRIS names and status strings in section 11, including “Colledge de France”, “Paul Scherer Institute”, “Columbia”, and “Pilot”.
- “Ideals for” in several instance descriptions.
- Check-out integration sentence ending “from the Marketplace backend”.
- Customer-typology note run together without punctuation: “single user representing a research community/project representing a private company”.
