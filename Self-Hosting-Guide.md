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

## Setting up AWS RDS
### Step 1: Spinning up the database
1. Navigate to RDS console

2. Click "Create Database"

3. Under "Engine Options", choose "MySQL"

4. Ensure that the MySQL version is "5.7.22" -- at the time of writing this, the mysql npm package had trouble working with higher versions of MySQL

5. In the options below, choose whatever best suits your needs. My hosted version of check-listify currently uses the free tier template.

6. Ensure that your DB instance identifier is named properly, and that the "Master Username" and "Master Password" inputs are filled out.

7. Click "Create Database"

### Step 2: Creating the tables
1. user table schema 
`
CREATE TABLE 'users' (
  'Id' varchar(100) NOT NULL,
  'ThemeId' int(11) DEFAULT NULL,
  'LineThrough' tinyint(1) DEFAULT NULL,
  'Opacity' tinyint(1) DEFAULT NULL,
  'themeName' varchar(100) DEFAULT NULL,
  PRIMARY KEY ('Id')
) ENGINE=InnoDB DEFAULT CHARSET=latin1 COMMENT='Table for users account config data'
`

2. checklist schema
`
CREATE TABLE 'checklists' (
  'Id' int(11) NOT NULL AUTO_INCREMENT,
  'UserId' varchar(100) DEFAULT NULL,
  'Title' varchar(200) DEFAULT NULL,
  'Pinned' tinyint(1) DEFAULT NULL,
  PRIMARY KEY ('Id'),
  KEY 'UserId' ('UserId'),
  CONSTRAINT 'checklists_ibfk_1' FOREIGN KEY ('UserId') REFERENCES 'users' ('Id')
) ENGINE=InnoDB AUTO_INCREMENT=232 DEFAULT CHARSET=latin1
`

3. checklist_items schema
`
CREATE TABLE 'checklist_items' (
  'Id' int(11) NOT NULL AUTO_INCREMENT,
  'UserId' varchar(100) DEFAULT NULL,
  'Name' varchar(350) DEFAULT NULL,
  'Checked' tinyint(1) DEFAULT NULL,
  'ChecklistId' int(11) DEFAULT NULL,
  PRIMARY KEY ('Id'),
  KEY 'UserId' ('UserId'),
  KEY 'ChecklistId' ('ChecklistId'),
  CONSTRAINT 'checklist_items_ibfk_1' FOREIGN KEY ('ChecklistId') REFERENCES 'checklists' ('Id') ON DELETE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=301 DEFAULT CHARSET=latin1
`

4. error schema
`
CREATE TABLE 'errors' (
  'Id' int(11) NOT NULL AUTO_INCREMENT,
  'Ip' varchar(100) DEFAULT NULL,
  'Message' text,
  PRIMARY KEY ('Id')
) ENGINE=InnoDB AUTO_INCREMENT=37 DEFAULT CHARSET=latin1
`

## Hosting on AWS Lightsail 
### Step 1: Creating the instance
1. Navigate to the AWS Lightsail console

2. Click "Create Instance"

3. Under "Select a platform", click "Linux/Unix"

4. Under "Select a blueprint", click "Apps + OS" then "Node.js"

5. Name your instance something recognizable, then click "Create instance"

6. Under the "Networking" tab in the AWS console, click "Create static IP"

7. Select your recently created instance, name the IP something recognizable, then click "Create"

### Step 2: Setting up the application
1. From the AWS lightsail console, SSH into your instance

2. Cd into the "stack" directory, then mkdir "apps", then cd into the "apps" directory

3. Clone the repository (if you keep getting an error along the lines of "permission denied", prefix your command with "sudo")

4. Cd into '/check-listify/client', then run "npm install"

5. Create a .env file, then edit it using nano

6. Inside the .env file, add the following code
`VUE_APP_ENVIRONMENT={your environment, probably prod}`

7. Edit the file '/src/utils/getBaseUrl.js' using nano, changing the returned URLs to whatever URL your app is using (Note: in the future, the url will likely be pulled directly out of the .env file instead of hardcoded here)

8. Run "npm build"

9. Cd into '/check-listify/server', then run "npm install"

10. Create a .env file, then edit it using nano. Add the the following code
`
PORT={the port you want to the server to run on}
AWS_SECRET_ACCESS_KEY={pull this from the security credentials page of your AWS account}
AWS_ACCESS_KEY_ID={pull this from the security credentials page of your AWS account}
AWS_REGION={whatever region your cognito user pool is operating out of}
AWS_CLIENT_ID={pull this from your cognito user pool, under the "app clients" tab}
AWS_COGNITO_SECRET_HASH={pull this from your cognito user pool, under the "app clients" tab. the field you're looking for is "App Client Secret".}
AWS_USER_POOL_ID={pull this from your cognito user pool}
SERVER_NAME={whatever you named your cognito server}
AWS_RDS_HOST={pull this from your AWS RDS console}
AWS_RDS_PORT={pull this from your AWS RDS console}
AWS_RDS_USER={the master user you created for the RDS db}
AWS_RDS_PASSWORD={the master password you created for the RDS db}
AWS_RDS_DATABASE={the name of your database}
`

11. create a file called "jwks.json"

12. In a seperate browser tab, navigate to the following url https://cognito-idp.{your AWS region}.amazonaws.com/{your cognito user pool id}/.well-known/jwks.json

13. WARNING: POOR PRACTICE AHEAD! In all honesty, I used trial and error to determine which one of the keys at the above URL worked -- copy and paste one of the keys given into the "jwks.json" file -- if your JWTs fail to verify on any of the api routes with the "hasValidJwt" middleware, try the other key given at the URL in step 12.

14. Run "node index.js" to ensure that everything is working. Barring any errors, stop the server and run "forever start index.js"

### Step 3: Setting up the reverse proxy
1. Edit the file '/opt/bitnami/apache2/conf/bitnami/bitnami.conf' with nano

2. Add the following code under the XML '<VirtualHost _default_:80> and '<VirtualHost _default_:443>'
`
ProxyPass / http://localhost:{whatever port your express server is running on}/
ProxyPassReverse / http:localhost:{whatever port your express server is running on}/
`

3. Run the command 'sudo /opt/bitnami/ctlscript.sh restart apache'

### Step 4: Setting up HTTPS 
After getting all your DNS setup sorted out, look at the following the guides to get your app setup with HTTPS. [Basic Guide](https://docs.bitnami.com/aws/faq/administration/generate-configure-certificate-letsencrypt/). [Advanced Guide](https://docs.bitnami.com/aws/how-to/understand-bncert/)
