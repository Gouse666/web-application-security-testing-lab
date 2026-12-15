# Discovered Application Routes and Visible Inputs

All routes and inputs below were directly observed in Firefox and Firefox Developer Tools (Network tab) against `http://127.0.0.1:3000`.

## 1. Frontend Application Routes

| Route | Purpose | Authentication Required | Observed Inputs / Controls |
| :--- | :--- | :--- | :--- |
| `/#/register` | User Registration | No | Email*, Password*, Repeat Password*, Show password advice toggle, Security Question* dropdown, Answer* field, Register button |
| `/#/login` | User Login | No | Email*, Password*, Show/hide password toggle, Login submit |

## 2. Observed Backend API Endpoints (via DevTools Network Tab)

| Method | Endpoint | Observed Status | Notes |
| :--- | :--- | :--- | :--- |
| `GET` | `/rest/user/whoami` | `200 OK` | Returns JSON (`Access-Control-Allow-Origin: *`) |
| `GET` | `/rest/user/whoami?fields=email` | `304 Not Modified` | Cached JSON query |
| `POST` | `/rest/user/login` | `401 Unauthorized` | Triggered on invalid login attempt (`Invalid email or password.`) |
