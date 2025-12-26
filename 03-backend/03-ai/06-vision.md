# Vision Component Documentation

## Overview
The Vision component is a Go-based module within a larger repository, designed to process uploaded files (e.g., images, PDFs) and generate responses based on a provided prompt and optional JSON schema. It accepts a base64-encoded file, a prompt describing the task, and a schema to structure the output. The response can be either plain text or a structured JSON object conforming to the provided schema. This component is particularly useful for extracting structured data from documents, such as invoices, receipts, or images.

## Input Model
The Vision component uses the following Go struct for input:

```go
type VisionWithBase64Input struct {
	Schema  map[string]any `json:"schema"`
	Prompt  string         `json:"prompt"`
	Model   string         `json:"model"`
	Base64  string         `json:"base64"`
	Mime    string         `json:"mime"`
}
```

### Field Descriptions
- **Schema** (`map[string]any`): An optional JSON schema (e.g., conforming to JSON Schema Draft-07) that defines the structure of the output. If provided, the response is formatted according to this schema. If omitted, the response is plain text.
- **Prompt** (`string`): A text string specifying the task to perform on the file content (e.g., "Describe the contents of this PDF document" or "Extract invoice details").
- **Model** (`string`): The identifier of the model or algorithm used for processing (e.g., "gemini-2.0-flash"). The specific models supported depend on the implementation.
- **Base64** (`string`): A base64-encoded string representing the binary content of the uploaded file.
- **Mime** (`string`): The MIME type of the file (e.g., `application/pdf`, `image/png`), which informs the component about the file format.

## Functionality
The Vision component operates as follows:
1. **Input Validation**: Checks that required fields (`Base64`, `Prompt`, `Mime`) are present and valid. The `Schema` and `Model` fields are optional but may influence processing.
2. **File Decoding**: Decodes the base64 string into its original binary format using Go's `encoding/base64` package.
3. **Content Processing**: Processes the file content using the specified `Model` and `Prompt`. For example, for a PDF, it may use OCR or document parsing to extract text or data.
4. **Response Generation**:
   - If a `Schema` is provided, the output is structured as a JSON object conforming to the schema.
   - If no `Schema` is provided, the output is plain text.
5. **Error Handling**: Returns errors for invalid inputs, unsupported MIME types, or schema validation failures.

## Example Usage
Below is an example demonstrating how the Vision component processes a PDF invoice to extract structured data based on a provided JSON schema.

The sample base64-encoded file is a receipt for a Hetzner VPS cloud service, including a table and service specifications, which is processed to produce a structured response conforming to the provided JSON schema

### Input Example
The following JSON input is sent to the Vision component:

```json
{
	"schema": {
		"$schema": "http://json-schema.org/draft-07/schema#",
		"title": "InvoiceSchema",
		"type": "object",
		"properties": {
			"header": {
				"type": "object",
				"properties": {
					"status": { "type": "string" },
					"notes": { "type": "array", "items": { "type": "string" } }
				},
				"required": ["status"]
			},
			"invoiceDetails": {
				"type": "object",
				"properties": {
					"invoiceNumber": { "type": "string" },
					"creationDate": { "type": "string", "format": "date" },
					"serviceEndDate": { "type": "string", "format": "date" }
				},
				"required": ["invoiceNumber", "creationDate"]
			},
			"billingInformation": {
				"type": "object",
				"properties": {
					"billedTo": { "type": "string" },
					"location": { "type": "string" }
				},
				"required": ["billedTo"]
			},
			"serviceDescription": {
				"type": "object",
				"properties": {
					"serviceName": { "type": "string" },
					"servicePeriod": {
						"type": "object",
						"properties": {
							"start": { "type": "string", "format": "date" },
							"end": { "type": "string", "format": "date" }
						},
						"required": ["start", "end"]
					},
					"serverLocation": { "type": "string" },
					"operatingSystem": { "type": "string" }
				},
				"required": ["serviceName", "servicePeriod"]
			},
			"charges": {
				"type": "object",
				"properties": {
					"subtotal": { "type": "number" },
					"credit": { "type": "number" },
					"totalAmountDue": { "type": "number" },
					"currency": { "type": "string" }
				},
				"required": ["totalAmountDue", "currency"]
			},
			"transactionDetails": {
				"type": "object",
				"properties": {
					"paymentDate": { "type": "string", "format": "date" },
					"paymentGateway": { "type": "string" },
					"paymentId": { "type": "string" },
					"amount": { "type": "number" },
					"remainingBalance": { "type": "number" }
				},
				"required": ["paymentDate", "amount"]
			},
			"footer": {
				"type": "object",
				"properties": {
					"pdfCreationDate": { "type": "string", "format": "date" }
				}
			}
		},
		"required": ["header", "invoiceDetails", "billingInformation", "serviceDescription", "charges", "transactionDetails"]
	},
	"model": "gemini-2.0-flash",
	"mime": "application/pdf",
	"prompt": "Describe the contents of this PDF document",
	"base64": "JVBERi0xLjcKJeLjz9MKNiAwIG9iago8PCAvVHlwZSAvUGFnZSAvUGFyZW50IDEgMCBSIC9MYXN0TW9kaWZpZ..."
}
```


### Expected Output
The Vision component processes the PDF and returns a structured JSON response conforming to the provided schema:

```json
{
	"data": [
		{
			"header": {
				"notes": [
                    "please make sure amounts in invoice is ecorresponde ..."
				],
				"status": "Paid"
			},
			"invoiceDetails": {
				"creationDate": "2025-05-31",
				"invoiceNumber": "#72019",
				"serviceEndDate": "2025-06-07"
			},
			"serviceDescription": {
				"serviceName": "Cloud-PX31 - mehdi.shokohifar",
				"servicePeriod": {
					"end": "2025-07-06",
					"start": "2025-06-07"
				},
				"operatingSystem": "22.04 Ubuntu",
				"serverLocation": ")آلمان( Falkenstein"
			},
			"transactionDetails": {
				"amount": 890000.1,
				"paymentDate": "2025-05-31",
				"paymentGateway": "به پرداخت ملت",
				"paymentId": "309355910489",
				"remainingBalance": 0
			},
			"footer": {
				"pdfCreationDate": "2025-05-31"
			},
			"billingInformation": {
				"location": "Finland",
				"billedTo":"Mohammad Mehdi Shokohifar"
			},
			"charges": {
				"currency": "تومان",
				"totalAmountDue": 890000.1,
				"credit": 0,
				"subtotal": 890000.1
			}
		}
	],
	"error": null
}
```
### Text Response - Unstructured

the Vision component processes to return a detailed text description of the PDF content, The document appears to be a table from a compliance or security framework, likely for assessing the effectiveness of security controls.

```json
	{
	"data": [
		"Here's a description of the PDF document based on the provided content:\n\n**Overall Purpose/Layout:**\n\nThe document appears to be a table from a compliance or security framework, likely for assessing the effectiveness of security controls. It's structured to define assessment objects (specific areas of review) and then specify what actions or considerations should be taken based on the object.\n\n**Key Components:**\n\n*   **Assessment Objects (Left Column):** These are the categories being assessed, including:\n\n    *   Specifications\n    *   Mechanisms\n    *   Activities\n    *   Individuals or Groups\n\n*   **Columns 2-4:** Each of these columns seems to represent a different assessment level or perspective. The descriptions within each column define the assessment criteria for each row (assessment object).\n\n**Detailed Content Breakdown:**\n\n*   **Top Row (General Criteria):** This row sets a general criteria for other areas to be assessed such as:\n\n    *   Implemented correctly and operating as intended\n    *   Operating as intended on an ongoing basis with support for continuous improvement\n\n*   **Specifications:** Focuses on reviewing Policies, Plans, Procedures, System Requirements, and Designs.\n\n*   **Mechanisms:** Center on reviewing configurations and functionality implemented in Hardware, Software (services and applications), and Firmware.\n\n*   **Activities:** Concerns with reviewing procedures related to Designs, System operations, Administration, Management, and Exercises.\n\n*   **Individuals or Groups:** Assesses how Individuals or Groups are associated with control execution and/or oversight, what the RASCI-assigned roles and responsibilities are such as:\n\n    *   Responsible - People directly responsible for performing a task (e.g., control/process operator);\n    *   Accountable - Person overall responsible for the task being performed and has the authority to delegate.\n\n*   **Rightmost Column:** This lists applicable testing procedures such as:\n\n    *   Test functionality in Hardware, Software, and Firmware.\n\n    *   Test Applicable procedures for System operations, Administrative activities, Management functions, and Exercises.\n\n**Additional Information:**\n\n*   **Copyright:** The document is copyrighted by Compliance Forge, LLC in 2025.\n*   **Page Number:** This excerpt is from Page 49.\n\nIn summary, this PDF is a framework or table providing guidance on how to assess security or compliance controls, with a focus on operational effectiveness, functionality, and individual responsibilities.\n"
	],
	"error": null
}
```


## Error Handling
The component handles the following errors:
- **Invalid Base64**: Returns an error if the `Base64` string is not valid.
- **Unsupported MIME Type**: Returns an error if the `Mime` type (e.g., `application/pdf`) is not supported by the model.
- **Missing Required Fields**: Returns an error if `Base64`, `Prompt`, or `Mime` is empty.
- **Schema Validation Failure**: Returns an error if the output cannot be structured according to the provided `Schema` or if the schema is malformed.
- **Model Error**: Returns an error if the specified `Model` is unavailable or fails to process the file.

## Dependencies
- **Standard Libraries**: `encoding/base64` for decoding the base64 string, `encoding/json` for parsing and generating JSON.
- **External Libraries**: Depending on the `Model` (e.g., `gemini-2.0-flash`), additional libraries for PDF parsing (e.g., `github.com/unidoc/unipdf`) or OCR may be required.
- **JSON Schema Validation**: A library like `github.com/xeipuuv/gojsonschema` may be used to validate the output against the provided schema.

## Notes
- The `Schema` field supports JSON Schema Draft-07, allowing complex output structures like nested objects and arrays.
- The `Model` field (e.g., `gemini-2.0-flash`) determines the processing logic. Ensure the model supports the specified `Mime` type and task.
- The response wraps the structured data in a `data` array and includes an `error` field for error reporting, ensuring consistency even when no errors occur.
- The component is designed to handle multilingual content, as seen in the example with Persian text in the response.

