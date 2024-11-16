## Data Transmission Flow
### Diagram Explanation
🖥️Frontend （React + TypeScript）

   ---->Intermediate Backend（Node.js + Express）

   ---->Data Processing Backend （Python）

   <---- Data Transmission（Node.js + Express）


### Technical Summary
##### · Frontend：🖥️
Handles file uploads, data requests, and displaying results.
##### · Handles file uploads, data requests, and displaying results.
Processes frontend requests, manages file uploads and data parsing, and invokes the Python backend.
##### · Data Processing Backend: ⌨️
Handles complex data processing tasks and returns results to the Node.js server.
##### · Data Transmission：📤
Data exchange between frontend and backend occurs through HTTP requests and responses, while Python and Node.js communicate through subprocess interactions.
##### · Highlights:
This architecture supports good modularization, suitable for frontend-backend separation, and is ideal for applications that require heterogeneous data processing (JavaScript and Python) and complex data analysis.

