# Finding: Public FTP Directory Listing

Target: OWASP Juice Shop
Endpoint: /ftp/
Observation: Directory listing enabled
HTTP Status: 200 OK

## Exposed Entries

- acquisitions.md
- announcement_encrypted.md
- coupons_2013.md.bak
- eastere.gg
- encrypt.pyc
- incident-support.kdbx
- legal.md
- package.json.bak
- package-lock.json.bak
- quarantine/
- suspicious_errors.yml

## Potential Impact

Public directory indexing can expose files that were
not intended for public access.

## Recommended Remediation

- Disable directory indexing.
- Restrict access to sensitive directories.
- Remove unnecessary backup files.
- Prevent public access to database and configuration files.
- Review deployment permissions.

Severity: Pending impact validation.
