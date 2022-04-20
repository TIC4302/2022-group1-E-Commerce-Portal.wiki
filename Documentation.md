Welcome to the 2022-group1-E-Commerce-Portal wiki!

![image](https://user-images.githubusercontent.com/4710770/164214503-b9ab9fa7-7071-418e-b702-3ae1faad5b79.png)

1. Secret scan: scan repo for serets.

2. Build : This command builds images in the docker-compose. yml file. The job of the build command is to get the images ready to create containers

3. SCA: python safety check - find known security vulnerabilities in the python application

4. SAST : bandit check for common security issues in source codes

5. Container scan: Dockle report 

Dockle has identified the potential vulnerabilities for us in this report. 
we observed fatal and warning errors in the report
#Fatal error
"code": "CIS-DI-0010",
      "title": "Do not store credential in environment variables/files",
      "level": "FATAL",
      "alerts": [
        "Suspicious filename found : bookshop/settings.py (You can suppress it with \"-af settings.py\")"
		
This is a false positive as the codes contain keyword such as key. we have variables that is named key so we have updated it. 

#Warning error
      "code": "CIS-DI-0001",
      "title": "Create a user for the container",
      "level": "WARN",
      "alerts": [
        "Last user should not be root"

we have fixed this in dockerfile by adding a user. 

![image](https://user-images.githubusercontent.com/4710770/164214209-cd9c4da4-0590-46de-8d98-ca61b93d95a4.png)


5. Deploy : deply job is for deploying our codes to dockerhub
we have also set our secrets in our github repo and link to dockerhub 


6. DAST : Owasp ZAP scan 
A GitHub Action for running the OWASP ZAP Full Scan to perform Dynamic Application Security Testing (DAST).