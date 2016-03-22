#Third-party Services

Integration information such as credentials or API keys are kept on the server in environment variables provided through the hosting provider interface. They do not appear in the public code. The environment variables are accessed by code in server/config/environment/

##Components

###Mailgun
Email notifications, password resets
http://status.mailgun.com/

###AWS S3
Uploaded file storage (attachments, PDFs, videos)
http://status.aws.amazon.com/

##Hosting
The app currently runs on these services, though any NodeJS+MongoDB platform is fine. The connection string for Mongo can be adjusted in server/config/environment/production.js

###Heroku
Website
https://status.heroku.com/

###Mongolabs
Database
http://status.mlab.com/