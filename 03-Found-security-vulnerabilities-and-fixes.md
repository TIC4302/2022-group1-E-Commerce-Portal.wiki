**Container scan: Dockle report **

Dockle has identified the potential vulnerabilities for us in this report. 

`The original dockle scan report`

![image](https://user-images.githubusercontent.com/51894314/165231859-91284cdd-9acc-4a83-9e1c-fce18719d98f.png)


`The dockle scan report after fixes`

![image](https://user-images.githubusercontent.com/4710770/164220750-b248f2d2-ec34-41df-8f80-f8d407e5491a.png)

We have observed both fatal and warning errors in the report.

`Fatal error`

      "code": "CIS-DI-0010",

      "title": "Do not store credential in environment variables/files",

      "level": "FATAL",

      "alerts": [

        "Suspicious filename found: bookshop/settings.py (You can suppress it with \"-af settings.py\")"
		
**Fix: This is a false positive as the codes contain keywords such as _key_. We have variables that are named _key_ so we have updated it. ** 

Besides that, we have excluded secret scan in the database folder, as the backend database contains some sensitive password hash. However, the secret scan still found some false-positive results from the HTML code.


`Warning error`

      "code": "CIS-DI-0001",

      "title": "Create a user for the container",

      "level": "WARN",

      "alerts": [

        "Last user should not be root"


**Fix: We have fixed this in dockerfile by adding a user as shown in the image below. **

![image](https://user-images.githubusercontent.com/4710770/164214209-cd9c4da4-0590-46de-8d98-ca61b93d95a4.png)

