## **/get-user-list**
* **Use:** Retrieve a complete list of all active users in the system with their basic information and roles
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

## **/create-multiple-users**
* **Use:** Create multiple users by uploading a CSV file containing user data
* **Method:** POST
* **Request body:**
   * CSV file upload (multipart/form-data)
   * Required CSV columns: 
      * `role_id`
      * `department_id`
      * `user_name`
      * `password`
      * `workstation`
      * `email`
      * `phone_number`
* **Response:**
   * `total_records`: Number of records processed
   * `created`: Number of users successfully created
   * `failed`: Number of failed creations
   * `errors`: Array of error objects with `row_number` and `error` details
* **Errors:**
   * 400: "No CSV file uploaded"
   * 500: "Internal server error"

## **/create-user**
* **Use:** Create a new user in the system (admin functionality)
* **Method:** POST
* **Request body:**
   * `role_id`
   * `department_id`
   * `user_name`
   * `password`
   * `workstation`
   * `email`
   * `phone_number`
* **Response:**
   * `message`: "User created successfully"
* **Errors:**
   * 400: Validation errors for missing or invalid fields
   * 500: "Internal server error"

## **/update-user/:user_id**
* **Use:** Update existing user data
* **Method:** PUT
* **Params:**
   * `user_id`
* **Request body (optional fields):**
   * `role_name`
   * `department_name`
   * `user_name`
   * `workstation`
   * `email`
   * `phone_number`
* **Response:**
   * `message`: "User updated successfully" or "No changes detected, user data is up to date"
   * `updated_fields`: Array of fields that were changed
* **Errors:**
   * 400: "Invalid role name provided" | "Invalid department name provided" | "Username already in use by another user" | "Email already in use by another user"
   * 404: "No information found for the user"
   * 500: "Internal server error"

## **/delete-user/:user_id**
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