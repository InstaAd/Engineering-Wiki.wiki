# Organizations and Workspaces

| Field | Details |
|---|---|
| User | Activated account; organization owner/admin/member as permitted |
| Parent wiki feature | [User Home Page](https://github.com/InstaAd/Engineering-Wiki/wiki/Feature-%E2%80%90-User-Home-Page) |
| Related Jira | Organisations, Teams and Workspaces [IA-108](https://insta-ad.atlassian.net/browse/IA-108), Workspaces story [IA-113](https://insta-ad.atlassian.net/browse/IA-113), home-page Admin story [IA-90](https://insta-ad.atlassian.net/browse/IA-90), Member story [IA-94](https://insta-ad.atlassian.net/browse/IA-94) |
| Application review | 2026-11-16 |
| Status | Current application UI documented; organization-management workflows partially inspected |

## 1. Purpose and prerequisites

The application supports personal and business workspaces and an active-workspace context. Account-level mandatory details and verification/activation are required first under [Sign-up and Login](https://github.com/InstaAd/Engineering-Wiki/wiki/Feature-%E2%80%90-Sign%E2%80%90up-and-Login), Jira [IA-4](https://insta-ad.atlassian.net/browse/IA-4).

The future organization, teams, access-rights, invitations, and Admin/Member requirements remain described in [User Home Page](https://github.com/InstaAd/Engineering-Wiki/wiki/Feature-%E2%80%90-User-Home-Page) and the related existing Jira issues. This page records only the signed-in UI observed during review.

### First organization Customer pilot

The first organization Customer scenario is documented in [First Organization Customer Pilot Readiness](https://github.com/InstaAd/Engineering-Wiki/wiki/First-Organization-Customer-Pilot-Readiness). The customer needs one organization Customer account for campaign activity across 3–5 sites in its buildings. Screen ownership remains separate: two pilot devices are InstaAd-owned and the remaining devices are owned by independent Hosts. The customer organization must not be treated as owner of Host/InstaAd inventory or given Host privileges solely because the devices are installed at customer sites.

Before onboarding this client, verify organization creation/Admin assignment, active workspace selection, Member permissions, site authority and the cross-owner campaign access model. Existing workspace UI does not by itself confirm these controls or the multi-site campaign behavior.

## 2. Workspace workflow and sample UI

```mermaid
flowchart TD
    A[Complete account mandatory details] --> B[Verify and activate account]
    B --> C[Open My Organizations]
    C --> D{Choose workspace}
    D -->|Existing| E[Set Active]
    D -->|New| F[Create Workspace]
    E --> G[Active workspace shown in app header]
    F -. creation and validation behavior to verify .-> G
    G --> H[Use role-permitted app features]
```

```text
+------------------------------------------------------------------+
| My Organizations                         [Refresh] [Create Workspace]|
+------------------------------------------------------------------+
| Organizations                                                    |
| Personal Org / handle        Personal Workspace   OWNER  1       |
|                                            [Set Active]           |
| Business Org / handle        Business            OWNER  1        |
|                                            [Set Active]           |
| Current workspace                                  Active Context|
+------------------------------------------------------------------+
```

This is a schematic transcription of the observed list, not a pixel-accurate screenshot. Workspace creation and switching were not submitted.

## 3. Organization list

**Route:** `/my-organizations`

The page is titled “My Organizations” and says it supports managing workspaces, members, and invitations. The observed list showed:

- Personal and business workspace entries
- Workspace name and organization handle
- Account role (the observed account was marked OWNER)
- Member count
- Active Context indicator for the current workspace
- Set Active actions for other workspaces
- Create Workspace action

The app's header reflects the active workspace. Workspace creation, changing active context, member management, and invitations were not submitted or verified end to end.

## 4. Existing wiki and Jira mapping

| Application feature | Existing wiki/Jira reference | Scope note |
|---|---|---|
| Workspace list and active context | [User Home Page](https://github.com/InstaAd/Engineering-Wiki/wiki/Feature-%E2%80%90-User-Home-Page), feature [IA-85](https://insta-ad.atlassian.net/browse/IA-85); Organizations/Teams/Workspaces [IA-108](https://insta-ad.atlassian.net/browse/IA-108), Workspaces story [IA-113](https://insta-ad.atlassian.net/browse/IA-113) | Current UI shows workspace selection and active-context state. |
| Admin and Member experiences | [User Home Page](https://github.com/InstaAd/Engineering-Wiki/wiki/Feature-%E2%80%90-User-Home-Page), [IA-90](https://insta-ad.atlassian.net/browse/IA-90), [IA-94](https://insta-ad.atlassian.net/browse/IA-94) | Future role-specific home-page requirements remain in the existing wiki. |
| Teams, invitations, access rights, role assignment | [IA-108](https://insta-ad.atlassian.net/browse/IA-108), related stories in User Home Page section 10 | The current session did not verify these interactions; see existing requirements and stories. |

## 5. Related documentation

- [User Home Page](https://github.com/InstaAd/Engineering-Wiki/wiki/Feature-%E2%80%90-User-Home-Page)
- [Sign-up and Login](https://github.com/InstaAd/Engineering-Wiki/wiki/Feature-%E2%80%90-Sign%E2%80%90up-and-Login)
- [User Account Host Flow](https://github.com/InstaAd/Engineering-Wiki/wiki/Sign-up-and-Login-Host-Flow)
- [User Account Customer Flow](https://github.com/InstaAd/Engineering-Wiki/wiki/Sign-up-and-Login-Customer-Flow)
- [First Organization Customer Pilot Readiness](https://github.com/InstaAd/Engineering-Wiki/wiki/First-Organization-Customer-Pilot-Readiness)
