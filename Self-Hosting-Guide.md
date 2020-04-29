## Prerequisites
An AWS account.

## Setting up AWS Cognito
1.  Create a User Pool, and select "Review Defaults"

2.  Scroll down to the card that has "Email Delivery through Amazon SES" on it. Click the edit button. 

3.  Where the page says "Do you want to send emails through your Amazon SES Configuration?", click "No - Use Cognito". (Cognito limits the number of emails it sends per day, so if you're expecting large amounts of user traffic use Amazon SES)

4.  Customize your verification message however you like, leaving the verification type set to "code".

5.  Click "Save Changes".

6.  In the sidebar, click "Attributes"

7.  Under "How do you want your end users to sign in?", click "Email address or phone number", then "Allow email addresses"

8.  In the sidebar, click "Devices" 

9.  Under "Do you want to remember your user's devices?", click "No", then "Save Changes"

10.  In the sidebar, click "App Clients"

11.  Type your client name in the "App Client Name" input

12.  Make sure that "Generate Client Secret" is checked

13.  Under "Auth Flows Configuration", ensure that "Enable username password auth for admin APIs for authentication (ALLOW_ADMIN_USER_PASSWORD_AUTH)" is checked

14.  Click "Create App Client"

15.  In the sidebar, click "Review". Double check that everything looks correct, then click "Create Pool"
