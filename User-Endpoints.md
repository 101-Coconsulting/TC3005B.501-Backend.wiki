## /get-user-data/:user_id
- **Use:** Obtain a particular user's information  
- **Method:** GET  
- **Params:**  
  - `user_id`  
- **Response:**  
  - `user_id`  
  - `user_name`  
  - `email`  
  - `phone_number`  
  - `workstation`  
  - `department_name`  
  - `costs_center`  
  - `creation_date`  
  - `role_name`  
- **Errors:**  
  - 400: "Invalid user ID format"  
  - 404: "No information found for the user"  
  - 500: "Internal server error"  

## /login
- **Use:** Access the portal based on the account's permissions and past activity  
- **Method:** POST  
- **Request body:**  
  - `username`  
  - `password`  
- **Response:**  
  - `token`  
  - `role`  
  - `username`  
  - `user_id`  
  - `department_id`  
- **Errors:**  
  - 401: error message  

## /logout
- **Use:** Terminate the user's session and clear authentication cookies  
- **Method:** GET  
- **Response:**  
  - message: "Logout successful"  
- **Cookies Cleared:**  
  - `token`  
  - `role`  
  - `username`  
  - `id`  
  - `department_id`  
- **Errors:**  
  - 500: "Internal server error"  

## /get-travel-request/:request_id
- **Use:** Retrieve detailed information about a specific travel request  
- **Method:** GET  
- **Params:**  
  - `request_id`  
- **Response:**  
  - `request_id`  
  - `request_status`  
  - `notes`  
  - `requested_fee`  
  - `imposed_fee`  
  - `request_days`  
  - `creation_date`  
  - `user_name`  
  - `user_email`  
  - `user_phone_number`  
- **Errors:**  
  - 404: "Travel request not found"  
  - 500: "Internal server error"  

## /get-travel-requests/:dept_id/:status_id/:n
- **Use:** Retrieve the last `n` travel requests for a specific department and status  
- **Method:** GET  
- **Params:**  
  - `dept_id`  
  - `status_id`  
  - `n` (number of requests to return)  
- **Response:**  
  - List of travel requests, each including:  
    - `request_id`  
    - `user_id`  
    - `destination_country`  
    - `beginning_date`  
    - `ending_date`  
    - `request_status`  
- **Errors:**  
  - 404: "No travel requests found"  
  - 500: "Internal server error"  

## /get-user-wallet/:user_id
- **Use:** Retrieve the wallet balance and travel count for a specific user in order to send a refund  
- **Method:** GET  
- **Params:**  
  - `user_id`  
- **Response:**  
  - `user_id`  
  - `user_name`  
  - `wallet`  
- **Errors:**  
  - 404: "No user with id {user_id}"  
  - 500: "Internal server error"