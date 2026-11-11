[Back to Feature: Sign‐up and Login (FEAT-002)](https://github.com/InstaAd/Engineering-Wiki/wiki/Feature:-Sign%E2%80%90up-and-Login)

# Sign‐up and Login: Customer flow

Field | Details
-- | --
Parent feature | FEAT-002 Sign-up and Login
Related feature | FEAT-001 Sign-up and Account Onboarding
User type | Customer (resource user)
Other user type | [Host flow](https://github.com/InstaAd/Engineering-Wiki/wiki/Sign-up-and-Login-Host-Flow)
Status | Draft
Last updated | 2026-11-11

## 1. Summary

A Customer wants to use the software and access the resources. The Customer flow starts once the account is active. The role is not chosen at sign-up: the user lands on the Customer page after activation and fills in the Customer-specific details there.

## 2. Who is a Customer

* A Customer is a resource user (see section 3 of the parent page).
* Host / Customer applies to the whole organisation. An organisation always has an organisation admin, who is set when the organisation is created.
* A Customer can also be a Host, and the other way round (see section 5).

## 3. Flow

```mermaid
flowchart TD
    A[Account is active] --> B[User lands on the Customer page]
    B --> C[User fills in the Customer details]
    C --> D[Browse and use resources]
    B -.-> E[Open the Host pathway]
```

## 4. Steps

1. **Account is active.** All mandatory sign-up fields were provided when the account was created, and the phone number (and, for email/password sign-ups, the email) is verified. An inactive user sees only the home page with a message to verify the account.
2. **Land on the Customer page.** The user opens the Customer part of the application. Role selection is not a mandatory sign-up field.
3. **Fill in the Customer details.** The user fills in the relevant Customer fields on that page to use the Customer functionality. [Customer-specific fields to be confirmed]
4. **Browse and use resources.** The Customer browses and accesses the resources. [Browsing and booking steps to be confirmed]

## 5. Opening the Host pathway

1. The Customer clicks the button for the Host part of the application.
2. The system asks for confirmation: "Yes, continue as Host".
3. The Customer completes the steps for the Host pathway (see the [Host flow](https://github.com/InstaAd/Engineering-Wiki/wiki/Sign-up-and-Login-Host-Flow)).

## 6. Rules

Rule | Detail
-- | --
Role is the type of user | It is separate from the account type (Personal or Organisation) in FEAT-001
Not part of sign-up | Role selection is not a mandatory sign-up field
Combined roles | A Customer can also be a Host; the second pathway is opened later with one confirmation
Organisations | Host / Customer applies to the whole organisation, which always has an admin

## 7. Open questions

1. Which fields does a Customer fill in when first landing on the Customer page?
2. Does a Customer need any approval before using a resource?
