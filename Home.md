Welcome to the amcCarePlanner wiki!

## Add email support to the project
   - Using Thymeleaf templating engine the system sends a number of emails by default:-
     1. New User Creation Welcome email
     2. New User Activation email (link that will activate them will be sent)
     3. Password Resent email with link
These templates can be found under this path of the project
/care-planner/src/main/resources/templates/mail

Configuring emails in Development profile
1. Open the application-dev.yml file /care-planner/src/main/resources/config/application-dev.yml
2. Under Spring add this configuration, you can use any gmail account as long as the Gmail Less Secure Apps option is enabled [Gmail Less Secure Apps](https://support.google.com/accounts/answer/6010255?hl=en), note, in .yml file the tabs (space) matter
3. 
  mail:
    host: smtp.gmail.com
    port: 587
    username: natpropreg@gmail.com
    password: Admin1234
    protocol: smtp
    tls: true
    properties.mail.smtp:
      auth: true
      starttls.enable: true
      ssl.trust: smtp.gmail.com
Configuring emails in Production profile
1. Open the application-dev.yml file /care-planner/src/main/resources/config/application-prod.yml
2. Follow step 2 and step 3 (same as the application-dev.yml) 

In both files (application-dev.yml and application-prod.yml) under 
    mail: # specific JHipster mail property, for standard properties see MailProperties
      from: natpropreg@gmail.com
      base-url: http://localhost:8080

Change the url to match your server or laptop url, otherwise emails sent to user will have localhost url