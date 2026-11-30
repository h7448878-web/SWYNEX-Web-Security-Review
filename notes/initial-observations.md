
## FTP Directory Assessment

- Endpoint: /ftp/
- HTTP Status: 200 OK
- Directory listing HTML observed.
- Curl reported incomplete response (59 bytes missing).
- Full response integrity requires rechecking.

## CORS Credential Assessment

- Access-Control-Allow-Origin: *
- Access-Control-Allow-Methods: GET,HEAD,PUT,PATCH,POST,DELETE
- Access-Control-Allow-Headers: Authorization
- Access-Control-Allow-Credentials: Not observed.

## Current Assessment

Directory listing exposure is confirmed.
Impact and accessible file contents require validation.
