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

## Endpoints
### User
- /get-user-data/:user_id:
    - **Use:** Obtain a particular user's information
    - **Method:** GET
    - **Params:**
        - user_id
    - **Response:**
        - user_id
        - user_name
        - email
        - phone_number
        - workstation
        - department_name
        - costs_center
        - creation_date
        - role_name
    - **Errors:**
        - 400: "Invalid user ID format"
        - 404: "No information found for the user"
        - 500: "Internal server error"

- /login
    - **Use:** Access the portal based on the account's permissions and past activity
    - **Method:** POST
    - **Request body:**
        - username
        - password
    - **Response:**
        - token
        - role
        - username
        - user_id
        - department_id
    - **Errors:**
        - 401: error message

- /logout
    - **Use:** Terminate the user's session and clear authentication cookies
    - **Method:** GET
    - **Response:**
        - message: "Logout successful"
    - **Cookies Cleared:**
        - token
        - role
        - username
        - id
        - department_id
    - **Errors:**
        - 500: "Internal server error"

- /get-travel-request/:request_id:
    - **Use:** Retrieve detailed information about a specific travel request
    - **Method:** GET
    - **Params:**
        - request_id
    - **Response:**
        - request_id
        - request_status
        - notes
        - requested_fee
        - imposed_fee
        - request_days
        - creation_date
        - user_name
        - user_email
        - user_phone_number
    - **Errors:**
        - 404: "Travel request not found"
        - 500: "Internal server error"

- /get-travel-requests/:dept_id/:status_id/:n:
    - **Use:** Retrieve the last `n` travel requests for a specific department and status
    - **Method:** GET
    - **Params:**
        - dept_id
        - status_id
        - n (number of requests to return)
    - **Response:**
        - List of travel requests, each including:
            - request_id
            - user_id
            - destination_country
            - beginning_date
            - ending_date
            - request_status
    - **Errors:**
        - 404: "No travel requests found"
        - 500: "Internal server error"

- /get-user-wallet/:user_id:
    - **Use:** Retrieve the wallet balance and travel count for a specific user in order to send a refund
    - **Method:** GET
    - **Params:**
        - user_id
    - **Response:**
        - user_id
        - user_name
        - wallet
    - **Errors:**
        - 404: "No user with id {user_id}"
        - 500: "Internal server error"




