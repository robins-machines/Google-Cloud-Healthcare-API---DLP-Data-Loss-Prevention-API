# Google-Cloud-Healthcare-API---DLP-Data-Loss-Prevention-API
Use of Google Cloud DLP Data Loss Prevention API to remove PHI and PII from tabular healthcare data.
Google’s approach is typically to de-identify data residing in a FHIR Store. However, for "on-the-fly" text, developers often use the Cloud DLP (Data Loss Prevention) API, which is the underlying engine for the Healthcare API's de-identification.
In accordance with HIPAA removing PHI (protected health information) and PII (personally identifiable information) from tabular health data. 
Using the google-cloud-dlp library to define PII info types and define how to transform these identified info types. 
