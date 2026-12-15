# Testing Methodology

## Phase 1 – Environment validation
1. Confirm the VM and Podman runtime are operational.
2. Confirm the `juice-shop` container is running.
3. Confirm the published port is loopback-only.
4. Open `http://127.0.0.1:3000` from inside the guest.
5. Save screenshots and command output.

## Phase 2 – Application understanding
1. Browse the application manually.
2. Identify pages, forms, authentication flows, and visible features.
3. Record the test account(s) created specifically for the lab.
4. Keep a list of in-scope URLs and actions.

## Phase 3 – Controlled security checks
Perform manual, non-destructive checks only:
- Review response headers and cookie attributes.
- Observe authentication and logout behavior.
- Check whether access controls behave consistently between lab test accounts.
- Check input handling with harmless values.
- Inspect client-side and server-side validation behavior.

Use an intercepting proxy only when it is configured to target `127.0.0.1:3000`. Do not proxy unrelated traffic for this exercise.

## Phase 4 – Reporting
For each issue, capture reproducible evidence, explain the impact without exaggeration, and provide a practical remediation. If no issue is confirmed, report that accurately.
