# Coconsülting API Wiki
<img src="https://res.cloudinary.com/dw3ipwzwz/image/upload/v1749059816/Logo101Cocons%C3%BClting_p04mhi.png" alt="Logo" width="100" height="100">

The purpose of this document it to be used as a guide for our frontend team in order to access the endpoints defined in the [Backend Repository](https://github.com/101-Coconsulting/TC3005B.501-Backend) but in essence, any external tool that wishes to consume these endpoints should also reference the structure defined here.

## Routes
The entire API is routed based on `https://[IP]:[PORT]/api/user/[endpoint]` if the port used for the backend was left as the default one. 

>[!NOTE]
This route is only temporary and will be changed to an ip address inside the 'Nube' network once the deployment has been made.

### The following roles were defined based on the different user stories defined for the project:
1. **[user:](https://github.com/101-Coconsulting/TC3005B.501-Backend/wiki/_new#user)** concerned with general details about a user as well as the login/logout
2. **applicant:** includes endpoints related to the creation or modification of a request on behalf of the person making the request
3. **admin:** addresses user management such as creating, updating or deleting a user
4. **accounts-payable:** approves the budget assigned to a request as well as validates the expense documents uploaded by applicants
5. **authorizer:** handles approving or rejecting a travel request
6. **travel-agent:**  manages attending a travel request on behalf of the travel agent
7. **files:** includes endpoints related to the files uploaded to justify expenses made in a travel
