# Platform posture brief — Benton, Moore and Mullins Project Server 2010 estate

Samantha Gonzalez, Flowers-Cobb
November 26, 2026
This brief governs support dates, retirement, the upgrade path, and what Project Web App on this estate does not calculate or update. It overrides the working notes and the February 13, 2026 status pack on those points.

## Support and retirement

Microsoft Project Server 2010 follows the Fixed Lifecycle Policy. Mainstream support ended October 14, 2015. Extended support was extended from October 13, 2020 to April 13, 2021, and it has ended. The lifecycle listing shows an extended end of April 13, 2021 (the product page records 4/14/2021 6:59:59 AM Pacific, which is the close of April 13, 2021). Source: Microsoft Learn, Project Server 2010 lifecycle, https://learn.microsoft.com/en-us/lifecycle/products/project-server-2010.

Project Online is not an available destination for this engagement. Project Online followed the Modern Lifecycle Policy and retired on September 30, 2026. Source: Microsoft Learn, Project Online lifecycle, https://learn.microsoft.com/en-us/lifecycle/products/project-online. A June 2026 Project Online migration workshop mentioned in the February status pack did not occur, and it is not a current plan. Do not tell project managers to move this estate to Project Online.

Microsoft's current transition guidance, after the Project Online retirement, points organizations at alternatives that include Project Server Subscription Edition, Planner, standalone Project desktop, and Dynamics 365 Project Operations, chosen against the work they actually do. Source: https://learn.microsoft.com/en-us/planner/prepare-for-project-online-retirement.

Benton, Moore and Mullins still needs an enterprise resource pool, timesheets, project sites, and the Litigation Support workflow. Flowers-Cobb's approved direction for this client is Project Server Subscription Edition, not Planner and not Project Online. That is a client decision recorded here, not a claim that Microsoft requires every organization to make the same choice.

## Upgrade path

Project Server Subscription Edition cannot be upgraded directly from Project Server 2010 or from Project Server 2013. Microsoft documents the route as 2010 to 2013, then 2013 to 2016, then 2016 to Subscription Edition. Project Server 2019 is an optional step after 2016, not a requirement. The Subscription Edition upgrade takes a 2016 or 2019 database and requires a new destination environment. It is not an in-place upgrade. Source: Microsoft Learn, Plan an upgrade to Project Server Subscription Edition, https://learn.microsoft.com/en-us/project/plan-upgrade-project-server-subscription-edition.

The project sites are the part project managers will feel first if a migration is done badly. On a 2010-to-2013 upgrade, omitting the SharePoint content database means project detail pages, workflows, and project workspaces — documents, risks, issues, and deliverables — do not come across. The four Project Server 2010 databases are consolidated into one Project Web App database in 2013. Source: Microsoft Learn, What's new in Project Server 2013 upgrade, https://learn.microsoft.com/en-us/project/what-s-new-in-project-server-2013-upgrade. The guide should tell project managers to inventory project-site documents, risks, issues, and deliverable links before any migration test, and not to treat a Project Web App site as an ordinary SharePoint site that can be detached and reused.

## What this server does not do

The Project Server 2010 server scheduling engine does not calculate earned-value fields, does not schedule subprojects, and does not schedule links to other projects. Source: Microsoft Learn, Project Server 2010 architecture, https://learn.microsoft.com/en-us/previous-versions/office/project-server-2010/ff686786(v=office.14). Schedule calculation that project managers expect from Project Professional, including earned value, is not happening inside Project Web App on this estate. SPI and CPI in the portfolio health section are computed outside Project Web App from the portfolio extract. They are not Project Center fields, and they must not be described as if the server produced them.

Microsoft defines CPI as BCWP divided by ACWP, and SPI as BCWP divided by BCWS, through the status date. Sources: Microsoft support, CPI fields and SPI fields. Budget-weighted percent complete in this engagement is BCWP divided by BAC, and percent spent is ACWP divided by BAC. Those ratios are not the same thing as Project's duration-based % Complete field, and they are not Physical % Complete. The Rules sheet in the portfolio extract is the calculation the guide must follow. The 0.95 early-warning line used for disposition is Flowers-Cobb standard FC-EVM-04, adopted from the U.S. Department of Energy EVMS and Project Analysis Standard Operating Procedure, PM-SOP-05-2020, not a Microsoft default.

Narrative status reports do not update the project schedule. In Project Server 2010 they are forms. They do not post percent complete, remaining work, or actual cost unless someone separately accepts a task update. Source: Microsoft Learn, Managing status reports in Project Server 2010, https://learn.microsoft.com/en-us/previous-versions/office/project-server-2010/hh767485(v=office.14).

## Enterprise project type on this instance

Benton, Moore and Mullins uses one enterprise project type for this work, named Litigation Support. It uses the Project Server 2010 demand-management phase names Create, Select, Plan, and Manage. Do not relabel those phases as Proposal, Selection, Planning, Execution, and Closing. Those words show up in Samantha's working notes and in partnership conversation. They are not the configured phase names. Microsoft's 2013 documentation adds a Finished phase. This estate is not on 2013 and does not have that phase.

Phase, stage, and workflow are not synonyms. A phase groups stages. A stage holds the project detail pages where information is entered or reviewed. The workflow, not the phase list, decides the order and any branch. Source: Microsoft Learn, Project Server 2010 workflow and demand management, https://learn.microsoft.com/en-us/previous-versions/office/developer/office-2010/ee767704(v=office.14).

Inside Select, the Litigation Support workflow reads a project custom field named Proposal Cost. If Proposal Cost exceeds $25,000, the workflow routes the project to Select review instead of automated rejection. That threshold was adapted from a Microsoft sample workflow. It is Benton, Moore and Mullins configuration. It is not a universal Microsoft approval rule, and it is not a reason to skip publish. Every plan a project manager wants others to see in Project Center still has to be published.

## Single entry mode

Single Entry Mode is enabled. Team members can enter time and task progress in one view. Time is actual hours. Task progress includes percent complete and remaining work. A combined entry screen does not merge the approval chains. The timesheet manager and the status manager remain different roles, as the working notes describe, where those notes do not conflict with this brief.
