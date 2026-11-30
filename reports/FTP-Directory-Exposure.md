# Finding: Publicly Accessible FTP Directory

## Target
OWASP Juice Shop - Local Lab

## Endpoint
http://127.0.0.1:3000/ftp/

## Observation
The FTP directory exposes a browsable directory listing.

## Verified Accessible Files

| File | HTTP Status |
|---|---:|
| acquisitions.md | 200 |
| announcement_encrypted.md | 200 |
| legal.md | 200 |
| incident-support.kdbx | 200 |

## Restricted Files

| File | HTTP Status |
|---|---:|
| coupons_2013.md.bak | 403 |
| package.json.bak | 403 |
| package-lock.json.bak | 403 |
| suspicious_errors.yml | 403 |
| encrypt.pyc | 403 |

## Security Impact

The publicly accessible KeePass database file
incident-support.kdbx represents potential sensitive
information exposure.

Other accessible documents may disclose internal
application information.

## Severity
High - Preliminary assessment.
Final severity requires business-impact validation.

## Evidence
- Directory listing HTML
- HTTP response headers
- File accessibility status output

## Remediation
1. Disable public directory indexing.
2. Move sensitive files outside the web root.
3. Restrict access to internal documents.
4. Remove unnecessary backup and database files.
5. Apply least-privilege file permissions.
6. Review deployment and access-control configuration.

## Assessment Scope
Authorized local OWASP Juice Shop lab only.
