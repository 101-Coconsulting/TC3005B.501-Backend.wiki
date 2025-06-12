## /get-alerts/:dept_id/:status_id/:n
- **Use:** Retrieve the alerts sent for a specific department and status  
- **Method:** GET  
- **Params:**  
  - `dept_id`  
  - `status_id`  
  - `n` (number of alerts to return)  
- **Response:**  
  - `alert_id`  
  - `user_name`  
  - `request_id`  
  - `message_text`  
  - `alert_date`  
  - `alert_time`  
- **Errors:**  
  - 404: "Not found"  
  - 400: "Bad Request"  
  - 500: "Internal server error"  

## /authorize-travel-request/:request_id/:user_id
- **Use:** Approve a specific travel request by updating its status  
- **Method:** PUT  
- **Params:**  
  - `request_id`  
  - `user_id` (user who submits approval)  
- **Response:**  
  - message: "Request status updated successfully"  
  - `new_status`  
- **Errors:**  
  - 500: "Internal server error"  

## /decline-travel-request/:request_id/:user_id
- **Use:** Decline a specific travel request by updating its status accordingly  
- **Method:** PUT  
- **Params:**  
  - `request_id`  
  - `user_id` (user who submits rejection)  
- **Response:**  
  - message  
- **Errors:**  
  - 500: "Internal server error"