# Lab Work 1: Browser Security Foundations
## WebMail Multi-Origin Lab Environment

---

## Project Structure

```
webmail-lab/
├── goodhost/          → Port 3000  — SecureMail Pro (Main App)
├── statichost/        → Port 6000  — StaticHost CDN (CSS, JS, Logo)
├── trustco/           → Port 4000  — TrustCo Support Widget
├── weatherapp/        → Port 5000  — WeatherApp Widget (future attacker)
└── README.md
```

---

## Setup (First Time)

Install dependencies in all four servers:

```bash
cd goodhost   && npm install && cd ..
cd statichost && npm install && cd ..
cd trustco    && npm install && cd ..
cd weatherapp && npm install && cd ..
```

---

## Running the Lab

### Task 5 — Default Mode (Observe SOP / CORS Errors)

Open **4 terminal tabs** and run each server:

```bash
# Terminal 1 — GoodHost (Port 3000)
cd goodhost && node server.js

# Terminal 2 — StaticHost CDN (Port 6000)
cd statichost && node server.js

# Terminal 3 — TrustCo Support (Port 4000)
cd trustco && node server.js

# Terminal 4 — WeatherApp (Port 5000)
cd weatherapp && node server.js
```

Open http://localhost:3000 → Check the browser console for CORS errors.

> **Expected**: The CSS/logo from Port 6000 may load (passive `<link>`/`<img>` tags
> are not blocked by CORS). However, any `fetch()` call to Port 4000 from JS
> will be blocked by the browser with a CORS error if Port 4000 does not send
> `Access-Control-Allow-Origin` headers.

---

### Task 6 — Mode 1: Wide-Open CORS

1. Edit `goodhost/config.json` → set `"mode": "mode1"`
2. Restart all servers (or just Port 3000).

```bash
# Quick switch (from goodhost/ directory):
npm run mode1
```

Refresh http://localhost:3000 → CORS errors should disappear.

---

### Task 7 — The Malicious Toggle (Breach1)

1. Stop the WeatherApp terminal.
2. Restart it in breach mode:

```bash
# Terminal 4
cd weatherapp && node server.js --mode breach1
```

3. Refresh http://localhost:3000.

> **Expected**: An `alert()` box fires showing the user's cookies and username.
> This is a simulated XSS/supply-chain attack via a compromised third-party script.

To restore normal mode: `Ctrl+C` → `node server.js`

---

## Key Files

| File | Purpose |
|------|---------|
| `goodhost/config.json` | Toggle `mode: "default"` vs `"mode1"` |
| `goodhost/version.txt` | Version string read on startup |
| `goodhost/server.js` | Main app server; applies CORS if mode1 |
| `goodhost/public/index.html` | Main UI; loads assets from all 4 origins |
| `goodhost/public/main.js` | Sets cookie, fetches & renders emails |
| `statichost/public/react-mock.js` | Simulated React CDN library |
| `statichost/public/theme.css` | Styles for `#username` and `.logo-container` |
| `statichost/public/logo.png` | Brand logo |
| `trustco/public/support.js` | Injects chat button; fetches Port 4000 |
| `weatherapp/server.js` | Serves safe OR malicious `weather.js` |

---

## Concepts Demonstrated

| Task | Concept |
|------|---------|
| Task 5 | Same-Origin Policy (SOP) — browser blocks cross-origin `fetch()` by default |
| Task 6 | CORS headers (`Access-Control-Allow-Origin: *`) unlock cross-origin requests |
| Task 7 | Supply-chain / third-party script attack — `<script>` tags bypass CORS entirely, executing in the host page's full context (can read cookies, DOM, etc.) |

---

## Important Observations for Your Analysis

- **`<script src="...">` tags are NOT blocked by CORS** — the browser executes them with full page access.
- **`fetch()` IS blocked by CORS** — unless the server sends the right `Access-Control-Allow-Origin` header.
- **`Access-Control-Allow-Origin: *`** allows any origin to read API responses, which is dangerous for authenticated endpoints.
- The attacker on Port 5000 can read `document.cookie` and `document.getElementById('username').innerText` because **script tags run in the same execution context** as the host page.
