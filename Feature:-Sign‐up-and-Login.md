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


