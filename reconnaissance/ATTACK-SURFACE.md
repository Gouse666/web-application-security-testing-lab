# Local Reconnaissance – Attack Surface Inventory

## 1. Target Information

- **Application:** OWASP Juice Shop
- **Target URL:** `http://127.0.0.1:3000`
- **Deployment:** Podman (`juice-shop` container)
- **Environment:** Linux VM inside VMware Workstation
- **Authorization:** Self-deployed local security lab

## 2. Service Inventory

### Service Discovery Results

- **IP Address:** `127.0.0.1`
- **Hostname:** `localhost`
- **Application:** OWASP Juice Shop
- **Command:** `nmap -sV -p 3000 127.0.0.1`

| Property | Result |
| :--- | :--- |
| Host status | Up |
| Port | `3000/tcp` |
| Port state | Open |
| Nmap service guess | `ppp?` (unrecognized) |
| Application protocol | HTTP |
| Application identification | OWASP Juice Shop |
| HTTP status | `200 OK` |

**Service Identification Notes:**
Nmap `7.991` reported one unrecognized service despite receiving valid HTTP responses. The service fingerprint included an `HTTP/1.1 200 OK` response, the OWASP Juice Shop HTML page (`<title>OWASP Juice Shop</title>`), and HTTP response headers. The `ppp?` label is an uncertain guess and should not be treated as the actual application protocol.

## 3. HTTP Header Inventory

| Header | Observed Value | Initial Observation |
| :--- | :--- | :--- |
| `Access-Control-Allow-Origin` | `*` | Review CORS policy |
| `X-Content-Type-Options` | `nosniff` | Security control present |
| `X-Frame-Options` | `SAMEORIGIN` | Framing restriction present |
| `Permissions-Policy` | `payment=(self)` | Payment feature policy |
| `X-Recruiting` | `/#/jobs` | Custom response header |

- **HTTP Status:** `200 OK`
- **OPTIONS / Methods Observed:** `GET,HEAD,PUT,PATCH,POST,DELETE` (`Access-Control-Allow-Methods`)

## 4. Application Routes

| Route / Endpoint | Purpose | Authentication |
| :--- | :--- | :--- |
| `/#/register` | User registration page | No |
| `/#/login` | User login page | No |
| `/rest/user/whoami` | Current user identity check (`GET`) | No (returns 200 OK) |
| `/rest/user/login` | Authentication endpoint (`POST`) | No (returns 401 on invalid credentials) |

## 5. Visible Inputs

| Input | Page | Potential Risk Hypothesis |
| :--- | :--- | :--- |
| Email, Password, Repeat Password, Security Question, Answer | `/#/register` | Input validation, password policy enforcement, security question brute-force/enumeration |
| Email, Password | `/#/login` | Authentication security, credential brute-force, injection testing |

## 6. Potential Risk Hypotheses

| Observation | Risk Hypothesis |
| :--- | :--- |
| Port `3000` open | Application service exposure |
| HTTP service | Transport security configuration (acceptable for isolated localhost lab) |
| Wildcard CORS header (`*`) | Cross-origin access policy |
| Custom `X-Recruiting` header | Information disclosure review |
| `/#/login` & `/#/register` | Authentication security, session controls, and input validation |

*These are preliminary hypotheses, not confirmed vulnerabilities.*

## 7. Conclusion

Initial reconnaissance establishes the local target (`http://127.0.0.1:3000`), its HTTP availability (`200 OK`), observed response headers, and initial authentication routes and inputs (`/#/register`, `/#/login`, `/rest/user/whoami`, `/rest/user/login`). Further route discovery, input inspection, and controlled security testing are required before drawing security conclusions.
