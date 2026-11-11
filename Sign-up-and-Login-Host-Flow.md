[Back to Feature: Sign‐up and Login (FEAT-002)](https://github.com/InstaAd/Engineering-Wiki/wiki/Feature:-Sign%E2%80%90up-and-Login)

# Sign‐up and Login: Host flow

Field | Details
-- | --
Parent feature | FEAT-002 Sign-up and Login
Related feature | FEAT-001 Sign-up and Account Onboarding
User type | Host (resource owner)
Other user type | [Customer flow](https://github.com/InstaAd/Engineering-Wiki/wiki/Sign-up-and-Login-Customer-Flow)
Status | Draft
Last updated | 2026-11-11

## 1. Summary

A Host owns a resource and either runs it themselves or provides space for our application to run it. The Host flow starts once the account is active. The role is not chosen at sign-up: the user lands on the Host page after activation and fills in the Host-specific details there.

## 2. Who is a Host

* A Host is a resource owner (see section 3 of the parent page).
* There is one Host type. A Host can run the resource themselves, provide space for our application to run it, or do both.
* Host / Customer applies to the whole organisation. An organisation always has an organisation admin, who is set when the organisation is created.
* A Host can also be a Customer, and the other way round (see section 5).

## 3. Flow

```mermaid
flowchart TD
    A[Account is active] --> B[User lands on the Host page]
    B --> C[User fills in the Host details]
    C --> D{Host sub-type chosen?}
    D -- No --> E[Choose sub-type in settings or on the resources page]
    D -- Yes --> F[Create a resource or list a property]
    E --> F
    B -.-> G[Open the Customer pathway]
```

## 4. Steps

1. **Account is active.** All mandatory sign-up fields were provided when the account was created, and the phone number (and, for email/password sign-ups, the email) is verified. An inactive user sees only the home page with a message to verify the account.
2. **Land on the Host page.** The user opens the Host part of the application. Role selection is not a mandatory sign-up field.
3. **Fill in the Host details.** The user fills in the relevant Host fields on that page to use the Host functionality. [Host-specific fields to be confirmed]
4. **Choose the Host sub-type.** The user chooses whether they run the resource themselves, provide space for our application to run it, or both. This is done in the settings or on the resources page when the Host opens it after login.
5. **Create a resource or list a property.** The choice in step 4 is required before a Host can do this. [Resource and listing steps to be confirmed]

## 5. Opening the Customer pathway

1. The Host clicks the button for the Customer part of the application.
2. The system asks for confirmation: "Yes, continue as Customer".
3. The Host completes the steps for the Customer pathway (see the [Customer flow](https://github.com/InstaAd/Engineering-Wiki/wiki/Sign-up-and-Login-Customer-Flow)).

## 6. Rules

Rule | Detail
-- | --
Role is the type of user | It is separate from the account type (Personal or Organisation) in FEAT-001
Not part of sign-up | Role selection is not a mandatory sign-up field
Sub-type before listing | A Host must choose the sub-type before creating a resource or listing a property
Combined roles | A Host can also be a Customer; the second pathway is opened later with one confirmation
Organisations | Host / Customer applies to the whole organisation, which always has an admin

## 7. Open questions

1. Which fields does a Host fill in when first landing on the Host page?
2. Can the Host sub-type be changed later, and by whom in an organisation?
3. What does a Host see on the Host page before the sub-type is chosen?
