# Final Web Security Assessment

## OWASP Juice Shop – Local Security Review

**Researcher:** Nikhil Dogra  
**Project:** SWYNEX Cyber Security Internship  
**Assessment Type:** Web Application Security Review  
**Target:** OWASP Juice Shop  
**Target URL:** http://127.0.0.1:3000  
**Environment:** Local Lab  
**Date:** 30 November 2026

## 1. Executive Summary

A security assessment was performed against a locally hosted OWASP Juice Shop application.

The assessment covered directory exposure, HTTP security headers, CORS, version disclosure, authentication behavior, input validation, and frontend rendering.

The primary finding was a publicly accessible FTP-style directory containing retrievable files. Other observations were classified as informational or requiring further validation.

All testing was restricted to the local lab environment.

## 2. Scope

- Local OWASP Juice Shop application
- HTTP response headers
- FTP-style web directory
- Application API endpoints
- Authentication responses
- Product search and input handling
- Frontend product description rendering

## 3. Tools and Methodology

- Kali Linux
- curl
- Browser Developer Tools
- HTTP GET and OPTIONS requests
- API response inspection
- Manual input validation
- Frontend DOM inspection

## 4. Findings Summary

| ID | Finding | Classification |
|---|---|---|
| F-01 | Public FTP-style directory and file exposure | Medium – Provisional |
| O-01 | Wildcard CORS configuration | Informational |
| O-02 | HTTP security header hardening | Informational |
| O-03 | Application version disclosure | Informational |
| O-04 | Verbose error from incorrect login method | Needs validation |
| O-05 | HTML in product description | Informational |
| O-06 | Tested product search inputs | No issue confirmed |
| O-07 | Invalid login behavior | No issue confirmed |

## 5. Detailed Findings

### F-01: Public FTP-Style Directory and File Exposure

**Severity:** Medium – Provisional

**Affected endpoint:** `/ftp/`

A request to the FTP-style endpoint returned HTTP 200 and exposed a browsable directory listing.

Observed entries included:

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

Accessibility checks confirmed that some files were retrievable, including acquisitions.md, announcement_encrypted.md, legal.md, and incident-support.kdbx. Other tested backup and configuration files returned HTTP 403.

**Impact:**

Public file exposure can disclose application information and potentially expose sensitive data. The contents and sensitivity of the KeePass database were not assessed. Severity remains provisional pending authorized impact validation.

**Evidence:**
- `evidence/ftp-headers.txt`
- `evidence/ftp-response.html`
- `evidence/ftp-accessibility.txt`
- `evidence/robots.txt`

**Recommendations:**
1. Disable public directory indexing.
2. Move sensitive files outside the web root.
3. Restrict access to administrative and backup resources.
4. Remove unnecessary backup and database files from deployed directories.
5. Apply least-privilege access controls.

### O-01: Wildcard CORS Configuration

**Classification:** Informational

An OPTIONS preflight response showed `Access-Control-Allow-Origin: *`. Separate testing also showed Authorization in the allowed request headers. No `Access-Control-Allow-Credentials: true` header was observed in the reviewed responses.

Wildcard CORS alone does not establish an exploitable vulnerability. No cross-origin data theft or unauthorized action was demonstrated.

**Evidence:** `evidence/cors-options.txt`

**Recommendation:** Restrict allowed origins and methods to trusted application requirements.

### O-02: HTTP Security Header Hardening

**Classification:** Informational

The reviewed HTTP response included:

- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`

The following headers were not observed in the reviewed response:

- Content-Security-Policy
- Referrer-Policy
- Permissions-Policy
- Strict-Transport-Security

These are hardening opportunities, not independently confirmed vulnerabilities. HSTS should be evaluated on an HTTPS deployment.

**Evidence:**
- `evidence/security-headers.txt`
- `evidence/initial-headers.txt`

**Recommendation:** Configure appropriate security headers according to production deployment requirements.

### O-03: Application Version Disclosure

**Classification:** Informational

The `/rest/admin/application-version` endpoint returned HTTP 200 and disclosed application version `20.2.0`.

Version disclosure can assist technology fingerprinting, but no version-specific exploit was demonstrated.

**Evidence:** `evidence/api-version.txt`

**Recommendation:** Restrict version information where it is not required by application functionality.

### O-04: Verbose Error from Incorrect Login HTTP Method

**Classification:** Needs validation

A GET request to `/rest/user/login` returned HTTP 500 with a verbose Express-related stack trace. Frontend inspection subsequently confirmed that login uses POST.

A separate invalid-credential POST request returned HTTP 401 with a generic authentication error.

The incorrect GET request does not establish an authentication bypass or login vulnerability.

**Evidence:**
- `evidence/login-baseline.txt`
- `evidence/login-correct-method.txt`

**Recommendation:** Return consistent error responses and avoid exposing internal stack traces to clients.

### O-05: HTML Content in Product Description

**Classification:** Informational

A product description contained a static HTML anchor element. Browser Developer Tools confirmed that the inspected element rendered as an anchor in the DOM.

No suspicious event handler or executable payload was identified in the inspected element. No XSS vulnerability was confirmed during this limited inspection.

**Evidence:** `evidence/product-description-review.txt`

**Recommendation:** Apply context-aware output encoding and safe HTML sanitization wherever user-controlled content is rendered.

### O-06: Product Search Input Validation

**Classification:** No issue confirmed in tested cases

The product search endpoint was tested with ordinary text, an empty query, special characters, and a nonexistent product name.

The reviewed requests returned HTTP 200. No injection or unexpected server-side behavior was demonstrated.

**Evidence:**
- `evidence/search-baseline.txt`
- `evidence/input-validation.txt`
- `evidence/json-validation.txt`

### O-07: Invalid Login Behavior

**Classification:** No issue confirmed in tested case

A POST request using invalid test credentials returned HTTP 401 Unauthorized with a generic error message. No authentication token was returned.

**Evidence:** `evidence/login-correct-method.txt`

## 6. Overall Conclusion

The assessment identified a publicly accessible FTP-style directory and several informational security observations in the local OWASP Juice Shop environment.

The FTP-style directory and accessible files represent the primary issue requiring remediation and authorized impact validation.

The reviewed CORS configuration, version disclosure, security headers, login behavior, and frontend rendering did not establish additional exploitable vulnerabilities within the limited tests performed.

This assessment reflects only the tested endpoints and conditions. It is not a guarantee that the application is free from other vulnerabilities.

## 7. Researcher

**Research by Nikhil Dogra**

SWYNEX Cyber Security Internship
