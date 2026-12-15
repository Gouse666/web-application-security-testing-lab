# OWASP Juice Shop – Local Web Security Testing Lab

## Project status
**Initial lab deployment: successful (based on the terminal output supplied).**

This repository documents a local OWASP Juice Shop target deployed with Podman inside a Debian/Kali Linux virtual machine running in VMware Workstation.

> This is a lab setup record, not a completed penetration-test report. No vulnerability findings are claimed in this initial submission.

## Environment
- Hypervisor: VMware Workstation
- Guest environment shown: Debian 12.x / Kali Linux shell
- Container runtime: Podman
- Image: `docker.io/bkimminich/juice-shop:latest`
- Container name: `juice-shop`
- Local target: `http://127.0.0.1:3000`
- Port mapping: `127.0.0.1:3000 -> container:3000`

## Deployment
The image was pulled successfully and the container was started with:

```bash
podman pull docker.io/bkimminich/juice-shop

podman run -d \
  --name juice-shop \
  -p 127.0.0.1:3000:3000 \
  docker.io/bkimminich/juice-shop
```

The supplied container ID was:

```text
00bdc8fb7f8c9725dfbf9cabee807ede4292bde1ed1b0c3700be6f9793684d8b
```

## Verification recorded
The supplied `podman ps` output showed:
- Container: `juice-shop`
- Status: `Up 20 seconds`
- Port mapping: `127.0.0.1:3000->3000/tcp`

The supplied `curl -I http://127.0.0.1:3000` check returned `HTTP/1.1 200 OK`; the response headers are saved in `evidence/terminal-output.txt`.

The supplied application log ended with:

```text
info: Server listening on port 3000
```

The earlier `podman logs juice-shop` message saying no container was found occurred before the later `podman ps` output showed the container. A subsequent `podman logs juice-shop` command succeeded.

## Log warnings
The logs report that some optional Juice Shop challenges may not work without:
- `ALCHEMY_API_KEY` for certain Web3 challenges.
- An LLM service reachable at `http://localhost:11434/v1` for certain chatbot/AI challenges.

These warnings do not prevent the core Juice Shop server from starting. They are recorded as environment limitations; no API key or LLM service has been configured as part of this setup.

## Repository contents
- `SCOPE.md` – target, permitted testing, exclusions, and stop conditions.
- `topology/NETWORK-TOPOLOGY.md` – lab topology and isolation notes.
- `methodology/TESTING-METHODOLOGY.md` – safe assessment workflow.
- `reports/INITIAL-SETUP-REPORT.md` – setup evidence and current status.
- `evidence/terminal-output.txt` – terminal output supplied for this setup.
- `evidence/` – place additional screenshots and test evidence here.

## Safety boundary
Only test the local Juice Shop instance that you own/control. Do not scan or test public systems, other VMware guests, or third-party networks. Keep the port bound to loopback (`127.0.0.1`) unless you intentionally redesign and document an isolated lab network.

## Next steps
1. Capture a fresh screenshot of `podman ps`.
2. Capture the Juice Shop page at `http://127.0.0.1:3000`.
3. Complete the scope and topology review.
4. Perform only the explicitly permitted, non-destructive tests.
5. Record each observation with evidence and remediation; do not report unverified vulnerabilities.

A supplied screenshot of the running Juice Shop page is included at `evidence/juice-shop-running.webp`.
