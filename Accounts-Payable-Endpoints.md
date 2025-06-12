## /attend-travel-request/:request_id
- **Use:** Attend a travel request, update imposed fee and status. If hotel or plane needed, the status is updated accordingly.  
- **Method:** PUT  
- **Params:**  
  - request_id  
- **Request Body:**  
  - `imposed_fee` (budget assigned for the trip)  
- **Response:**  
  - message: "Travel request status updated successfully"  
  - requestId
  - imposedFee
  - newStatus 
- **Errors:**  
  - 400: "Failed to update travel request status"  
  - 404: "Travel request not found" 
  - 404: "This request cannot be attended by accounts payable"  
  - 500: "Internal Server Error"

## /validate-receipts/:request_id
- **Use:** Validate all receipts related to a travel request and update their statuses  
- **Method:** PUT  
- **Params:**  
  - `request_id`  
- **Response:**  
  - updatedStatus
  - message 
- **Errors:**  
  - 500: "Internal server error"

## /validate-receipt/:receipt_id
- **Use:** Validate (approve or reject) a single receipt by ID.  
- **Method:** PUT  
- **Params:**  
  - `receipt_id`  
- **Request Body:**  
  - `approval` (number): 1 for approve, 0 for reject  
- **Response:**  
  - summary: "Receipt rejected/approved"
  - receipt_id
  - new_status
  - message 
- **Errors:**  
  - 400: "Invalid input (only values 0 or 1 accepted for approval)"  
  - 400: "Failed to update travel request status"
  - 404: "Receipt not found or already validated"  
  - 500: "Internal Server Error"

## /get-expense-validations/:request_id
- **Use:** Retrieve the expense validations (receipts and their status) for a travel request.  
- **Method:** GET  
- **Params:**  
  - `request_id`  
- **Response:**  
  - receipt_id
  - request_id
  - validation
  - amount
  - receipt_type_name
  - pdf_file_id
  - pdf_file_name
  - xml_file_id
  - xml_file_name 
- **Errors:**  
  - 400: "Failed to retrieve expense validations"  
  - 404: "Travel request not found"  
  - 500: "Internal Server Error"