# APIGW Swagger Generator

A web-based utility to generate OpenAPI 3.0 / Swagger YAML files from JSON request and response samples.

This tool is designed to simplify the API onboarding and hosting process for APIs hosted on API Gateway / APIGEE.

## Project Overview

For hosting internal or external APIs on an API Gateway, an OpenAPI Specification (OAS) / Swagger file is required to define the API contract.

Creating the OAS manually can be time-consuming, especially for APIs with:

- Nested JSON objects
- Arrays
- Mandatory fields
- Nullable fields
- Request and response schemas
- Headers
- Query parameters
- Path parameters
- Functional error responses
- Technical error responses
- Different response content types

This utility automates the creation of the OpenAPI YAML specification from JSON samples.

## Key Features

- Generate OpenAPI 3.0.3 YAML
- Convert JSON request into OpenAPI schema
- Convert JSON success response into OpenAPI schema
- Configure functional error responses
- Configure technical error responses
- Support technical responses as:
  - JSON
  - Plain Text
- Configure mandatory fields
- Configure nullable fields
- Support nested objects
- Support arrays
- Support HTTP headers
- Support query parameters
- Support path parameters
- Support API key authentication
- Support Bearer authentication
- Support Basic authentication
- Automatic data type detection
- Automatic date/date-time/email format detection
- Optional examples
- Automatic field descriptions
- HTTP status code validation
- Copy generated YAML
- Download generated YAML

## Technology

- HTML5
- CSS3
- JavaScript
- OpenAPI 3.0.3
- YAML

No backend server is required.

Overall Architecture

User
 │
 │ fills UI
 ▼
HTML Form
 │
 ├── API Information
 ├── Headers
 ├── Query/Path Parameters
 ├── Request JSON
 ├── Mandatory Fields
 ├── Nullable Fields
 ├── Success Response
 ├── Functional Error
 └── Technical Error
          │
          ▼
    buildOpenApi()
          │
          ├── parseJson()
          ├── buildSchema()
          ├── buildHeaders()
          ├── buildParameters()
          ├── validateHttpStatusCode()
          │
          ▼
   OpenAPI JavaScript Object
          │
          ▼
       toYaml()
          │
          ▼
   Swagger YAML
          │
          ├── Display
          ├── Copy
          └── Download

## How to Use

1. Enter the API information.
2. Select the HTTP method.
3. Enter the API path.
4. Add headers or parameters if required.
5. Paste the request JSON.
6. Configure mandatory and nullable request fields.
7. Enter the success response JSON.
8. Enter the functional error response.
9. Configure the technical error response.
10. Select JSON or Plain Text for the technical response.
11. Click **Generate Swagger YAML**.
12. Review the generated OpenAPI specification.
13. Copy or download the YAML file.

## Technical Error Response

The tool supports both JSON and plain-text technical responses.

### JSON Example

```json
{
  "status": "FAILED",
  "errorCode": "INTERNAL_ERROR",
  "message": "Internal Server Error",
  "correlationId": "CORR123456"
}
