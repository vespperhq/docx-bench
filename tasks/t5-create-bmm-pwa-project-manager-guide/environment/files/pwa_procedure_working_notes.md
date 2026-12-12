# PWA procedure working notes

Samantha Gonzalez, Flowers-Cobb
Compiled November 18, 2026, from the 2011 Project Web App project-manager material and from what I have seen on the Benton, Moore and Mullins instance.
Scratch notes, not validated. If this file disagrees with procedure_register.csv, pwa_permission_catalog.xlsx, bmm_portfolio_extract.xlsx, or platform_posture_brief.md, those files win. The February status pack is older than this note and is not a current source.

## Who this is for

The guide we owe Tammy Pratt is for project managers at Benton, Moore and Mullins and for the Flowers-Cobb analysts who sit with them. It is not an administrator's guide. Jeffrey Gonzalez is the engagement lead. I pulled the procedures; he will sign the client copy.

Project Web App is the browser side of Microsoft Project Server 2010. Project Professional 2010 is the desktop scheduling client. Together they cover collaborative planning, resource work, and task progress. This guide should stay on what a project manager does in Project Web App. It should not turn into a Project Professional training manual.

## The screen

After sign-in, the home page is personalized. Three areas matter:

- Quick Launch, down the side, for My Work, Projects, Resources, and the rest.
- The ribbon, which changes with the page.
- The content display area, which is the grid or form in the middle.

Project Center is where project managers, team members, and other stakeholders look at project information that has been published. A plan that has only been saved is still in the draft database. Other people do not see it in Project Center until it is published. Saving and publishing are not the same button.

I think small matters can skip publish. Tammy said the workflow already covers anything under $25,000, so a PM could save and check in and leave publish for later. Worth confirming before we print that. Also, I have been calling the lifecycle phases Proposal, Selection, Planning, Execution, and Closing, because that is how the partnership talks. I am not sure the configured enterprise project type uses those words.

When you create a plan, the enterprise project type on this instance is Litigation Support. A template brings a schedule and a project site, not just a task list. Required fields show a red asterisk. There is a yellow status note in the corner while a save or a publish is running.

## Check-in

Projects get left checked out when Project Professional drops the connection. The page is Check in my projects, on the Projects tab in Project Center. My read of Manage Check-Ins is that a project manager can check in anyone's project from that page. I checked in Gabrielle Williams's plan last Tuesday while she was in court, and the server took it. If that is wrong, the register will say so. If the plan is still open on the desktop, Project Professional throws an alert that the project is no longer checked out.

Project permissions are separate. From Project Center, click the cell to the right of the project name, then Project Permissions, then New. The resource pool is too large to list everyone, so filter on a first or last name, set the permissions, and save. Stakeholders and management should get at least the last three permissions on that page. That is visibility, not a license to edit the schedule.

## Task updates, timesheets, and status reports

These are three different things. Please do not let the guide collapse them.

Team members report time against published assignments on the Tasks page. They open Tasks from the Quick Launch, enter actual hours on the days they worked, and move between weeks with the Period controls or Select Period. The page shows "There are unsaved updates" until they save. Process Status highlights when something needs attention.

Hours go on detailed tasks only. You cannot enter time on the project summary task. If the task is finished, remaining work should be 0 and the assignment should show 100 percent complete. If it is not finished, the team member updates remaining work, which may be higher or lower than the remaining hours the schedule calculated. In one walkthrough a team member asked for 60 hours remaining against a 40-hour calculated remainder, with 10 hours already worked. That kind of change is a task update, and the project manager has to accept or reject it.

When the team member is ready, they select the row and use Send Status. All Tasks sends every updated assignment. Selected Tasks sends only the checked rows. They can save without sending.

After a send, the project manager sees a pending approval on the home page. Opening it lands in the Approval Center. The grid shows who submitted the update and any comment. Accept or reject from the ribbon, and a comment back is optional.

I have been accepting those from the Tasks tab because it is one less click. The older write-up says Approvals tab. Use whichever the register confirms. I also do not remember a special rule about task delegation. If someone delegates a task and the project manager accepts it, I assume they can still reject it the next day. History, if we mention it, is only a look-back. I think it covers about 60 days and cannot be edited, but I would not bet the guide on my memory.

Single Entry Mode is turned on for Benton, Moore and Mullins. Team members can enter time and task progress in one view. That does not make a timesheet and a task update the same record. Gabrielle Williams is the timesheet manager for Benton, Moore and Mullins employees. External firms approve their own time before it reaches her. The status manager for task progress is the project manager named on the project row in the portfolio extract, not automatically Gabrielle.

Narrative status reports do not belong in that chain. A status report is a form. It does not, by itself, move percent complete, remaining work, or cost. I have a note in the margin that says merging a status report updates percent complete. I wrote that after a bad Friday and I do not think it is actually true. Unrequested status reports are one-off. They are not recurring, and they do not satisfy the weekly request.

The weekly request Tammy wants is titled BMM Weekly Project Status, due Friday. The three sections we kept from the 2010 defaults are Major Accomplishments, Objectives for the Next Period, and Hot Issues. Responses can be opened one person at a time or merged. Export to Word is available from the responses page. Pending responses also show on the home page. Miscellaneous reports are unrequested submissions, or copies sent to someone who was not on the request. They should not be treated as answers to the weekly request.

For the response rate in the guide, do not copy the February pack. Tammy's February memo said 6 of 8 and 75 percent. That was a different week, and it counted a person who was only copied. The workbook for the week of November 16, 2026 is the one to use. I started to pencil "just call it 75 percent so the pages match" and then crossed it out.

## Issues, risks, and documents

Project sites come with the published project. They are SharePoint sites for documents, risks, issues, and related collaboration. They are not the schedule.

Risks are events or conditions that can help or hurt the project later. Issues are work items that do not sit cleanly as assignments. Documents live in the project document library. A project manager has to be able to add and review all three.

Adding a risk and viewing risks assigned to you do not start in the same place. I keep mixing them up. My habit is to start both at Issues and Risks on the home page. That may only be right for the view path. The add path, if I am remembering the old guide, starts in Project Center, Project Site, then Risks, then Add New Item. Same pattern for issues and for documents, with Issues or Project Documents instead of Risks. You can attach a file or link an item from the ribbon. On a document you can also check it out, which is the SharePoint version-control action, and you can set an alert if notifications are enabled.

Do not describe an attachment on an issue as a risk. I did that in a draft step and it was wrong.

Open items in the client guide have to come from the portfolio extract, not from the February memo. The February memo still has the privilege-log sampling dispute as open. I am pretty sure that one was closed in November. Carlsonville Records Annex was cancelled; do not revive it because the old memo still lists it.

## Alerts

Personal alerts are under Personal Settings, Manage My Alerts and Reminders. The address the mail will use is printed at the top of that page. Tasks, status reports, and queue job failures are separate sections. If a language pack is installed, pick the language before saving. Resource managers can also manage alerts for their resources, but that is a different permission from managing your own. The catalog has the names. Do not invent a shorter name.

One name I keep typing is Manage Task Updates. I think the real global permission is close to that, but the catalog spelling is the one that has to appear in the guide. The working description I had in an old slide, "lets the project manager edit the schedule directly from the Updates page," is not the catalog description. Do not use the slide.

## Portfolio health section

The health section is new. It is not in the 2011 guide. Jeffrey wants SPI, CPI, budget-weighted percent complete, percent spent, EAC, and VAC, plus a disposition, for the status date in the workbook. Project Web App on this server does not calculate earned-value fields. I checked a published plan and the EV columns were empty. So the guide has to say the indices were computed outside Project Web App from the extract, not read out of Project Center.

Please do not average the project indices to get a portfolio index. I did that once and Jeffrey made me redo it from the summed dollars. The Rules sheet in the extract is the calculation. The February pack has older BCWP figures and a Westbridge CPI that Tammy liked better. It is not the November status date.

Charts: the Rules sheet says what to plot. Native charts in the Word file, not screenshots of Excel. Caption them the way the publishing specimen captions a figure.

## What I would not put in the client guide

Phone numbers from the staffing list. Jeffrey's commercial note. Anything about softening an index so a page looks calmer in a partnership meeting. The guide is the operating document, and the numbers are the workbook numbers.
