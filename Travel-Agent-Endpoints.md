# Travel Agent Endpoints

## /attend-travel-request/:request_id  
- **Use:** Update the status of a travel request to indicate it is being attended by the travel agency  
- **Method:** PUT  
- **Params:**
    - request_id  
- **Response:**
    - message: "Travel request status updated successfully"  
    - requestId  
    - newStatus (value: 6)  
- **Errors:**
    - 400: "Failed to update travel request status"  
    - 404: "Travel request not found"  
    - 500: "Internal Server Error"
