# JAB’R Project 3 Services Instructions Revature Repo  
***
* Angular GitHub Repo: https://github.com/revaturelabs/scrumboard-angular-example.git
* Microservices GitHub Repo: https://github.com/revaturelabs/scrumboard-microservices-example.git 
* Config yml files Repo: https://github.com/revaturelabs/scrumboard-config-files.git
***
# Original Repo: 
* Angular GitHub Repo: https://github.com/rbunning/JABR-Project-3-Angular 
* Microservices GitHub Repo: https://github.com/rbunning/JABR-Project-3-Services 
* Config yml files GitHub Repo: https://github.com/rbunning/JABR-Project-3-config-yml-files <br>
checkout branch localTestBranch for config yml files
***
To run the project locally: <br>
* Pull the files from the Angular and Microservices GitHub Repos
* Create new schemas in Oracle called (as shown in ddl.sql script in JABR-Project-3-Services GitHub Repository): 
 1. p3board 
 2. p3boardcomment 
 3. p3chart 
 4. p3story 
 5. p3task 
 6. p3user <br>
* Run ddl script under each schema as instructed in ddl.sql file 
* If you get errors about not having permission to allocate space in users tablespace: 
  1. Goto Other Users tab 
  2. For each p3* user, right click and select Edit User 
  3. Goto Quotas tab and check unlimited for Users tablespace
* Run dml scripts under the appropriate schema (Except Chart and Task) 
* Install Erlang (https://www.erlang-solutions.com/resources/download.html)
* Install RabbitMQ (https://www.rabbitmq.com/install-windows.html)
* Using Spring Tool Suite, check the application.yml in the config service file to verify that the localTestBranch is set as the default branch.
* Add the ojdbc7.jar dependency in the resources/static folder to the story, task, comment, chart services. 
* Do a Maven Update to get all the dependencies
* Start Spring Boot applications in the following order 
   1. Config 
   2. Eureka
   3. user 
   4. Zuul 
   5. board 
   6. story 
   7. task 
   8. comment 
   9. chart. 
* (Optional) Restart Zuul service to speed up the finding of services by Zuul. 
* Using Visual Studio Code, open JABR-Project-3-Angular folder Using integrated powershell terminal in Visual Studio Code, or any command line, run these commands: 
   1. npm install -g angular-cli (optional, if angular-cli is not installed globally) 
   2. If failed try npm install -g @angular/cli 
   3. npm install 
   4. npm update 
   5. npm start (ng serve will not work because we are using json proxy) 
* Using any Web Browser (Google Chrome recommended) Type localhost:4200 in the address bar to view the application
* To login to the application: 
   1. For least privilege: 
      Username: user Password: user 
   2. for most privilege: Username: scrum Password: scrum