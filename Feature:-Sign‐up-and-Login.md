</head>

<body lang=EN-GB style='tab-interval:.5in;word-wrap:break-word'>
<!--StartFragment-->


Field | Details
-- | --
Feature ID | FEAT-002
Owner (Product) | [Name]
Tech lead | [Name]
Designer | [Name]
Status | Draft
Related feature | FEAT-001 Sign-up and Account Onboarding   (starts after a successful sign-up or first login)
Last updated | [Date]



<h2><span lang=EN-US>1. Summary<o:p></o:p></span></h2>

<!--EndFragment-->
</body>


Users can create an account and log in using either **Google sign-in (SSO) or an email and password**. After sign-up, the account becomes active once the phone number (and, for email/password sign-ups, the email) is verified with a 6-digit OTP; active users continue to onboarding (FEAT-001). Returning users go straight to the product.


<h2><span lang=EN-US>2. Problem and Goals<o:p></o:p></span></h2>

**Problem:** Users need a quick, secure way to create an account and return to it, without being forced to manage yet another password if they do not want to.
**Goals:**
* Let users sign up and log in in under a minute.
* Offer two familiar methods: Google and email/password.
* Keep accounts secure (verified emails, strong passwords, safe password recovery).
* Make sure one person ends up with one account, even if they use both methods.


</head>

<body lang=EN-GB style='tab-interval:.5in;word-wrap:break-word'>
<!--StartFragment-->

<h2><span lang=EN-US>3. Users<o:p></o:p></span></h2>


<body lang=EN-GB style='tab-interval:.5in;word-wrap:break-word'>
<!--StartFragment-->


User | Description
-- | --
Resource owner | Owns a resource and runs it, or provides   space for our application to run the resources
Resource user | Wants to use the software and access the   resources
New user | Has no account and wants to sign up   (either type above)
Returning user | Has an account and wants to log in
User who forgot their password | Has an email/password account and cannot   log in
Invited user | Received an invitation to an organisation   and signs up or logs in to accept it



<!--EndFragment-->
</body>

**Role field at sign-up:** the role names stay **Screen Owner** (resource owner) and **Advertiser** (resource user). The role the user picks decides which onboarding path they see first (see section 6.1).


**Decided:**
•	One Host type. A Host can either run the resource themselves or provide space for our application to run it, and can be in both sub-types. This choice is made after sign-up, in the settings or on the resources page when the Host opens it after login. The choice is required before a Host can create a resource or list their property.
•	Host and Customer can be combined. A Host can also be a Customer and the other way round. At sign-up the user chooses one pathway. To open the other later, the user clicks the button for that part of the application (as on Airbnb), confirms with "Yes, continue as Customer" or "Yes, continue as Host", and then completes the steps for that pathway.
•	Organisations: Host / Customer applies to the whole organisation. An organisation always has an organisation admin, who is set when the organisation is created.
•	Admin transfer: the admin role is transferred by sending a confirmation to both the old and the new admin's email. The confirmation stays valid for 10 minutes, and the new admin must already be a member of the organisation. If the old admin's email is no longer reachable, we, as the application owner, make the transfer through backend calls.
•	Personal accounts: the user has only one role. A personal account has one user and no team members, so it has the full access that an organisation admin has, but the interface does not label the user as an admin.

<img width="900" height="587" alt="image" src="https://github.com/user-attachments/assets/85880cf5-d5d7-4e22-b505-80c19c3e8a79" />

second pathway and admin transfer · 2 flows
A user opens the other pathway with one confirmation. An admin transfer needs a confirmation from both the old and the new admin within 10 minutes; if the old admin’s email is not reachable, the application owner makes the transfer through the backend.
<h2><span lang=EN-US>4. Scope <o:p></o:p></span></h2>
**In scope:**
•	Sign-up and login with Google
•	Sign-up and login with email and password
•	Email OTP verification (email/password sign-ups only) and phone SMS OTP verification (all sign-ups); both required to activate the account
•	Forgot and reset password
•	Logout and session handling
•	Handling of accounts that use both methods
**Out of scope (this version):**
•	Multi-factor authentication (MFA)
•	Passwordless login (magic links)
•	Phone number sign-in
<h2><span lang=EN-US>5. User Flows <o:p></o:p></span></h2>
 
<img width="900" height="601" alt="image" src="https://github.com/user-attachments/assets/bc47437b-f689-491e-b574-a541551b797d" />

sign-up and account activation · 2 methods, 1 decision
Both sign-up methods end in an inactive account. It becomes active only when the phone number (and, for email/password sign-ups, the email) is verified with a 6-digit OTP, and the OTPs can be entered at any time.

