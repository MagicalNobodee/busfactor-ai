# BusFactor AI — Privacy Policy

**Effective Date:** December 18, 2026  
**Provider / Team Name:** BusFactor AI  
**App ID:** `ari:cloud:ecosystem::app/bd18112d-047b-445c-b908-fe3d4797576d`  
**Support Contact:** [sihanericwang@outlook.com](mailto:sihanericwang@outlook.com)

## 1. Overview

BusFactor AI is an Atlassian Forge application that helps software teams simulate temporary team-member absences, evaluate backup candidates from user-visible Jira and Teamwork Graph signals, and run verifiable continuity handoff drills inside Jira Cloud and Rovo.

BusFactor AI runs on the Atlassian Forge platform with no external remote endpoints. It does not send customer or user data to developer-operated servers or third-party external services.

## 2. Data Accessed and Processed

When used with a live Jira project, BusFactor AI reads data through Atlassian APIs under the signed-in user's permissions:

- **User and Permission Context:** The signed-in user's Atlassian account ID, display name, active status, and project permission checks needed to determine read, issue-creation, assignment, and review access.
- **Jira Project and Issue Metadata:** Visible project names and keys, versions/releases, components, labels, dependency links, and issue summaries, statuses, types, and assignee/reporter account IDs and display names within the selected scope.
- **Optional Teamwork Graph Signals:** When the Teamwork Graph option is enabled, visible recent work-item activity and linked Confluence page titles, URLs, and contributor/owner account IDs and display names within the same Atlassian site.
- **Rovo Continuity Coach:** User-supplied continuity questions (such as simulated person, capability, or release scope) evaluated against the same permission-scoped workspace data.

BusFactor AI does not request user email addresses, passwords, payment details, or external account credentials. In **Sample Mode** (`Northstar Payments · Release 2.8`), all team members, issues, runbooks, and drills are synthetic demonstration records.

## 3. Categories of Stored Data

BusFactor AI separates data across four distinct scopes:

1. **Shared Project Records (Forge Hosted Storage):**
   - Confirmed capability mappings, authorized baseline coverage records, and shared handoff drill records for a live Jira project.
   - These records include Atlassian account IDs and Jira display names of designated owners, backup candidates, proof submitters, and reviewers, along with drill checklists, linked Jira issue keys/URLs, submitted proof URLs, short proof/review notes, timestamps, and drill status history.
   - Raw Jira issue descriptions are not stored in app storage, and Teamwork Graph lookup results are evaluated at runtime rather than persisted in shared project overlays.
2. **Individual User Session and Idempotency State (Forge Hosted Storage):**
   - Each signed-in user's unconfirmed drill drafts and most recent simulation summary (used for before/after continuity comparisons, which may include referenced account IDs, display names, and brief issue summaries).
   - Isolated per-user **Sample Mode** workspace edits.
   - Deduplication records (recording the requesting user's account ID, timestamp, and created Jira issue key) plus brief concurrency locks so network retries do not create duplicate Jira issues.
3. **Jira Issues Created in Your Site (Customer Jira Project):**
   - Only when an authorized user explicitly confirms creating a handoff drill issue or seeding optional tagged demo issues in a test project does BusFactor AI create standard Jira issues in that project.
   - Those issues live directly in your Jira Cloud instance—not in separate app storage—and are governed by your organization's Jira permissions, administration, and retention settings.
4. **Atlassian Forge Platform Storage Lifecycle:**
   - App storage records reside in Atlassian-hosted Forge storage isolated to your site's installation. The provider does not maintain an external copy of your workspace data.

## 4. Data Retention and Deletion

- **Sample Mode State:** Any user can clear their isolated Sample Mode data immediately using the in-app **Reset sample** button.
- **Live App Storage:** While BusFactor AI remains installed, shared project records, individual session snapshots, and deduplication records persist in Atlassian-hosted Forge storage without an automatic expiration timer (aside from short-lived concurrency locks) so continuity baselines and drill histories remain available across release reviews. Project administrators can revoke verified drill coverage in the app.
- **Created Jira Issues:** Tagged drill or demo issues created in Jira remain standard Jira issues in your project even if the app is uninstalled; authorized Jira users or administrators can edit or delete them directly in Jira at any time.
- **App Uninstallation and Forge Retention:** Uninstalling BusFactor AI from your Atlassian site removes active app access; Forge-hosted storage for that installation is then handled under Atlassian's standard Forge hosted-storage post-uninstallation retention and disposal process.
- **Current Limitations and Support Contact:** The current release does not include an in-app self-service purge control for live Forge storage records or automated personal-data status polling. Because all app data stays inside your site's isolated Forge installation rather than an external developer database, site administrators control installation removal directly; for privacy questions, deletion guidance, or support requests regarding stored workspace records, please contact [sihanericwang@outlook.com](mailto:sihanericwang@outlook.com).

## 5. Contact

- **Provider:** BusFactor AI
- **Email:** [sihanericwang@outlook.com](mailto:sihanericwang@outlook.com)
