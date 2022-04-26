**CI/CD Pipeline**

The workflow of the CICD pipeline
![image](https://user-images.githubusercontent.com/4710770/164214503-b9ab9fa7-7071-418e-b702-3ae1faad5b79.png)

1. Secret scan: Scan repo for secrets. 
We have excluded secret scan in the database folder, as the backend database contains some sensitive password hash and some html pages which may caused some false-positive results.

2. Build: This command builds images in the docker-compose. yml file. The job of the build command is to get the images ready to create containers.

3. SCA scan: Python safety check - to safety checks he installed dependencies for known security vulnerabilities in the python application. A SCA safety log will be produced from this scan. 
![image](https://user-images.githubusercontent.com/51894314/165231003-b073f21e-b73a-48fe-a653-3a6b9ab09d84.png)


4. SAST scan: Bandit check - to scan for common security issues in source codes. A bandit check log will be produced from this scan.
![image](https://user-images.githubusercontent.com/51894314/165231109-200c1f39-53bb-4024-9f42-6365215de3f5.png)


5. Container-scan: Vulnerability scanning for Docker images allows us to review the security state of the container images and take actions to fix issues identified during the scan. A Dockle report will be produced from this scan.
![image](https://user-images.githubusercontent.com/51894314/165231361-0b6073aa-cfc0-4250-b272-84ab7bf6b2a9.png)


6. Deploy: Deploy job is for deploying our codes to Dockerhub. We have also set our secrets in our GitHub repo and link to Dockerhub. 

7. DAST : Owasp ZAP scan. A GitHub Action for running the OWASP ZAP Full Scan to perform Dynamic Application Security Testing (DAST).
