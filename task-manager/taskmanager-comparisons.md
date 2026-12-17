# EIC Controls — Issue tracking and project management tools

**Decision brief for task managers · December 16, 2026**

## 1. Overview

EIC Controls needs to track software changes, infrastructure readiness, design review actions, and deployment milestones across teams. Task managers need to know who owns each deliverable, which dependencies threaten its date, and what action would resolve a delay.

**Recommendation.** Demonstrate GitHub Projects, Jira Premium, and OpenProject Community using the same deployment scenario. GitHub Projects tests how much reporting can come directly from existing engineering work. Jira tests the value of cross-team scheduling. OpenProject tests whether a self-hosted system can meet scheduling needs at an acceptable operating cost.

| Candidate | Main reason to consider it |
|---|---|
| GitHub Projects | Track existing issues and pull requests across repositories. |
| Jira | Coordinate workflows, dependencies, and schedules across engineering teams. |
| Asana | Assign and schedule work across software, hardware, and infrastructure groups. |
| monday.com | Build visual dashboards from team boards and automate updates. This comparison uses monday dev. |
| Notion | Keep decisions, meeting notes, action items, and GitHub activity together. |
| AppFlowy | Combine project boards, documents, and AI in a cloud or self-hosted workspace. |
| OpenProject | Manage engineering work packages and Gantt schedules on BNL infrastructure or in the cloud. |

This assessment uses vendor documentation. Setup time, ease of use, and ongoing reporting effort still require hands-on testing. The proposed shortlist assumes GitHub integration, schedule visibility, and self-hosting are the main differentiators.

## 2. Licensing and deployment

### 2.1 Published subscription prices

US dollars, using annual billing where available. The monthly equivalent for Jira is the 50-user annual tier divided by 600 and rounded. Annual totals use the published tier price.

| Product | Plan | Monthly equivalent per user | Annual cost for 50 users |
|---|---|---:|---:|
| GitHub | Free | $0 | $0 |
| GitHub | Team | $4.00 | $2,400 |
| GitHub | Enterprise, starting price | $21.00 | $12,600 |
| Jira Cloud | Standard | $8.08 | $4,850 |
| Jira Cloud | Premium | $16.33 | $9,800 |
| Asana | Starter | $10.99 | $6,594 |
| Asana | Advanced | $24.99 | $14,994 |
| monday dev | Standard | $12.00 | $7,200 |
| monday dev | Pro | $20.00 | $12,000 |
| Notion | Plus | $10.00 | $6,000 |
| Notion | Business | $20.00 | $12,000 |
| [AppFlowy](https://appflowy.com/pricing) | Cloud Pro | $12.00 | $7,200 |
| AppFlowy | Self-hosted free tier | $0 | $0 |
| OpenProject | Community, self-hosted | $0 | $0 |
| OpenProject | Enterprise Basic, cloud | $7.25 | $4,350 |
| OpenProject | Enterprise Basic, self-hosted | $7.25 | $4,350 |

Pricing sources — [GitHub](https://github.com/pricing), [Atlassian annual tiers effective October 13, 2026](https://wac-cdn-a.atlassian.com/licensing/future-pricing/cloud/list/pricing-tables), [Asana](https://asana.com/pricing), [monday dev](https://monday.com/dev/pricing), [Notion](https://www.notion.com/pricing), and [OpenProject](https://www.openproject.org/docs/faq/).

### 2.2 Annual budget scenarios

Each row uses a plan selected for a specific EIC requirement. The scenarios assume all users need paid editing access where applicable. They exclude institutional discounts, existing licenses, taxes, additional AI usage, and operating costs.

| Configuration | 25 users | 50 users | 100 users | Reason for selecting this tier |
|---|---:|---:|---:|---|
| GitHub Team | $1,200 | $2,400 | $4,800 | Paid repository collaboration baseline. Check whether existing licenses or Free cover the pilot. |
| Jira Premium | $4,900 | $9,800 | $19,500 | Cross-project planning and scheduling |
| Asana Advanced | $7,497 | $14,994 | $29,988 | Portfolios and workload management |
| monday dev Pro | $6,000 | $12,000 | $24,000 | Task dependencies and dashboards spanning up to 20 boards |
| Notion Business | $6,000 | $12,000 | $24,000 | Managed GitHub database synchronization |
| AppFlowy Cloud Pro | $3,600 | $7,200 | $14,400 | Team workspace with unlimited charts and paid member seats. |
| AppFlowy self-hosted free tier | $0 | $0 | $0 | No software license fee; hosting and operations are additional. Confirm member limits and support. |
| OpenProject Enterprise Basic | $2,175 | $4,350 | $8,700 | Commercial support for cloud or on-premises deployment |
| OpenProject Community | $0 | $0 | $0 | Self-hosted software with no per-user license fee |

Confirm seat bundles, guest and viewer eligibility, identity-management requirements, and BNL entitlements before procurement. The GitHub Team figures represent the full subscription price. Existing coverage could bring the incremental Projects cost to zero.

### 2.3 Hosting and operating costs

| Product | Vendor cloud | Self-hosting option |
|---|---|---|
| GitHub | Yes | GitHub Enterprise Server requires a commercial license. Verify server-version support for the selected Projects and AI features. |
| Jira | Yes | Atlassian plans to end Jira Data Center support on March 28, 2029. This limits its suitability for a new long-term installation. |
| Asana, monday.com, Notion | Yes | No customer-managed server edition identified. |
| AppFlowy | Yes | The [self-hosted distribution](https://appflowy.com/docs/Local-Host-Deployment) includes a free tier. Confirm member limits, support, and pricing for 50 people before budgeting. |
| OpenProject | Yes | Community is free to install. Enterprise on-premises adds commercial support and plan-specific features. |

For a 50-user OpenProject deployment, Community saves **$4,350 per year in license fees** against the Basic cloud estimate. Compare that amount with the incremental cost of hosting, upgrades, monitoring, backups, recovery testing, and staff support. At the listed Basic rates, cloud and self-hosted subscriptions cost the same before local operating expenses.

[GitHub plans](https://github.com/pricing) · [Jira licensing and Data Center lifecycle](https://www.atlassian.com/licensing/jira) · [OpenProject editions](https://www.openproject.org/pricing/)

## 3. Issue tracking and task management

### 3.1 Grouping, hierarchy, and labels

Use a common **work package or WBS identifier** for management reporting. Keep subsystem, responsible group, and milestone in separate fields so managers can filter the same tasks in different ways. Use labels for topics that can overlap, such as documentation, testing, and commissioning.

| Tool | How a team groups and breaks down work | How it classifies and finds tasks |
|---|---|---|
| GitHub Projects | Add repository issues to a project. Create sub-issues and display parent and progress fields. Group views by workstream or owner. | Repository labels classify issues. Shared project fields give managers consistent values across repositories. |
| Jira | Create an epic, break it into work items, and add subtasks. Additional hierarchy levels above epics require advanced planning. | Combine labels, components, and custom fields. Save recurring searches as filters. |
| Asana | Organize projects into sections and split tasks into subtasks. A task can belong to several projects. | Use tags for related topics and shared custom fields for reporting. Check that subtasks appear in the intended project views. |
| monday dev | Organize a board into groups, items, and subitems. Group views by a selected column. | Use tags, status, and dropdown columns. Standardize column definitions across boards used in one dashboard. |
| Notion | Create a task database with sub-items and relate it to a projects database. Group views by project, owner, or status. | Use select or multi-select properties for categories and relations for shared records such as subsystems. |
| AppFlowy | Group task records by status on a board and keep project notes alongside the database. | Use select fields for categories and a shared work-package ID. Test whether parent tasks show progress across groups. |
| OpenProject | Create work packages and organize them into parent-child hierarchies. Use types to distinguish tasks, milestones, and deliverables. | Configure categories, types, and custom fields. Save filtered work-package views for each team. |

[GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects) · [Jira Plans](https://support.atlassian.com/jira-software-cloud/docs/what-is-advanced-roadmaps/) · [Asana](https://help.asana.com/s/article/managing-tasks-and-dependencies-with-timeline) · [monday.com](https://support.monday.com/hc/en-us/articles/360007402599-Dependencies-on-monday-com) · [Notion](https://www.notion.com/help/guides/getting-started-with-projects-and-tasks) · [OpenProject](https://www.openproject.org/docs/user-guide/work-packages/)

### 3.2 Dependencies and scheduling

The key scheduling test is what happens when a predecessor slips. A manager should be able to find affected deliverables, identify dates that need attention, and review changes before communicating a revised commitment.

| Tool | How dependencies are defined | What happens when a date changes |
|---|---|---|
| [GitHub Projects](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-issue-dependencies) | Link issues as blocking or blocked by. Show dated items on a roadmap. | The link identifies affected issues. Plan for manual date updates or custom automation to move a chain of dates. |
| [Jira Premium](https://support.atlassian.com/jira-software-cloud/docs/auto-schedule-issues-on-your-advanced-roadmaps-timeline/) | Link work items across teams and display dependencies in Plans. | Run automatic scheduling, review proposed changes, and choose which changes to save. |
| [Asana](https://help.asana.com/s/article/managing-tasks-and-dependencies-with-timeline) | Connect tasks in a timeline or select blocking and dependent tasks. | Configure how dates shift and whether to preserve the gap between tasks. |
| [monday dev Pro](https://support.monday.com/hc/en-us/articles/360007402599-Dependencies-on-monday-com) | Add a dependency column and connect it to a date or timeline column. | Choose a dependency mode to control how linked dates move. Test links across the boards used by different groups. |
| [Notion](https://www.notion.com/help/tasks-and-dependencies) | Enable dependencies in a database and link predecessor and successor tasks. | Shift dates only when they overlap, preserve gaps, or leave dates under manual control. |
| [AppFlowy](https://appflowy.com/pricing) | The vendor lists a timeline with dependencies. | Check which editions support linked dates and whether a predecessor delay shifts successor dates automatically. |
| [OpenProject](https://www.openproject.org/docs/user-guide/gantt-chart/scheduling/) | Link work packages as predecessors and successors in the Gantt chart. | Automatic scheduling calculates dates from related work. Parent dates can span child tasks. Manual mode preserves direct control. |

## 4. Dashboards and reporting

| Tool | How a task manager builds the dashboard | Setup consideration |
|---|---|---|
| [GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects) | Save filtered table, board, and roadmap views. Add charts through Insights. | Managers need access to the private repositories behind the displayed items. |
| [Jira](https://support.atlassian.com/jira-software-cloud/docs/what-is-advanced-roadmaps/) | Add widgets or gadgets driven by saved filters. Use Jira Query Language for complex conditions. | Decide who maintains shared queries and filters. |
| [Asana](https://asana.com/pricing) | Build project charts from task fields. Use portfolios for a cross-project view. | Budget for Advanced if portfolio reporting is required. |
| [monday dev](https://support.monday.com/hc/en-us/articles/360002187819-The-Dashboards) | Select boards and arrange widgets using a visual editor. | Standard combines up to five boards per dashboard and Pro up to 20. |
| [Notion](https://www.notion.com/help/dashboards) | Arrange database charts and filtered views alongside decisions and meeting notes. | Agree on shared database fields before building team-specific views. |
| [AppFlowy](https://appflowy.com/pricing) | Create charts from task data and arrange them with project notes. | Pro includes unlimited charts. Test whether one view can aggregate multiple team databases. |
| [OpenProject](https://www.openproject.org/docs/user-guide/projects/project-home/project-widgets/) | Add widgets and filtered work-package tables to the project dashboard. | Check which widgets are available in the edition being evaluated. |

Test three views of the same underlying tasks.

- **Individual contributor** — Assigned work, upcoming deadlines, and blockers.
- **Task manager** — Progress by work package, overdue work, and the person responsible for each next action.
- **Controls management** — Milestones at risk, dependencies between groups, and decisions requiring escalation.

Measure how long each view takes to create and how much manual work it takes to prepare the next weekly report.

## 5. Git and GitHub integration

EIC Controls uses Git and GitHub across internal repositories and collaborations such as EPICS, Phoebus, ChannelFinder, and Olog. The practical question is whether an engineer can update an issue once and have that change appear in the task manager’s view.

| Tool | Integration mechanism | Implication for EIC Controls |
|---|---|---|
| [GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-your-project/managing-access-to-your-projects) | Add existing issues and pull requests directly to a project. | Developers can work in the original issue. Check manager visibility and permissions on external repositories. |
| [Jira](https://support.atlassian.com/jira-cloud-administration/docs/use-the-github-for-jira-app/) | Include a Jira key in branches, commits, and pull requests to link development activity to a work item. | Managers can trace code changes, builds, and deployments. The team maintains a Jira item and follows linking conventions. |
| [Asana](https://help.asana.com/s/article/github-and-asana-integration?language=en-US) | Attach a GitHub pull request to an Asana task and synchronize pull request status. | Managers see code review progress. The Asana task carries the delivery commitment. |
| [monday dev](https://support.monday.com/hc/en-us/articles/4413247738770-The-GitHub-Integration) | Use integration templates and item IDs to connect board items to issues and pull requests. | Configure which events update the board and check monthly integration limits. |
| [Notion Business](https://www.notion.com/help/github) | Import GitHub issues and pull requests into a managed database. Synced properties are read-only. | Developers update GitHub. Managers can add local planning context alongside the synced data. |
| [AppFlowy](https://appflowy.com/) | The vendor lists GitHub among its integrations. Issue and pull request synchronization remains unverified. | Link an external issue and test whether closing it updates the task without manual entry. |
| [OpenProject](https://www.openproject.org/docs/system-admin-guide/integrations/github-integration/) | Reference work packages in pull requests and use branch and pull request links. | Track engineering acceptance separately from code review. Confirm repository integration permissions. |

Include one external repository where EIC has contributor access only. Record whether the integration requires installation by an administrator, whether status updates flow automatically, and which fields engineers must enter twice.

## 6. AI integration and automation

| Tool | Documented capability | Example EIC workflow |
|---|---|---|
| [GitHub Copilot](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-on-github) | Assign an issue to a coding agent that prepares a pull request for review. | Draft a regression test for a ChannelFinder issue. |
| [Jira Rovo](https://support.atlassian.com/jira-software-cloud/docs/create-work-items-with-rovo/) | Draft work items, split tasks, and suggest acceptance criteria. | Turn a design review recommendation into assignable actions. |
| [Asana AI](https://help.asana.com/s/article/smart-status) | Draft status updates and identify roadblocks or open questions. | Prepare a weekly task-manager summary. |
| [monday AI](https://monday.com/dev/pricing) | Use AI-assisted workflows and board automation subject to plan allowances. | Classify incoming requests by subsystem for review. |
| [Notion AI](https://www.notion.com/pricing) | Summarize meeting content and work with database information. | Extract action items from meeting notes and link them to decisions. |
| [AppFlowy](https://appflowy.com/) | Supports self-hosted language and embedding models for AI search and writing. | Search internal review notes for unresolved actions and verify the source passages. |
| [OpenProject](https://www.openproject.org/docs/system-admin-guide/ai/) | Connect external assistants through a Model Context Protocol (MCP) server to search and create work packages. | Query overdue deliverables from an approved assistant. |

For a common test, ask each tool to draft a weekly report listing completed work, blockers, and milestones at risk within 60 days. Check each claim against the source tasks. Record missing items, correction time, permissions required, and additional AI charges.

## 7. Email notifications

The original six tools support email notifications. AppFlowy documents [email alerts for mentions](https://appflowy.com/blog/appflowy-updates-web-real-time-editing-mentions-gpt-5-and-more). Verify assignment and deadline emails in the selected edition. Check whether owners can receive assignment, deadline, and blocker alerts plus a weekly digest without subscribing to every update. Record which alerts require automation and whether users can control frequency. [GitHub](https://docs.github.com/en/subscriptions-and-notifications) · [monday.com](https://support.monday.com/hc/en-us/articles/115005319529-Email-notifications) · [OpenProject](https://www.openproject.org/docs/user-guide/account-settings/notification-and-email/)

## 8. Primavera P6 integration

Store the Work Breakdown Structure (WBS) code and P6 activity ID on relevant deliverables so task managers can reconcile milestone dates and completion status through exports or the [P6 EPPM REST API](https://docs.oracle.com/en/industries/construction-engineering/primavera-p6-project/26/rest-api/api-activity.html). Direct synchronization is a secondary requirement, and native connectors remain unverified.

## 9. Summary and proposed demonstration

The options span a spectrum from using engineering work already tracked in GitHub to adopting dedicated cross-team scheduling or a self-hosted workspace. No single product is clearly best without validating integration, schedule management, and operating effort against EIC’s needs.

| Option | High-level conclusion |
|---|---|
| GitHub Projects | Best fit when minimizing duplicate entry and building management views from existing GitHub issues are the priorities. |
| Jira Premium | Strongest dedicated option for cross-team planning, dependency management, and schedule coordination, with subscription and administration costs. |
| Asana | A general-purpose choice for coordinating work across technical and non-technical teams; GitHub work may need linking or reconciliation. |
| monday dev | A configurable, visual task-management option with dashboards and automation; costs and integration limits depend on plan usage. |
| Notion | Suits teams that want project tracking alongside documentation and decisions; synced GitHub information may need separate planning fields. |
| AppFlowy | Combines project tracking, documents, and AI, with cloud and self-hosted options; verify scheduling behavior, GitHub synchronization, and self-hosting requirements. |
| OpenProject | A dedicated scheduling option with a free self-hosted Community edition; assess internal hosting and support capacity. |
