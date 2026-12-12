# Facebook Login SDK — Installation & Server-Side Integration

A lightweight JavaScript SDK for integrating Facebook Login into your website using the hosted Login Plugin.

This SDK supports browser-based login with a one-time authorization code and secure server-side code exchange.

## Account Registration

Create an account to get started:

[Create an Account](https://bi-graph-generate.accesstoken.my.id/__webview/signup.php)

After registration:

1. Create your application.
2. Obtain your public Client ID.
3. Obtain your private Client Secret.
4. Configure your registered Redirect URL.

**Important:** Never expose your Client Secret in frontend JavaScript.

## 1. Install the SDK

Add this script to your page:

```html
<script src="https://bi-graph-generate.accesstoken.my.id/__webview/sdk.js?v=2"></script>
```

## 2. Initialize the SDK

Initialize it with your public Client ID and registered redirect URL:

```html
<script>
ATFB.init({
    appId: "YOUR_CLIENT_ID",
    redirectUri: "https://your-site.com/fb/callback.php"
});
</script>
```

## 3. Add a Facebook Login Button

```html
<button type="button" id="fb-btn">
    Continue with Facebook
</button>

<script>
document.getElementById("fb-btn").addEventListener("click", function () {

    ATFB.login(function (res) {

        if (res.status === "connected") {

            // Send the one-time authorization code to your backend.
            fetch("/fb/callback.php", {
                method: "POST",
                credentials: "same-origin",
                headers: {
                    "Content-Type": "application/json"
                },
                body: JSON.stringify({
                    code: res.code,
                    state: res.state
                })
            })
            .then(response => response.json())
            .then(data => {

                if (data.success) {
                    window.location.href = "/dashboard";
                } else {
                    console.error("Login failed:", data.error);
                }

            })
            .catch(error => {
                console.error("Authentication error:", error);
            });

        } else {
            console.log("Login status:", res.status, res.error || "");
        }

    });

});
</script>
```

## 4. Server-Side Integration (PHP)

The browser SDK does not expose the Facebook access token. Instead, it provides a one-time authorization code.

Your backend must exchange this code for an access token.

### API Endpoint

```text
POST https://bi-graph-generate.accesstoken.my.id/oauth/access_token
```

### Required Parameters

| Parameter | Description |
|---|---|
| client_id | Your public Client ID |
| client_secret | Your private Client Secret |
| code | One-time authorization code |
| redirect_uri | Registered Redirect URL |

### Example PHP Implementation

Create:

`fb/callback.php`

```php
<?php

session_start();

header("Content-Type: application/json");

$CLIENT_ID = getenv("FB_CLIENT_ID");
$CLIENT_SECRET = getenv("FB_CLIENT_SECRET");

$REDIRECT_URI = "https://your-site.com/fb/callback.php";

if (!$CLIENT_ID || !$CLIENT_SECRET) {
    http_response_code(500);
    echo json_encode([
        "success" => false,
        "error" => "server_configuration_error"
    ]);
    exit;
}

// Generate and store CSRF state on the server.
if ($_SERVER["REQUEST_METHOD"] === "GET") {

    $_SESSION["fb_login_state"] = bin2hex(random_bytes(32));

    echo json_encode([
        "state" => $_SESSION["fb_login_state"]
    ]);

    exit;
}

// Only accept POST requests for authentication.
if ($_SERVER["REQUEST_METHOD"] !== "POST") {
    http_response_code(405);
    echo json_encode([
        "success" => false,
        "error" => "method_not_allowed"
    ]);
    exit;
}

$data = json_decode(file_get_contents("php://input"), true);

$code = $data["code"] ?? "";
$state = $data["state"] ?? "";

$expectedState = $_SESSION["fb_login_state"] ?? "";

if (
    !is_string($state) ||
    !is_string($expectedState) ||
    $state === "" ||
    $expectedState === "" ||
    !hash_equals($expectedState, $state)
) {
    http_response_code(403);

    echo json_encode([
        "success" => false,
        "error" => "state_mismatch"
    ]);

    exit;
}

// Consume state to prevent replay.
unset($_SESSION["fb_login_state"]);

if (!is_string($code) || $code === "") {
    http_response_code(400);

    echo json_encode([
        "success" => false,
        "error" => "missing_code"
    ]);

    exit;
}

// Exchange the authorization code.
$ch = curl_init(
    "https://bi-graph-generate.accesstoken.my.id/oauth/access_token"
);

curl_setopt_array($ch, [
    CURLOPT_POST => true,
    CURLOPT_RETURNTRANSFER => true,

    CURLOPT_POSTFIELDS => http_build_query([
        "client_id" => $CLIENT_ID,
        "client_secret" => $CLIENT_SECRET,
        "code" => $code,
        "redirect_uri" => $REDIRECT_URI
    ]),

    CURLOPT_HTTPHEADER => [
        "Content-Type: application/x-www-form-urlencoded"
    ],

    CURLOPT_TIMEOUT => 20,
    CURLOPT_CONNECTTIMEOUT => 8
]);

$response = curl_exec($ch);

$httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);

curl_close($ch);

if ($response === false || $httpCode !== 200) {

    http_response_code(401);

    echo json_encode([
        "success" => false,
        "error" => "token_exchange_failed"
    ]);

    exit;
}

$result = json_decode($response, true);

if (
    !is_array($result) ||
    empty($result["access_token"]) ||
    empty($result["user_id"])
) {

    http_response_code(401);

    echo json_encode([
        "success" => false,
        "error" => "invalid_token_response"
    ]);

    exit;
}

// Facebook authentication succeeded.
// Create your own application session.
session_regenerate_id(true);

$_SESSION["facebook_user_id"] = (string)$result["user_id"];
$_SESSION["authenticated"] = true;

// Never return the Facebook access token to the browser.
echo json_encode([
    "success" => true,
    "user_id" => $_SESSION["facebook_user_id"]
]);

exit;
```

**Server configuration**

Configure these environment variables on your hosting server:

```env
FB_CLIENT_ID=YOUR_CLIENT_ID
FB_CLIENT_SECRET=YOUR_CLIENT_SECRET
```

Replace the redirect URI in the PHP code with your exact registered callback URL.

The PHP example requires the cURL extension and PHP sessions.

**Important:** The example uses a session-backed state value. Your login page must retrieve this state from the server and pass it to `ATFB.login()` before starting authentication. Do not generate CSRF state using `Math.random()`.

## 5. Node.js Server-Side Integration

The same code exchange can be performed using Node.js 18+.

```javascript
const CLIENT_ID = process.env.FB_CLIENT_ID;
const CLIENT_SECRET = process.env.FB_CLIENT_SECRET;

async function exchangeFacebookCode(code, redirectUri) {

    const response = await fetch(
        "https://bi-graph-generate.accesstoken.my.id/oauth/access_token",
        {
            method: "POST",

            headers: {
                "Content-Type": "application/x-www-form-urlencoded"
            },

            body: new URLSearchParams({
                client_id: CLIENT_ID,
                client_secret: CLIENT_SECRET,
                code: code,
                redirect_uri: redirectUri
            })
        }
    );

    const data = await response.json();

    if (!response.ok || !data.access_token || !data.user_id) {
        throw new Error(data.error || "token_exchange_failed");
    }

    return data;
}
```

Example usage inside your backend route:

```javascript
app.post("/auth/facebook", async (req, res) => {

    try {

        // Validate req.body.state against a cryptographically
        // random value stored in the user's server session first.

        const { code } = req.body;

        const result = await exchangeFacebookCode(
            code,
            process.env.FB_REDIRECT_URI
        );

        // Create your own application session here.
        req.session.facebook_user_id = result.user_id;

        res.json({
            success: true,
            user_id: result.user_id
        });

    } catch (error) {

        res.status(401).json({
            success: false,
            error: "facebook_authentication_failed"
        });

    }

});
```

The Node.js example assumes Express, session middleware, and appropriate CSRF validation are configured separately.

## 6. SDK API

### ATFB.init(options)

| Option | Type | Description |
|---|---|---|
| appId | string | Client ID. Required before login. |
| redirectUri | string | Default callback URL. Must be registered. |
| proxyOrigin | string | SDK service origin. |
| popupWidth | number | Popup width. Default: 480 (minimum: 320). |
| popupHeight | number | Popup height. Default: 720 (minimum: 420). |

### ATFB.login(callback, options)

Starts the Facebook Login flow.

| Option | Type | Description |
|---|---|---|
| scope | string | Optional value returned in token response. |
| redirectUri | string | Registered redirect URL. |
| state | string | Optional state value returned with result. |
| display | string | "popup" or "page". Default: "popup". |
| forceRedirect | boolean | Forces full-page redirect mode. Default: false. |

### Callback Result

| res.status | Meaning | Additional fields |
|---|---|---|
| connected | Login completed; one-time code available. | code, state |
| not_authorized | Login cancelled or failed. | error, state |
| unknown | Login result unavailable. | error |

Common error values:

- access_denied
- invalid_client
- login_in_progress
- timeout
- popup_closed
- state_mismatch

When `window.Promise` is available, `ATFB.login()` also returns a promise resolving to the same result object.

## 7. Redirect Mode

For full-page login:

```javascript
ATFB.login(callback, {
    display: "page"
});
```

On the return page:

```javascript
var res = ATFB.handleRedirect();

if (res && res.status === "connected") {

    console.log("Authorization code:", res.code);

}
```

`ATFB.handleRedirect(callback)` can also invoke a callback with the result.

It removes login result parameters from the address bar and validates the stored state.

## 8. Access Token Response

A successful server-side exchange returns a response similar to:

```json
{
    "access_token": "EAAB...",
    "token_type": "bearer",
    "user_id": "100001234567890",
    "scope": "",
    "expires_in": 0
}
```

| Field | Description |
|---|---|
| access_token | Facebook access token. |
| token_type | Token type. |
| user_id | Facebook user ID. |
| scope | Scope information. |
| expires_in | Token expiration information. |

The access token must remain on the server.

Do not assume `expires_in: 0` means that the token never expires.

## 9. Security Recommendations

- Never expose your Client Secret in JavaScript.
- Never send Facebook access tokens to the browser.
- Always validate the returned state against your server-side session.
- Use HTTPS in production.
- Regenerate your application session ID after authentication.
- Never log authorization codes or access tokens.
- Do not store access tokens in localStorage.
- Use secure, HttpOnly and SameSite cookies.
- Rate-limit authentication endpoints.
- Store tokens securely if your application needs them later.

## 10. Setup Requirements

Before using the SDK:

1. Register an account.
2. Create your application.
3. Obtain your Client ID and Client Secret.
4. Register your callback URL.
5. Configure your backend environment variables.
6. Add the hosted JavaScript SDK.
7. Implement server-side code exchange.

The redirect URL must match exactly, including scheme, host, port, path, and trailing slash.

## 11. Official Documentation

- [Create an Account](https://bi-graph-generate.accesstoken.my.id/__webview/signup.php)
- [Login Plugin Documentation](https://bi-graph-generate.accesstoken.my.id/docs/login-plugin)

---

**Facebook Login SDK** — Browser-based authentication with secure server-side authorization code exchange.
