# SWYNEX – Web Security Review

A web application security assessment project completed as part of the SWYNEX Cyber Security Internship.

## Project Overview

This project documents a security review of a locally hosted OWASP Juice Shop application.

### Assessment Areas

- Public directory and file exposure
- HTTP security headers
- CORS configuration
- Application version disclosure
- Authentication response behavior
- Product search input validation
- Frontend HTML rendering

## Primary Finding

A publicly accessible FTP-style directory was identified at:

`http://127.0.0.1:3000/ftp/`

The directory listing exposed multiple files, and accessibility checks confirmed that some files could be retrieved.

**Severity:** Medium – Provisional

The sensitivity of the exposed database file was not assessed.

## Project Structure

- `evidence/` – Captured HTTP responses and test evidence
- `notes/` – Initial observations
- `reports/` – Individual assessments and final report
- `screenshots/` – Visual evidence

## Tools Used

- Kali Linux
- curl
- Browser Developer Tools
- Manual HTTP request testing
- OWASP Juice Shop

## Final Report

`reports/Final-Web-Security-Assessment.md`

## Scope and Disclaimer

All testing was performed against a locally hosted OWASP Juice Shop lab instance at `127.0.0.1:3000`.

This project is intended for educational and authorized security testing only. Do not use these techniques against systems without permission.

## Researcher

**Research by Nikhil Dogra**

SWYNEX Cyber Security Internship
