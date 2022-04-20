Welcome to the 2022-group1-E-Commerce-Portal wiki!

Dockle has identified the potential vulnerabilities for us in this report. 
we observed fatal and warning errors in the report
1.  
"code": "CIS-DI-0010",
      "title": "Do not store credential in environment variables/files",
      "level": "FATAL",
      "alerts": [
        "Suspicious filename found : bookshop/settings.py (You can suppress it with \"-af settings.py\")"
		
This is a false positive as the codes contain keyword such as key. we have variables that is named key so we have updated it. 

2.
      "code": "CIS-DI-0001",
      "title": "Create a user for the container",
      "level": "WARN",
      "alerts": [
        "Last user should not be root"

we have fixed this in dockerfile by adding a user. 

![image](https://user-images.githubusercontent.com/4710770/164214209-cd9c4da4-0590-46de-8d98-ca61b93d95a4.png)
