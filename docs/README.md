### Restructured API

Base path: `/restructured-api`

Purpose: Convert DOCX/PPTX to PDF as needed, then truncate or transform PDFs with rule-based redaction/exclusion. Streams the resulting PDF or uploads to configured storage and optionally calls a webhook.

Endpoints
- POST `/pdf/truncate`: Truncate a PDF by page range; uploads and streams the result.
- POST `/pdf/transform`: Apply rules to a PDF (redact/exclude); streams PDF if `output` omitted, otherwise uploads and returns `Ok`.
- POST `/docx/truncate`: Convert DOCX to PDF, then truncate; uploads and streams.
- POST `/docx/transform`: Convert DOCX to PDF, then transform; streams or uploads.
- POST `/pptx/truncate`: Convert PPTX to PDF, then truncate; uploads and streams.
- POST `/pptx/transform`: Convert PPTX to PDF, then transform; streams or uploads.
- GET `/healthz/ready`: Readiness check.

Request types
- `TruncateRequest`:
  - `pageRange` (optional): `{ start: number, end: number }` (0-indexed, inclusive)
  - `input`: `Source` (one of `GoogleDriveSource | OneDriveSource | S3Source`)
  - `output`: `Source`
- `TransformRequest`:
  - `input`: `Source`
  - `rules`: `Rule[]` (filter + action)
  - `output` (optional): `Source`
  - `webhook` (optional): `{ url, responseToken, payload { msg, s3Bucket, s3Key, userId, uuid, browserTabID?, sourceId, status } }`

Notes
- DOCX/PPTX conversion uses Gotenberg (LibreOffice). Set `GOTENBERG_URL`.
- If `output` is provided, files are uploaded via the configured storage proxy.
- When `webhook` is present, success or error status is posted after processing.

Examples

Truncate pages 2–5 of a PDF stored in S3 and stream the result:
```json
POST /restructured-api/pdf/truncate
{
  "pageRange": { "start": 1, "end": 4 },
  "input": {
    "storageType": "S3",
    "dataType": "PDF",
    "reference": { "bucket": "b", "prefix": "in/file.pdf", "region": "us-east-1" },
    "credential": { "secrets": { "secret": "..." }, "resources": { "id": "..." } }
  },
  "output": {
    "storageType": "S3",
    "dataType": "PDF",
    "reference": { "bucket": "b", "prefix": "out/file.pdf", "region": "us-east-1" },
    "credential": { "secrets": { "secret": "..." }, "resources": { "id": "..." } }
  }
}
```

OpenAPI spec: `docs/restructured/openapi.yaml`


