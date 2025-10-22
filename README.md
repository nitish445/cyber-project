## XSS Lab Guide

### Objectives
- **Understand**: What reflected, stored, and DOM-based XSS are and how they differ.
- **Practice**: Finding XSS using bWAPP and observing traffic in Burp Suite.
- **Mitigate**: Apply effective defenses (output encoding, CSP, and cookie flags).

### Prerequisites
- **Web basics**: HTTP request/response, parameters, status codes.
- **HTML/JavaScript**: Elements, attributes, event handlers, basic JS.
- **Tools**: bWAPP and Burp Suite Community Edition installed.

## Lab Set-up

### Option A: Run bWAPP with Docker (recommended)
1. **Start container**:
   ```bash
   docker run -d --name bwapp -p 8081:80 raesene/bwapp
   ```
2. **Initialize database**: Open `http://localhost:8081/install.php` and click the button to create the database. If prompted again later, revisit `install.php`.
3. **Log in**: Go to `http://localhost:8081/login.php`.
   - Username: `bee`
   - Password: `bug`
4. **Set security level**: From the left menu, open "Set Security Level" and choose `low` to begin. You can raise it later to see mitigations.

Tips:
- If port 8081 is busy, change the left side of `-p <hostPort>:80`.
- To reset bWAPP, revisit `install.php` and re-run the setup.

### Option B: Use the Bee-Box VM (offline image)
- Download the official Bee-Box VM (search for "bWAPP Bee-Box download").
- Import into VirtualBox/VMware, start the VM, and browse to `http://<bee-box-ip>/bWAPP/`.
- Credentials are the same: `bee` / `bug`.

### Set up Burp Suite Community
1. **Start Burp Suite** and use the Temporary Project with default settings.
2. **Use Burp's embedded browser** (simplest): Proxy works out of the box. In Burp, go to "Proxy" → "Open Browser".
   - Or configure your own browser:
     - Set HTTP proxy to `127.0.0.1` and port `8080`.
     - Ensure `localhost` and `127.0.0.1` are NOT excluded from proxying.
3. **Install Burp CA certificate** (to avoid TLS warnings on HTTPS):
   - With your browser pointed through Burp, visit `http://burp` and follow instructions to install the CA certificate as a trusted authority for HTTPS interception.

## Exercises

### Exercise 1: Identifying Reflected XSS
Goal: Find and exploit a reflected XSS in bWAPP.

1. **Prepare**
   - Log in to bWAPP (`bee`/`bug`), ensure security level is `low`.
   - In the "Choose your bug" dropdown, select `XSS - Reflected (GET)` (or `(POST)` for variety), then click "Hack".
2. **Test a basic payload**
   - In the text input, submit:
     ```html
     <script>alert(1)</script>
     ```
   - If a popup appears, you have reflected XSS.
3. **Observe in Burp**
   - Intercept the request in Burp (Proxy → Intercept) and send it to Repeater.
   - Vary payloads and contexts (parameter names often include `name`, `message`, etc.).
4. **Try filter evasions** (useful when security level is higher)
   - Attribute context:
     ```html
     " autofocus onfocus=alert(1) x="
     ```
   - Image error handler:
     ```html
     <img src=x onerror=alert(1)>
     ```
   - Breaking out of attributes:
     ```html
     "><script>alert(1)</script>
     ```
5. **Document** the vulnerable parameter and the reflected context (HTML body, attribute, or script).

Success criteria:
- You can trigger an alert via reflected input and explain the injection context.

### Exercise 2: Identifying Stored XSS
Goal: Find an input that persists (e.g., a comment) and executes on later views.

1. **Navigate** to `XSS - Stored (Blog)` (or similar stored XSS challenges) and click "Hack".
2. **Submit a payload** in the comment/message field:
   ```html
   <script>alert('stored')</script>
   ```
3. **Verify persistence** by reloading the page and/or viewing the list where your input is displayed. The alert should trigger without resubmission.
4. **Experiment** with alternative payloads if simple `<script>` is filtered on higher levels:
   - Event handler:
     ```html
     <p onclick=alert('x')>click me</p>
     ```
   - Image error handler:
     ```html
     <img src=bad onerror=alert('x')>
     ```
   - `svg` handler:
     ```html
     <svg onload=alert('x')></svg>
     ```
5. **Use Burp** to confirm that the stored payload is written to and retrieved from the server.

Success criteria:
- Payload persists and executes for you and other viewers.

### Exercise 3: Mitigating XSS
Goal: Apply or validate server-side and client-side defenses that stop the payloads above.

1. **Raise bWAPP security level** to `high` and retest Exercises 1–2. Note which payloads are blocked.
2. **Output encoding (primary defense)**
   - Encode user-controlled data at the point of output, specific to context:
     - HTML body: encode `<`, `>`, `&`, `"`, and `'`.
     - HTML attributes: also encode quotes; wrap in quotes.
     - JavaScript context: avoid inline JS; if needed, safely serialize with `JSON.stringify`/`json_encode` and place in data attributes.
     - URLs: percent-encode parameters.
3. **Content Security Policy (CSP)** to limit script execution sources:
   - Start with a restrictive policy and relax as needed:
     ```http
     Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'self'
     ```
   - Avoid `unsafe-inline` and `unsafe-eval`. Use nonces or hashes for inline scripts if required.
4. **Cookie flags** to reduce session theft impact:
   - `HttpOnly; Secure; SameSite=Lax` (or `Strict` if acceptable).
5. **Avoid dangerous sinks**
   - Do not use `innerHTML` with untrusted data. Prefer `textContent` or safe templating frameworks that auto-escape.
6. **Server-side example (PHP)**
   - Prefer context-aware escaping like `htmlspecialchars($value, ENT_QUOTES, 'UTF-8')` when rendering into HTML.
   - Sanitization (removing tags) is not sufficient by itself.

Verification checklist:
- The exact payloads used earlier render as harmless text.
- View-source shows encoded characters (e.g., `<` becomes `&lt;`).
- Burp responses reflect encoded values; no executable markup.

## Troubleshooting
- **No popup?** Ensure bWAPP security level is `low` for discovery; switch to `high` for mitigation testing.
- **Nothing intercepted in Burp?** Confirm your browser is actually proxied through `127.0.0.1:8080` and that local addresses are proxied.
- **DB errors in bWAPP?** Revisit `install.php` to recreate the database.
- **Port conflicts?** Change the Docker host port mapping, e.g., `-p 9090:80` and browse `http://localhost:9090/`.

## Cleanup
- **Docker**: `docker rm -f bwapp`
- **Bee-Box VM**: power off and remove from your hypervisor.
- **Browser**: revert proxy settings if you changed them manually.
