# Applicant Endpoints

## /get-cc/:user_id
- **Use:** Retrieve the department name and cost center for a user
- **Method:** GET
- **Params:**
  - `user_id`
- **Response:**
  - `department_name`: Name of the department
  - `costs_center`: Associated cost center
- **Errors:**
  - 404: "Cost center not found for user_id {user_id}"
  - 500: "Internal Server Error"

## /create-travel-request/:user_id
- **Use:** Create a travel request for a user
- **Method:** POST
- **Params:**
  - `user_id`
- **Body (application/json):**
  - `request_status_id` (integer, required): ID of the request status
  - `origin_country_name` (string, required): Origin country code
  - `origin_city_name` (string, required): Origin city code
  - `destination_country_name` (string, required): Destination country code
  - `destination_city_name` (string, required): Destination city code
  - `beginning_date` (string, required, format `YYYY-MM-DD`): Start date
  - `beginning_time` (string, required, format `HH:MM:SS`): Start time
  - `ending_date` (string, required, format `YYYY-MM-DD`): End date
  - `ending_time` (string, required, format `HH:MM:SS`): End time
  - `requested_fee` (number, float, optional): Requested fee
  - `imposed_fee` (number, float, optional): Imposed fee
  - `plane_needed` (boolean, optional): Whether plane is needed
  - `hotel_needed` (boolean, optional): Whether hotel is needed
  - `notes` (string, optional): Additional notes
  - `additionalRoutes` (array of objects, optional): Additional routes, each with:
    - `destination_country_name` (string)
    - `destination_city_name` (string)
    - `beginning_date` (string, format `YYYY-MM-DD`)
    - `beginning_time` (string, format `HH:MM:SS`)
    - `ending_date` (string, format `YYYY-MM-DD`)
    - `ending_time` (string, format `HH:MM:SS`)
    - `plane_needed` (boolean)
    - `hotel_needed` (boolean)
- **Response (201):**
  - `requestId` (integer)
  - `message` (string)
- **Errors:**
  - 400: "Invalid input"
  - 500: "Internal Server Error"

## /edit-travel-request/:user_id
- **Use:** Edit an existing travel request for a user
- **Method:** PUT
- **Params:**
  - `user_id`
- **Body (application/json):**
  - `request_status_id` (integer, required): ID of the request status
  - `origin_country_name` (string, required): Origin country code
  - `origin_city_name` (string, required): Origin city code
  - `destination_country_name` (string, required): Destination country code
  - `destination_city_name` (string, required): Destination city code
  - `beginning_date` (string, required, format `YYYY-MM-DD`): Start date
  - `beginning_time` (string, required, format `HH:MM:SS`): Start time
  - `ending_date` (string, required, format `YYYY-MM-DD`): End date
  - `ending_time` (string, required, format `HH:MM:SS`): End time
  - `requested_fee` (number, float, optional): Requested fee
  - `imposed_fee` (number, float, optional): Imposed fee
  - `plane_needed` (boolean, optional): Whether plane is needed
  - `hotel_needed` (boolean, optional): Whether hotel is needed
  - `notes` (string, optional): Additional notes
  - `additionalRoutes` (array of objects, optional): Additional routes, each with:
    - `destination_country_name` (string)
    - `destination_city_name` (string)
    - `beginning_date` (string, format `YYYY-MM-DD`)
    - `beginning_time` (string, format `HH:MM:SS`)
    - `ending_date` (string, format `YYYY-MM-DD`)
    - `ending_time` (string, format `HH:MM:SS`)
    - `plane_needed` (boolean)
    - `hotel_needed` (boolean)
- **Response (200):**
  - Updated travel request object
- **Errors:**
  - 400: "Invalid input"
  - 500: "Internal Server Error"

## /cancel-travel-request/:request_id
- **Use:** Cancel a travel request if it has not yet reached the 'Atención Agencia de Viajes' stage (status_id ≤ 5)
- **Method:** PUT
- **Params:**
  - `request_id`
- **Response (200):**
  - `message`: "Travel request cancelled successfully"
  - `request_id`: ID of the cancelled request
  - `request_status_id`: 9
  - `active`: false
- **Errors:**
  - 400: "Request cannot be cancelled after reaching 'Atención Agencia de Viajes'"
  - 400: "Request has already been cancelled."
  - 401: "You are not authorized to cancel this request"
  - 404: "Travel request not found"
  - 500: "Unexpected error while cancelling request"

## /create-expense-validation
- **Use:** Create a batch of expense validations  
- **Method:** POST  
- **Body (application/json):**
  - `receipts` (array, required): List of receipt objects
    - Each item:
      - `receipt_type_id` (integer, required): ID of the receipt type (e.g., 1 for Comida, 2 for Vuelo)
      - `request_id` (integer, required)
      - `amount` (number, required)
- **Response (201):**
  - `count` (integer): Number of receipts created
  - `message` (string)
- **Errors:**
  - 400: "Invalid input"
  - 500: "Internal server error"

## /get-completed-requests/:user_id
- **Use:** Retrieve completed (Finalizado, Cancelado, Rechazado) travel requests for a user  
- **Method:** GET  
- **Params:**
  - `user_id` (path, integer, required)
- **Response (200):**
  - Array of objects, each with:
    - `request_id` (integer)
    - `origin_country` (string)
    - `destination_country` (string)
    - `beginning_date` (string, ISO 8601 date-time)
    - `ending_date` (string, ISO 8601 date-time)
    - `request_date` (string, formatted date)
    - `status` (string)
- **Errors:**
  - 400: "Invalid user ID"
  - 404: "No completed requests found for the user"
  - 500: "Internal server error"

## /get-user-request/:user_id
- **Use:** Retrieve full details of a travel request by ID  
- **Method:** GET  
- **Params:**
  - `user_id` (path, integer, required): ID of the travel request  
- **Response (200):**  
  - `request_id` (integer)  
  - `request_status` (string)  
  - `notes` (string)  
  - `requested_fee` (number, float)  
  - `imposed_fee` (number, float)  
  - `request_days` (number, float)  
  - `creation_date` (string, format `YYYY-MM-DD`)  
  - `user` (object):  
    - `user_name` (string)  
    - `user_email` (string)  
    - `user_phone_number` (string)  
  - `routes` (array of objects):  
    - `router_index` (integer)  
    - `origin_country` (string)  
    - `origin_city` (string)  
    - `destination_country` (string)  
    - `destination_city` (string)  
    - `beginning_date` (string, format `YYYY-MM-DD`)  
    - `beginning_time` (string, format `HH:MM:SS`)  
    - `ending_date` (string, format `YYYY-MM-DD`)  
    - `ending_time` (string, format `HH:MM:SS`)  
    - `hotel_needed` (boolean)  
    - `plane_needed` (boolean)  
- **Errors:**
  - 404: "No user request found"
  - 500: "Internal server error"


## /get-user-requests/:user_id
- **Use:** Retrieve a list of travel requests submitted by the user  
- **Method:** GET  
- **Params:**
  - `user_id` (path, integer, required): ID of the user  
- **Response (200):**
  - Array of objects, each with:
    - `request_id` (integer)
    - `destination_country` (string)
    - `beginning_date` (string, format `YYYY-MM-DD`)
    - `ending_date` (string, format `YYYY-MM-DD`)
    - `status` (string)
  - **Example:**
    ```json
    [
      {
        "request_id": 12312369,
        "destination_country": "Argentina",
        "beginning_date": "2025-02-15",
        "ending_date": "2025-03-20",
        "status": "En Proceso"
      }
    ]
    ```
- **Errors:**
  - 401: "Unauthorized access"
  - 404: "No user requests found"
  - 500: "Internal server error"

## /create-draft-travel-request/:user_id
- **Use:** Create a draft travel request for a user  
- **Method:** POST  
- **Params:**
  - `user_id` (path, integer, required): ID of the user in the database
- **Body (application/json):**
  - `router_index` (integer, optional, default 0)
  - `notes` (string, optional, default "")
  - `requested_fee` (number, float, optional, default 0)
  - `imposed_fee` (number, float, optional, default 0)
  - `origin_country_name` (string, optional, default "notSelected")
  - `origin_city_name` (string, optional, default "notSelected")
  - `destination_country_name` (string, optional, default "notSelected")
  - `destination_city_name` (string, optional, default "notSelected")
  - `beginning_date` (string, optional, format `YYYY-MM-DD`, default "0000-01-01")
  - `beginning_time` (string, optional, format `HH:MM:SS`, default "00:00:00")
  - `ending_date` (string, optional, format `YYYY-MM-DD`, default "0000-01-01")
  - `ending_time` (string, optional, format `HH:MM:SS`, default "00:00:00")
  - `plane_needed` (boolean, optional, default false)
  - `hotel_needed` (boolean, optional, default false)
  - `additionalRoutes` (array of objects, optional): Draft route segments
    - `router_index` (integer)
    - `origin_country_name` (string)
    - `origin_city_name` (string)
    - `destination_country_name` (string)
    - `destination_city_name` (string)
    - `beginning_date` (string, format `YYYY-MM-DD`)
    - `beginning_time` (string, format `HH:MM:SS`)
    - `ending_date` (string, format `YYYY-MM-DD`)
    - `ending_time` (string, format `HH:MM:SS`)
    - `plane_needed` (boolean)
    - `hotel_needed` (boolean)
- **Response (201):**
  - `requestId` (integer): ID of the created draft request
- **Errors:**
  - 500: "Internal server error"

## /confirm-draft-travel-request/:user_id/:request_id
- **Use:** Confirm a draft travel request for a user, transitioning the draft to a formal travel request based on user role  
- **Method:** PUT  
- **Params:**
  - `user_id`
  - `request_id`
- **Response (200):**
  - `requestId` (integer): ID of the confirmed travel request  
  - `message` (string): Confirmation message  
- **Errors:**
  - 401: "Unauthorized access"
  - 500: "Unexpected error while confirming draft request"

## /send-expense-validation/:request_id
- **Use:** Submit all uploaded receipts for a travel request to the validation phase and update its status to 7  
- **Method:** PUT  
- **Params:**
  - `request_id` (path, integer, required): ID of the travel request  
- **Response (200):**
  - `request_id` (integer)  
  - `updated_status` (integer): 7  
  - `message` (string): Confirmation message  
- **Errors:**
  - 400: "Request must be in status 6 (Comprobación gastos del viaje) to send for validation"  
  - 404: "No request found with id {request_id}"  
  - 500: "Internal server error"
