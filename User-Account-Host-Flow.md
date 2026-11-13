[Back to Feature ‐ Sign‐up and Login (FEAT-002)](https://github.com/InstaAd/Engineering-Wiki/wiki/Feature-%E2%80%90-Sign%E2%80%90up-and-Login)

# Sign‐up and Login: Host flow

Field | Details
-- | --
Parent feature | FEAT-002 Sign-up and Login ([IA-4](https://insta-ad.atlassian.net/browse/IA-4))
Jira feature | [IA-177](https://insta-ad.atlassian.net/browse/IA-177) Host Pathway and Host Types, in workstream [IA-176](https://insta-ad.atlassian.net/browse/IA-176) Host Experience. Stories: [IA-178](https://insta-ad.atlassian.net/browse/IA-178) Choose the Host type, [IA-182](https://insta-ad.atlassian.net/browse/IA-182) Land on the Host page and fill in host details. Task: [IA-186](https://insta-ad.atlassian.net/browse/IA-186) Define the Host-specific fields
Related feature | FEAT-001 Sign-up and Account Onboarding
User type | Host (resource owner): Host type 1 and Host type 2
Other user type | [Customer flow](https://github.com/InstaAd/Engineering-Wiki/wiki/Sign-up-and-Login-Customer-Flow)
Status | Draft
Last updated | 2026-11-13

## 1. Summary

There are two main types of users, and each has its own page: the Customer and the Host. This page is for the Host. A Host is either **Host type 1**, who owns a resource, lists it in our application and controls it, or **Host type 2**, who provides rental space to assemble our resource and is paid for the space. A Host can be both types. The Host flow starts once the account is active. The role is not chosen at sign-up: the user lands on the Host page after activation and fills in the Host-specific details there.

## 2. Who is a Host

Host type | What the Host does | Control over the resource | Gets paid for
-- | -- | -- | --
Type 1 | Owns the resource and lists it in our application | The Host controls the resource | [to be confirmed]
Type 2 | Provides rental space to assemble our resource | None. We have full control of the resource | The rental space

* A Host is a resource owner (see section 3 of the parent page).
* A Host can be Host type 1, Host type 2, or both.
* Host / Customer applies to the whole organisation. An organisation always has an organisation admin, who is set when the organisation is created.
* A Host can also be a Customer, and the other way round (see section 5).

## 3. Flow

```mermaid
flowchart TD
    A[Account is active] --> B[User lands on the Host page]
    B --> C[User fills in the Host details]
    C --> D{Which Host type?}
    D -- Type 1 --> E[Create the resource and list it in the application]
    D -- Type 2 --> F[List the rental space]
    D -- Both --> E
    D -- Both --> F
    B -.-> G[Open the Customer pathway]
```

## 4. Steps

1. **Account is active.** All mandatory sign-up fields were provided when the account was created, and the account is verified and activated, either online (OTP) or by our backend team. An inactive user sees only the home page with a message to verify the account.
2. **Land on the Host page.** The user opens the Host part of the application. Role selection is not a mandatory sign-up field.
3. **Fill in the Host details.** The user fills in the relevant Host fields on that page to use the Host functionality. [Host-specific fields to be confirmed]
4. **Choose the Host type.** The user chooses Host type 1, Host type 2, or both. This is done in the settings or on the resources page when the Host opens it after login. The choice is required before a Host can create a resource or list their property.
5. **Host type 1: create the resource and list it.** The Host owns the resource, lists it in our application and controls it. [Resource and listing steps to be confirmed]
6. **Host type 2: list the rental space.** The Host lists the space where our resource will be assembled and is paid for the space. The Host has no control over the resource; we have full control. [Space listing steps to be confirmed]

**Sample UI workflow: Host**

<img width="900" alt="Host flow: sample UI workflow" src="https://github.com/InstaAd/Engineering-Wiki/wiki/images/ui-host-flow.png" />

## 5. Opening the Customer pathway

1. The Host clicks the button for the Customer part of the application.
2. The system asks for confirmation: "Yes, continue as Customer".
3. The Host completes the steps for the Customer pathway (see the [Customer flow](https://github.com/InstaAd/Engineering-Wiki/wiki/Sign-up-and-Login-Customer-Flow)).

## 6. Rules

Rule | Detail
-- | --
Role is the type of user | It is separate from the account type (Personal or Organisation) in FEAT-001
Not part of sign-up | Role selection is not a mandatory sign-up field
Host type 1 | Owns the resource, lists it in our application and controls it
Host type 2 | Provides rental space to assemble our resource, is paid for the space and has no control over the resource; we have full control
Both types | A Host can be Host type 1, Host type 2, or both
Type before listing | A Host must choose the Host type before creating a resource or listing a property
Combined roles | A Host can also be a Customer; the second pathway is opened later with one confirmation
Organisations | Host / Customer applies to the whole organisation, which always has an admin

## 7. Open questions

1. Which fields does a Host fill in when first landing on the Host page?
2. Can the Host type be changed later, and by whom in an organisation?
3. What does a Host see on the Host page before the Host type is chosen?
4. How does a Host type 1 get paid, and when?
5. How and when is a Host type 2 paid for the rental space (amount, frequency)?
6. Who assembles, installs and maintains our resource in the rental space?
