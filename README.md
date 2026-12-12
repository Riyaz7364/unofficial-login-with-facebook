# Facebook Login SDK — Installation & Usage

## Account Registration

Create an account to get started:

[Create an Account](https://bi-graph-generate.accesstoken.my.id/__webview/signup.php)

Add a **Continue with Facebook** button to your website using the hosted browser SDK.

## 1. Install the SDK

Add this script to your page:

```html
<script src="https://bi-graph-generate.accesstoken.my.id/__webview/sdk.js?v=2"></script>
```

## 2. Initialize the SDK

Initialize it with your public Client ID and, optionally, a registered redirect URL:

```html
<script>
  ATFB.init({
    appId: "YOUR_CLIENT_ID",
    redirectUri: "https://your-site.com/fb/callback"
  });
</script>
```

## 3. Add a Facebook Login button

```html
<button type="button" id="fb-btn">Continue with Facebook</button>

<script>
  document.getElementById("fb-btn").addEventListener("click", function () {
    ATFB.login(function (res) {
      if (res.status === "connected") {
        // Send the one-time code to your website's own authentication handler.
        // The SDK does not return the Facebook access token to browser JavaScript.
        console.log("Login completed. Code received.");
      } else {
        console.log("Login status:", res.status, res.error || "");
      }
    });
  });
</script>
```

## 4. SDK API

### `ATFB.init(options)`

| Option | Type | Description |
|---|---|---|
| `appId` | string | Client ID. Required before calling `login()`. |
| `redirectUri` | string | Default callback URL. Must be registered for the client. |
| `proxyOrigin` | string | SDK service origin. Change only when using a self-hosted or custom origin. |
| `popupWidth` | number | Popup width. Default: `480` (minimum: `320`). |
| `popupHeight` | number | Popup height. Default: `720` (minimum: `420`). |

### `ATFB.login(callback, options)`

Starts the login flow. The callback receives a result object.

| Option | Type | Description |
|---|---|---|
| `scope` | string | Optional value returned in the token response. |
| `redirectUri` | string | Registered redirect URL. Defaults to the value in `init()`. |
| `state` | string | Optional state value returned with the result. |
| `display` | `"popup"` or `"page"` | Login display mode. Default: `"popup"`. |
| `forceRedirect` | boolean | Uses full-page redirect mode instead of a popup. Default: `false`. |

### Callback result

| `res.status` | Meaning | Additional fields |
|---|---|---|
| `connected` | Login completed; a one-time code is available. | `code`, `state` |
| `not_authorized` | Login was cancelled or failed. | `error`, `state` |
| `unknown` | Login result is unavailable or the popup encountered a problem. | `error` |

Common error values include `access_denied`, `invalid_client`, `login_in_progress`, `timeout`, `popup_closed`, and `state_mismatch`.

When `window.Promise` is available, `ATFB.login()` also returns a promise that resolves to the same result object.

## 5. Redirect mode

For a full-page login flow, use:

```js
ATFB.login(callback, { display: "page" });
```

On the return page, read the result with:

```js
var res = ATFB.handleRedirect();
```

`ATFB.handleRedirect(callback)` can also invoke a callback with the result. It removes the login result parameters from the address bar and validates the stored state.

## 6. Notes

- The SDK uses the configured service origin by default.
- The SDK only accepts popup messages from the configured proxy origin.
- If a popup is blocked, the SDK can fall back to full-page redirect.
- The SDK aliases `window.FB` only when a real Facebook SDK is not already present.
- The browser SDK provides a one-time login code, not the Facebook access token.

## 7. Setup requirements

Before using the SDK, obtain a Client ID and configure the redirect URL in the service dashboard. The redirect URL must match exactly, including scheme, host, port, path, and trailing slash.

The Client ID is public and may be used in browser code. Do not include private credentials in frontend code.
