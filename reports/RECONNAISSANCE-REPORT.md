# Task 2: Local Reconnaissance and Attack Surface Report

## 1. Executive Summary

Local reconnaissance was performed against the authorized OWASP Juice Shop instance running in Podman on `http://127.0.0.1:3000` inside a Linux VM (VMware Workstation). All activities were strictly limited to passive/non-destructive enumeration: Nmap service/version scanning, HTTP response header inspection, and manual browser inspection with Firefox Developer Tools.

## 2. Scope & Authorization

- **Target:** `http://127.0.0.1:3000` (OWASP Juice Shop)
- **Container:** `juice-shop` (Podman)
- **Rules Followed:** Localhost-only scope; no public scanning, DoS, credential stuffing, or destructive payloads.

## 3. Summary of Findings

1. **Port & Service Enumeration (`nmap -sV -p 3000 127.0.0.1`):**
   - Port `3000/tcp` is open.
   - Nmap `7.991` reported `ppp?` (unrecognized service fingerprint), while the raw `GetRequest` probe confirmed an `HTTP/1.1 200 OK` response serving `<title>OWASP Juice Shop</title>`.
2. **HTTP Response Headers:**
   - `Access-Control-Allow-Origin: *` (permissive CORS policy; flagged for review)
   - `X-Content-Type-Options: nosniff`
   - `X-Frame-Options: SAMEORIGIN`
   - `Permissions-Policy: payment=(self)`
   - `X-Recruiting: /#/jobs`
3. **Routes & Inputs Observed:**
   - `/#/register`: Email, Password, Repeat Password, Security Question dropdown, and Answer fields.
   - `/#/login`: Email and Password fields, triggering `POST /rest/user/login` (`401 Unauthorized` on invalid credentials) and `GET /rest/user/whoami` (`200 OK`).

## 4. Deliverables Produced

- [ATTACK-SURFACE.md](../reconnaissance/ATTACK-SURFACE.md)
- [service-scan.txt](../reconnaissance/service-scan.txt)
- [headers.txt](../reconnaissance/headers.txt)
- [routes-and-inputs.md](../reconnaissance/routes-and-inputs.md)
