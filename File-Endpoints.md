# File Endpoints
## /upload-receipt-files/:receipt_id
- **Use:** Upload both PDF and XML files for a receipt
- **Method:** POST
- **Params:**
  - `receipt_id`
- **Body (form-data):**
  - `pdf` (required, file)
  - `xml` (required, file)
- **Response:**
  - `message`: "Files uploaded successfully"
  - `pdf.fileId`, `pdf.fileName`
  - `xml.fileId`, `xml.fileName`
- **Errors:**
  - 400: "Both PDF and XML files are required"
  - 500: "Internal server error"

## /receipt-file/:file_id
- **Use:** Retrieve the content of a specific receipt file (PDF or XML)
- **Method:** GET
- **Params:**
  - `file_id`
- **Response:**
  - Returns the file
- **Errors:**
  - 404: "File not found"
  - 500: "Internal server error"

## /receipt-files/:receipt_id
- **Use:** Retrieve metadata for both PDF and XML files related to a specific receipt
- **Method:** GET
- **Params:**
  - `receipt_id`
- **Response:**
  - `pdf.fileId`, `pdf.fileName`
  - `xml.fileId`, `xml.fileName`
- **Errors:**
  - 404: "Receipt not found"
  - 500: "Internal server error"