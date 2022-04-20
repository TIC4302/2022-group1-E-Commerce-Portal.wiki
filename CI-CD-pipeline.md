**CI/CD Pipeline**

![image](https://user-images.githubusercontent.com/4710770/164214503-b9ab9fa7-7071-418e-b702-3ae1faad5b79.png)

1. Secret scan: scan repo for serets.

2. Build : This command builds images in the docker-compose. yml file. The job of the build command is to get the images ready to create containers

3. SCA: python safety check - find known security vulnerabilities in the python application

4. SAST : bandit check for common security issues in source codes

5. Container-scan: Dockle report 

6. Deploy : deply job is for deploying our codes to dockerhub
we have also set our secrets in our github repo and link to dockerhub 

7. DAST : Owasp ZAP scan 
A GitHub Action for running the OWASP ZAP Full Scan to perform Dynamic Application Security Testing (DAST).
