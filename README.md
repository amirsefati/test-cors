# CORS Tester — Simple HTML Tool

A tiny, self-contained HTML page that helps you **test whether a URL allows CORS** (Cross-Origin Resource Sharing) requests from a browser. Perfect for quickly diagnosing CORS problems before you write client code or ask the API owner to enable CORS.

---

## Contents of this repo

* `check-cors.html` — Single-file, self-contained HTML + JS app you can open in your browser.
* `README.md` — (this file) explains how it works and how to use it.
* (optional) `proxy-example/` — place for an optional Node/Express proxy example (not included by default).

---

## What it does — high level

* Attempts to `fetch()` the target URL in **CORS mode** (`mode: "cors"`).

  * If successful and the response is readable, the tool shows response status, `response.type`, `Access-Control-Allow-Origin` header (if readable), and a small preview of the body.
* If the CORS-mode `fetch` fails, it attempts a second request in **no-cors mode** (`mode: "no-cors"`).

  * If `no-cors` succeeds while `cors` failed, that usually means the server is reachable but **does not permit cross-origin reads** — i.e. CORS headers are missing or restrictive. The response will be opaque, so headers/body are not readable, but reachability is confirmed.
* If both attempts fail, it reports a likely **network issue**, wrong URL, or other blocking condition (e.g., mixed-content policy).

This gives three useful outcomes:

1. ` Request successful (mode: cors)` — CORS is allowed and response is readable.
2. ` Probably CORS blocked` — server reachable but no permissive CORS headers.
3. ` Network / unreachable` — server unreachable or URL invalid.

---

## Why this is useful

* Diagnose whether the problem is **CORS configuration** (server-side) or **connectivity** from your browser.
* Quick way to inspect whether `Access-Control-Allow-Origin` exists and what the server returns.
* No server or build step required — single HTML file you can open on any computer.

---

## How to use

1. Save the HTML content to `check-cors.html` (or simply download the file from this repo).
2. Open the saved file in your browser (double-click or `File → Open` in the browser).

   * Tip: Running from the filesystem (`file://`) works for read-only testing, but for realistic tests prefer serving the file over HTTP (e.g., `python -m http.server`) so you can test cross-origin behavior from `http://localhost`.
3. Enter the URL you want to test (must include `http://` or `https://`).
4. Click **Check CORS**.
5. Read the result and the console-like details shown on the page.

Example URLs to try:

* `https://jsonplaceholder.typicode.com/posts/1` — should succeed (CORS-enabled).
* `https://example.com/` — often will not allow CORS (depends on the host).

---

## Interpreting the results

### 1. `Request successful (mode: cors)`

* Browser could fetch and read the response.
* You will see:

  * `response.type` (usually `"cors"` or `"basic"` depending on origin),
  * `status` code,
  * `Access-Control-Allow-Origin` header value if available,
  * and a preview of the response body (if readable).

This means the server includes the necessary CORS headers (or the same origin matches).

### 2. `Probably CORS blocked`

* `fetch` with `mode: "cors"` failed, but `mode: "no-cors"` succeeded (opaque response).
* Server is reachable but **does not send permissive CORS headers**, so the browser blocks access to the response.
* Server-side fix: include `Access-Control-Allow-Origin` (for example `*` or the requesting origin) and, if credentials are needed, configure `Access-Control-Allow-Credentials: true` + correct origin header.

### 3. `Both "cors" and "no-cors" requests failed`

* Likely problems:

  * Invalid URL or DNS failure
  * Server is down
  * Mixed content (attempting HTTP resource from HTTPS page)
  * Network blocked by firewall or adblocker
* Troubleshoot with `curl -i <URL>` or open the URL directly in a browser tab.

---

## Server-side headers that fix common CORS problems

Typical minimal header to allow any origin:

```
Access-Control-Allow-Origin: *
```

Allow specific origin only:

```
Access-Control-Allow-Origin: https://your-site.example
```

If you need to support cookies/auth (credentials):

```
Access-Control-Allow-Origin: https://your-site.example
Access-Control-Allow-Credentials: true
```

And for preflighted requests (methods or headers beyond simple GET/POST):

```
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
```

---

## Quick CLI checks

Check headers using `curl`:

```bash
curl -i https://api.example.com/endpoint
```

Look for `Access-Control-Allow-Origin` in the response headers.

Simulate a preflight (OPTIONS) request:

```bash
curl -i -X OPTIONS https://api.example.com/endpoint \
  -H "Origin: https://your-site.example" \
  -H "Access-Control-Request-Method: GET"
```

---

## Optional: Local proxy to bypass CORS (developer use only)

If you cannot change the target API, you can run a small proxy on your own server that forwards requests to the API and returns the response with permissive CORS headers. Example (Node + Express):

```js
// simple-proxy.js (example)
const express = require('express');
const fetch = require('node-fetch'); // or built-in fetch in Node 18+
const app = express();

app.use((req, res, next) => {
  res.set('Access-Control-Allow-Origin', '*'); // or restrict to your domain
  res.set('Access-Control-Allow-Methods', 'GET,POST,OPTIONS');
  res.set('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  next();
});

app.get('/proxy', async (req, res) => {
  const target = req.query.url;
  if (!target) return res.status(400).send('Missing url param');
  const response = await fetch(target);
  const body = await response.text();
  res.status(response.status).send(body);
});

app.listen(3000, () => console.log('Proxy listening on http://localhost:3000'));
```

Call it like:

```
http://localhost:3000/proxy?url=https://api.example.com/data
```

> Note: Using a proxy bypasses CORS but has security/privacy consequences. Use it only for development or when you control the proxy.

---

## Troubleshooting & tips

* If testing from an HTTPS-served page, make sure your target URL uses HTTPS (browsers block mixed content).
* If `fetch` throws a `TypeError` in CORS mode, it often indicates a CORS block (but can also signal network issues).
* Browser extensions (privacy/adblock) can interfere; try an incognito window or disable extensions to rule that out.
* To test more realistically, host the `check-cors.html` with a local static server (e.g., `python -m http.server`) so the browser treats it as an HTTP origin.

---

## Contributing

* Feel free to open issues or PRs to:

  * Add more diagnostics (e.g., preflight inspection).
  * Add a small Node/Express proxy example in the repo.
  * Add unit tests or small UI polish.

---

## License

This repository is provided under the MIT License. Use at your own risk.

---

If you want, I can:

* Add the Node/Express proxy example into the repo and update README with exact commands to run it.
* Produce a minimal `index.html` and `server.js` file for a GitHub repo layout.
* Provide a short badge and one-line description for your GitHub project header.

Which of these would you like next?
