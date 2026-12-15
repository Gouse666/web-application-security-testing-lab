# OWASP Juice Shop – Web Application Security Testing Lab

![Security Testing](https://img.shields.io/badge/Project-Web%20Security-blue)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-black)
![Container](https://img.shields.io/badge/Container-Podman-purple)
![Status](https://img.shields.io/badge/Lab-Running-success)

## Overview

This project demonstrates the setup of a controlled web application security testing environment using **OWASP Juice Shop**, an intentionally vulnerable web application designed for security training and practical vulnerability assessment.

The objective is to understand common web application security issues, practice authorized testing methodologies, analyze HTTP requests and responses, and document security observations with appropriate remediation recommendations.

The application is deployed locally inside a Linux virtual machine using VMware Workstation and Podman.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation |
| Operating Environment | Linux VM (Kali Linux shell) |
| Container Runtime | Podman |
| Target Application | OWASP Juice Shop |
| Container Image | `bkimminich/juice-shop` |
| Container Name | `juice-shop` |
| Application Port | 3000 |
| Target URL | http://127.0.0.1:3000 |
| Network Binding | Localhost (127.0.0.1) |

## Tools & Technologies

- Kali Linux
- VMware Workstation
- Podman
- OWASP Juice Shop
- Burp Suite Community Edition (planned testing tool)
- OWASP ZAP (planned testing tool)
- cURL

## Installation and Deployment

### 1. Download the OWASP Juice Shop image

```bash
podman pull docker.io/bkimminich/juice-shop
```

### 2. Start the container

```bash
podman run -d \
  --name juice-shop \
  -p 127.0.0.1:3000:3000 \
  docker.io/bkimminich/juice-shop
```

### 3. Verify the running container

```bash
podman ps
```

### 4. Access the application

Open the following URL in your browser:

```text
http://127.0.0.1:3000
```

### 5. Verify HTTP connectivity

```bash
curl -I http://127.0.0.1:3000
```

**Observed result:**

```text
HTTP/1.1 200 OK
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
Access-Control-Allow-Origin: *
Content-Type: text/html; charset=UTF-8
```

This confirms that the local application responded successfully during verification.

## Network Architecture

The Juice Shop application is exposed through a localhost-only port mapping.

```text
VMware Workstation
       |
       |
Linux Virtual Machine
       |
       |
    Podman
       |
       |
  juice-shop
       |
       |
  Port 3000
       |
       |
127.0.0.1:3000
       |
       |
OWASP Juice Shop
```

**Isolation:** The application port is bound to `127.0.0.1`, preventing direct access through the VM's other network interfaces. The VM's overall network isolation must also be verified separately.

## Security Testing Scope

The assessment is restricted to the locally deployed OWASP Juice Shop application.

### Planned Testing Areas

- Application reconnaissance and mapping.
- HTTP request and response analysis.
- Authentication and session management.
- Input validation.
- SQL Injection testing.
- Cross-Site Scripting (XSS) testing.
- Access control assessment.
- HTTP security header inspection.

### Testing Restrictions

- No testing of public websites or third-party systems.
- No denial-of-service attacks.
- No destructive exploitation.
- No unauthorized access to external systems.
- No testing outside the defined lab environment.

## Repository Structure

```text
web-application-security-testing-lab/
│
├── README.md
│
├── SCOPE.md
│
├── evidence/
│   ├── juice-shop-running.webp
│   └── terminal-output.txt
│
├── topology/
│   └── NETWORK-TOPOLOGY.md
│
├── methodology/
│   └── TESTING-METHODOLOGY.md
│
└── reports/
    └── INITIAL-SETUP-REPORT.md
```

## Current Project Status

| Task | Status |
|---|---|
| Linux lab environment setup | Completed |
| OWASP Juice Shop image downloaded | Completed |
| Podman container deployed | Completed |
| Application accessibility verified | Completed |
| HTTP response verified | Completed |
| Testing scope documented | Completed |
| Network topology documentation | Prepared |
| Practical security assessment | Pending |
| Vulnerability findings and remediation | Pending |

## Important Environment Notes

The initial Juice Shop logs reported missing optional dependencies:

- `ALCHEMY_API_KEY` is not configured.
- The optional LLM endpoint at `http://localhost:11434/v1` is unavailable.

Some Web3 and AI-related challenges may therefore not function as intended. The main application server started successfully.

## Disclaimer

This project is intended strictly for educational purposes and authorized cybersecurity training.

All security testing is restricted to the locally deployed OWASP Juice Shop environment. No third-party websites, systems, or networks are included in the authorized scope.

## References

- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Podman Documentation](https://docs.podman.io/)

---

**Project:** Web Application Security Testing Lab  
**Focus:** Web Application Security | Vulnerability Assessment | Ethical Hacking  
**Environment:** Local Virtualized Security Lab
