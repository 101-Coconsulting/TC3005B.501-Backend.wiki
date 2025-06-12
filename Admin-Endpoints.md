# Admin Endpoints

**/get-user-list**
* **Use:** Retrieve a complete list of all users in the system with their basic information and roles
* **Method:** GET
* **Params:** None
* **Response:**
   * Array of users, each including:
      * `user_id`
      * `user_name`
      * `email`
      * `role_name`
      * `department_name`
      * `phone_number`
* **Errors:**
   * 404: "No users found"
   * 500: "Internal server error"

**/create-multiple-users**
* **Use:** Create multiple users by uploading a CSV file containing user data
* **Method:** POST
* **Request body:**
   * CSV file upload (multipart/form-data)
* **Response:**
   * Result object with creation status and details
* **Errors:**
   * 400: "No CSV file uploaded"
   * 500: "Internal server error"

**/create-user**
* **Use:** Create a new user in the system (admin functionality)
* **Method:** POST
* **Request body:**
   * User data object containing user information
* **Response:**
   * `message`: "User created successfully"
* **Errors:**
   * 500: "Internal server error"

**/update-user/:user_id**
* **Use:** Update existing user data
* **Method:** PUT
* **Params:**
   * `user_id`
* **Request body:**
   * User data object with fields to update
* **Response:**
   * Updated user data result
* **Errors:**
   * 500: "Internal server error"

**/deactivate-user/:user_id**
* **Use:** Deactivate a user account (set active status to false)
* **Method:** PUT
* **Params:**
   * `user_id`
* **Response:**
   * `message`: "User successfully deactivated"
   * `user_id`
   * `active`: false
* **Errors:**
   * 404: "User not found"
   * 500: "Unexpected error while deactivating user"