# Security Testing Scope

## 1. Objective
Assess the locally deployed OWASP Juice Shop application for common web application security issues in a controlled learning environment and document evidence and remediation guidance.

## 2. Authorized target
- Application: OWASP Juice Shop
- URL: `http://127.0.0.1:3000`
- Runtime: Podman container named `juice-shop`
- Image: `docker.io/bkimminich/juice-shop:latest`
- Host binding: `127.0.0.1:3000`
- Authorization basis: The tester deploys and controls this local lab.

## 3. Allowed techniques
Within the local target only:
- Application mapping and manual browsing.
- Inspection of HTTP requests and responses.
- Security-header and cookie-attribute review.
- Authentication and session-handling review using test accounts.
- Input-validation checks using harmless, non-destructive test values.
- Access-control checks using accounts created for the lab.
- Limited use of Burp Suite Community Edition or OWASP ZAP against this target.

## 4. Exclusions
- Any public website, public IP, or third-party system.
- Other hosts or virtual machines not explicitly added to the written scope.
- Denial-of-service, stress, or resource-exhaustion testing.
- Destructive actions, data deletion, or modification of other users' data.
- Malware, persistence, credential theft, phishing, or social engineering.
- Testing real accounts or processing real personal information.
- Automated scanning beyond the local target.

## 5. Stop conditions
Stop testing immediately if:
- The target becomes unstable or unavailable.
- The test appears to affect a system outside the target.
- Real personal or third-party data is encountered.
- The application is exposed beyond the intended isolated environment.
- The activity would exceed the allowed techniques or exclusions.

## 6. Evidence and reporting
For each confirmed observation, record:
- Finding title and date.
- Affected page or endpoint.
- Preconditions and reproducible steps.
- Sanitized request/response evidence or screenshot.
- Actual impact and severity rationale.
- Recommended remediation.
- Retest result.

Do not label a suspected issue as a confirmed vulnerability without reproducible evidence.

## 7. Disclaimer
This lab is for education and authorized security testing. The scope does not authorize testing any system other than the local Juice Shop instance described above.
