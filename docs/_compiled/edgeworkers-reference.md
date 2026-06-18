# Akamai EdgeWorkers — Unified Coding Reference

Compiled from `/docs/techdocs-akamai-com/*.md`. Scan top-to-bottom to answer:
"what can I use, what are the exact signatures, what must I never do".

---

## 1. Runtime Prohibitions

Every hard constraint. Listed with the runtime consequence of violation.

### 1.1 Language / V8 Runtime

- **NEVER use `eval` or `new Function()`.** Code generation from strings is disabled — throws `EvalError` / not supported error.
- **NEVER use `SharedArrayBuffer` or `Atomics`.** V8 flag `--no-harmony-SharedArrayBuffer` is set — `ReferenceError`.
- **NEVER use WebAssembly.** V8 flag `--no-expose-wasm` is set — `WebAssembly` is undefined.
- **NEVER use DOM APIs** (`document`, `window`, etc.) — undefined references.
- **NEVER use `XMLHttpRequest` or the global `fetch()` API for network requests.** Only `httpRequest()` from the built-in `http-request` module is supported.
- **NEVER rely on `Date.now()` (or other time APIs) advancing during a single event-handler execution.** It returns the callback's start time and is frozen for the duration of the callback.
- **NEVER rely on writes to global variables persisting across separate event-handler invocations.** Different engine instances may be used — state is lost.
- **All scripts MUST be ECMAScript Modules with strict mode enabled.** Non-ESM / non-strict code is rejected at compile time.

### 1.2 Module System

- **NEVER use CommonJS `require()`.** Causes a compilation error.
- **NEVER use dynamic `import()` at runtime.** Only static `import` statements at the top of the file are permitted.
- **NEVER import arbitrary NPM packages or Node built-ins** (`fs`, `net`, `http`, `https`, `path`, `buffer`, `process`, `crypto` from Node, etc.). Only the built-in EdgeWorkers modules and the officially supported external modules are available.
- **NEVER import `stream`** (Node core). Use the built-in `'streams'` module instead.
- EdgeWorkers does not expose global `TextEncoder` / `TextDecoder`; import them from `'encoding'` or use `TextEncoderStream` / `TextDecoderStream` from `'text-encode-transform'`.

### 1.3 HTTP Methods

- **NEVER use the `CONNECT` or `TRACE` HTTP methods in any EdgeWorker event handler.** Unsupported — request is rejected.
- **`OPTIONS` is disabled by default.** To enable, set the Property Manager variable `PMUSER_EW_ENABLE_OPTIONS=true` (uppercase) AND apply the Strengthen security rule.
- **Sub-requests (`httpRequest()`) only support `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `OPTIONS`.** Other methods are rejected.
- **`request.respondWith()` only supports `GET, POST, DELETE, PUT, PATCH, HEAD, OPTIONS`** (OPTIONS requires the security rule + `PMUSER_EW_ENABLE_OPTIONS=true`).

### 1.4 `request.respondWith()` Constraints

- **NEVER let `respondWith()` body exceed 2048 characters.** Triggers an error / 500.
- **NEVER let any request body string exceed 2000 characters.** Returns 500.
- **NEVER set these hop-by-hop headers in a `respondWith()` response:** `Connection`, `Keep-Alive`, `Proxy-Authenticate`, `Proxy-Authorization`, `TE`, `Trailers`, `Transfer-Encoding`. They will break the response.
- **NEVER set or copy `Host`, `Content-Length`, or `Vary`** in a `respondWith()` response unless you are certain the values are correct (incorrect `Content-Length` breaks the response; incorrect `Vary` breaks cacheability).
- **NEVER add `Set-Cookie` via `respondWith()` by default.** Blocked unless explicitly enabled via the cookies metadata header tag.
- **NEVER modify internal Akamai headers starting with `X-Ak` or `Akamai-`.** Modifications are ignored.
- **NEVER attempt to modify `CDN-Loop`.** It is read-only; `addHeader`/`setHeader`/`removeHeader` calls are silently ignored.

### 1.5 `createResponse()` / `responseProvider` Constraints

- **NEVER import `create-response` outside `responseProvider`.** Runtime error.
- **NEVER let a `createResponse()` string body exceed 16 KB.** Throws an exception. `ReadableStream` bodies have no size limit.
- **NEVER set the same hop-by-hop / `Host` / `Content-Length` / `Vary` headers** described above in `createResponse()` responses (same consequences).
- **NEVER let an uncaught error escape during streaming.** A `200 OK` will be sent with a **truncated body** silently — the client cannot distinguish success from failure.
- **If `responseProvider` throws, the request falls back to origin.** Plan error handling accordingly.
- **`responseProvider` always sends UNCOMPRESSED responses.** Compress yourself if needed.

### 1.6 Event-Handler-Specific Forbids

- **NEVER call `request.addHeader`, `request.setHeader`, or `request.removeHeader` inside `onBotSegmentAvailable`.** APIs are unavailable in that handler.
- **NEVER rely on headers added in `onClientRequest` being visible in `onBotSegmentAvailable`.** No propagation guarantee.
- **NEVER expect modifications to `request` in `onOriginRequest` to be visible in `onOriginResponse` / `onClientResponse`.** They are not propagated.
- **NEVER modify response headers outside `onClientResponse` or `onOriginResponse`.** Attempts elsewhere are ignored or cause errors.
- **NEVER modify the cache key outside `onClientRequest`.** Calls elsewhere are ignored / error.
- **NEVER call `request.respondWith()` outside `onClientRequest`, `onClientResponse`, `onOriginRequest`, or `onOriginResponse`.** Unsupported in other handlers (notably not in `responseProvider`).
- **`request.body` is only available in `responseProvider`.** It is a read-only `ReadableStream`; never assign to it.
- **`request.botScore` is only available in `onBotSegmentAvailable`** and requires Bot Manager Premier.
- **`request.text()` / `request.json()` / `request.arrayBuffer()` / `request.route()` are available only in `onClientRequest`.**

### 1.7 `httpRequest()` Constraints

- **HTTPS only.** Other protocols are silently converted; only HTTPS is supported.
- **NEVER specify a port number in the URL.** Request is rejected.
- **NEVER target hostnames generated via automated slot matching.** Unsupported.
- **NEVER make sub-requests to hostnames not served by Akamai (no delivery product).** Fails with HTTP 400.
- **NEVER pass sub-request response headers back into the parent response.** Can cause intermittent data-corruption errors.
- **NEVER exceed the event-handler timeout.** `httpRequest()` throws a JavaScript `Error`.
- **NEVER make sub-requests from a handler that does not return a `Promise` or is not declared `async`.** The request will not complete.

### 1.8 `cacheKey` Constraints

- **NEVER call `includeCookie(name)` with a cookie set via Property Manager or EdgeWorkers `setHeader`.** Only end-user-supplied cookies are eligible.
- **NEVER call `includeHeader(name)` with a header set via Property Manager or EdgeWorkers `setHeader`.** Only end-user-supplied headers are eligible.
- **`includeQueryArgument(name)` overrides any prior `excludeQueryString()` / `includeQueryString()`.** All non-included args are dropped from the cache key.

### 1.9 `setVariable()` Constraints

- **`PMUSER_` variable name + value combined length MUST be ≤ 1024 characters.** Exceeding fails.
- **Variable name MUST be UPPERCASE and prefixed `PMUSER_`.** Lowercase / unprefixed names are not accessible.

### 1.10 Cookies Constraints

- **`Set-Cookie` mutations in `onClientResponse` will be stripped** unless the metadata tag `<edgeservices:cookie.pass-set-cookie-policy/>` is present.
- **`Cookies` constructor does NOT auto-decode percent-encoded values.** Supply a `decode` option if needed.
- **`SetCookie.toHeader()` encodes the cookie value by default.** Override with `encode` option.

### 1.11 Header Format

- **Header names MUST conform to RFC 9110.** C0 control characters in values are not allowed.
- **Header values MUST be UTF-8 strings (or arrays of UTF-8 strings).** Other encodings are unsupported.
- **`getHeaders()` normalizes keys to lower-case.** `getHeader(name)` returns `undefined` (not `[]`) when absent.

### 1.12 Crypto Constraints

- **All Web Crypto calls are asynchronous.** Forgetting `await` yields a pending Promise, not a value.
- **`CryptoKey.extractable` MUST match the `ext` field of the JWK in `importKey()`.** Mismatch causes rejection.
- **NEVER bundle key material in the EdgeWorker code.** Import via `crypto.subtle.importKey()` or generate at runtime.
- **HMAC must specify `hash` inside the algorithm object** (`{ name: "HMAC", hash: "SHA-256" }`). Omitting defaults to SHA-1, which will not match HS256 JWTs.

### 1.13 HtmlRewritingStream Constraints

- **NEVER reuse one `HtmlRewritingStream` instance across multiple HTML streams.** It is stateful — create per stream.
- **NEVER use async `onElement()` handlers.** Async functions / `await` inside handlers are unsupported.
- **NEVER store the `Element` object outside its handler.** The object is reused across matches.
- **NEVER assume inserted text is escaped.** No automatic XSS protection — escape manually.
- **NEVER assume selectors re-match inserted text.** Selectors only match the original incoming HTML.
- **Input chunks MUST be `ArrayBuffer` containing UTF-8.** Strings break the parser.

### 1.14 Encoding Module Constraints

- **`TextEncoder` from `'encoding'` is UTF-8 only.** `.encoding` is always `"UTF-8"`.
- **`atob` / `btoa` operate on binary ASCII only.** Characters outside `0–255` throw `InvalidCharacterError`.
- **`base64.decode` / `base64url.decode` / `base16.decode` return `Uint8Array` by default.** Pass `"string"` as second argument for a string return.
- **`TextDecoderOptions` coerces all values to Boolean.** `"false"` becomes `true`.
- **Whitespace is ignored in all `TextDecoder` functions.**
- **You MUST call `TextDecoder.decode()` with no arguments after the final chunk** to flush a streaming decoder.

### 1.15 Bypass Variables

Setting any of these `PMUSER_BYPASS_EW_*` variables to initial value `"true"` permanently bypasses that event handler regardless of metadata stage:

- `BYPASS_EW_CLTREQ_EVENT` → bypasses `onClientRequest` (at `client-request`)
- `BYPASS_EW_ORGNREQ_EVENT` → bypasses `onOriginRequest` (at `forward-request`)
- `BYPASS_EW_ORGNRESP_EVENT` → bypasses `onOriginResponse` (at `forward-response`)
- `BYPASS_EW_CLTRESP_EVENT` → bypasses `onClientResponse` (at `client-response`)
- `BYPASS_EW_RP_EVENT` → bypasses `responseProvider` (at `client-request`)
- `BYPASS_EW_BOTSGMNT_EVENT` → bypasses `onBotSegmentAvailable` (at `client-request-body` or `ipa-response`)

The `PMUSER_` prefix is added automatically. Initial value must be `"true"`.

---

## 2. Import Rules

### 2.1 Bundle Format

- All bundles are **ECMAScript Modules**.
- Strict mode is mandatory (`'use strict';` at the top of each module is good practice).
- Entry point exports named handler functions only (e.g. `onClientRequest`, `responseProvider`, etc.). No custom entry points.

### 2.2 Static-Import-Only Rule

```javascript
// ✅ CORRECT — static, top-of-file ESM import
import { httpRequest } from 'http-request';
import { createResponse } from 'create-response';
import { logger } from 'log';
```

```javascript
// ❌ WRONG — CommonJS require: compilation error
const { httpRequest } = require('http-request');

// ❌ WRONG — dynamic import: NOT supported at runtime
const mod = await import('create-response');
```

### 2.3 Available Built-in Modules

| Module | Import | Scope |
|---|---|---|
| `http-request` | `import { httpRequest } from 'http-request';` | All handlers (handler must be `async` or return a `Promise`) |
| `create-response` | `import { createResponse } from 'create-response';` | **`responseProvider` ONLY** |
| `log` | `import { logger } from 'log';` | All handlers |
| `cookies` | `import { Cookies, SetCookie } from 'cookies';` | All handlers |
| `url-search-params` | `import URLSearchParams from 'url-search-params';` | All handlers |
| `encoding` | `import { TextEncoder, TextDecoder, base64, base64url, base16 } from 'encoding';` | All handlers |
| `text-encode-transform` | `import { TextEncoderStream, TextDecoderStream } from 'text-encode-transform';` | All handlers |
| `streams` | `import { ReadableStream, WritableStream, TransformStream, ByteLengthQueuingStrategy, CountQueuingStrategy } from 'streams';` | All handlers |
| `html-rewriter` | `import { HtmlRewritingStream } from 'html-rewriter';` | Typically `responseProvider` |
| `crypto` | `import { crypto } from 'crypto';` | All handlers |

### 2.4 Available External Modules (licensed/optional)

| Module | Import | Purpose |
|---|---|---|
| `edgekv` | `import * as edgekv from 'edgekv';` | Access EdgeKV data |
| `hls` | `import * as hls from 'hls';` | HLS manifest/playlist manipulation, live replacement, content insertion |
| `dash` | `import * as dash from 'dash';` | DASH manifest manipulation, content insertion (no live replacement) |
| `jwt` | `import * as jwt from 'jwt';` | Verify JWT tokens (no automatic key fetching) |
| `cwt` | `import * as cwt from 'cwt';` | Create/sign/verify CWT tokens (no streaming API) |
| `watermarking` | `import * as watermarking from 'watermarking';` | ABR OTT watermarking only |

### 2.5 Relative Module Imports

Allowed for code split across multiple files within the bundle:

```javascript
// ✅ main.js
import { helper } from './helper.js';

export function responseProvider(request) {
  return new Response(helper(request));
}
```

```javascript
// ✅ helper.js
export function helper(request) {
  return `You requested ${request.url}`;
}
```

---

## 3. Event Handler Reference

Each handler is exported by name from `main.js`. Signature, available objects, and per-handler restrictions:

### 3.1 `onClientRequest(request)`

- Receives a mutable `Request`.
- Available APIs: full `request.*` API; `request.respondWith()`; `request.cacheKey.*`; `request.text()`, `request.json()`, `request.arrayBuffer()`, `request.route()`.
- **Cache-key modifications are ONLY permitted here.**
- **Body-reading methods (`text`/`json`/`arrayBuffer`) are ONLY available here.**
- Permitted to mutate request headers, set variables, redirect via `respondWith`.

### 3.2 `onOriginRequest(request)`

- Receives the outgoing `Request` (post-cache-miss, pre-origin-forward).
- Permitted: `setHeader`, `addHeader`, `removeHeader`, `respondWith`.
- **Forbidden:** changes here do NOT propagate to `onOriginResponse` / `onClientResponse`. Do not rely on visibility.

### 3.3 `onOriginResponse(request, response)`

- Receives original `request` and mutable `response` from origin (pre-cache).
- Permitted: response header mutation (`addHeader`/`setHeader`/`removeHeader`), `request.respondWith()`, `response.status` read/write.
- Typical use: strip internal debug headers before caching.

### 3.4 `onClientResponse(request, response)`

- Receives original `request` and mutable `response` (final, post-cache, pre-client).
- Permitted: response header mutation, `request.respondWith()`.
- Typical use: add branding headers (`Powered-By`), `Set-Cookie` (requires metadata tag).

### 3.5 `responseProvider(request)`

- MUST return a `Promise` resolving to an opaque object built by `createResponse()`.
- Only handler where:
  - `import { createResponse } from 'create-response';` is permitted.
  - `request.body` (`ReadableStream`) is available.
- `respondWith()` is **not** available here — use `createResponse()` to build the response.
- Response is **uncompressed**. Errors fall back to origin.
- Logging requires the multi-part response header to be enabled.

### 3.6 `onBotSegmentAvailable(request)`

- Receives `Request` with limited header APIs.
- Available: `request.botScore.responseSegment.*`, `request.respondWith()`.
- **Forbidden:** `request.addHeader`, `request.setHeader`, `request.removeHeader`.
- Headers added by `onClientRequest` are not guaranteed visible.
- Requires Bot Manager Premier.

### 3.7 HTTP Method Support per Handler

All handlers above support: `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE`, and (when enabled) `OPTIONS`. **`CONNECT` and `TRACE` are unsupported in any handler.**

### 3.8 Reference Patterns

**onClientRequest — country redirect:**
```javascript
export function onClientRequest(request) {
  if (request.userLocation.country === 'FR') {
    request.respondWith(302, { 'Location': ['https://www.example.com/fr/'] }, '');
  }
}
```

**onBotSegmentAvailable — strict-bot redirect:**
```javascript
export function onBotSegmentAvailable(request) {
  if (request.botScore.responseSegment.isStrictResponse()) {
    request.respondWith(302, { 'Location': ['https://example.com/challenge'] }, '');
  }
}
```

**onOriginRequest — add device-type header:**
```javascript
export function onOriginRequest(request) {
  if (request.device.isMobile)      request.setHeader('X-DeviceType', 'Mobile');
  else if (request.device.isTablet) request.setHeader('X-DeviceType', 'Tablet');
  else                              request.setHeader('X-DeviceType', 'Desktop');
}
```

**onOriginResponse — strip debug header:**
```javascript
export function onOriginResponse(request, response) {
  response.removeHeader('InternalDebugHeader');
}
```

**onClientResponse — add branding header:**
```javascript
export function onClientResponse(request, response) {
  response.addHeader('Powered-By', 'Akamai EdgeWorkers');
}
```

**responseProvider — generate response:**
```javascript
import { createResponse } from 'create-response';
export function responseProvider(request) {
  const html = '<html><body><p>Hello World</p></body></html>';
  return Promise.resolve(createResponse(200, {}, html));
}
```

---

## 4. API Reference

### 4.1 `Request` Object

| API | Signature | Notes |
|---|---|---|
| `request.body` | `ReadableStream` (read-only) | **`responseProvider` only.** |
| `request.botScore` | `object` (read-only) | **`onBotSegmentAvailable` only.** |
| `request.cacheKey` | `object` (read-only) | Mutations only in `onClientRequest`. |
| `request.clientIp` | `string` (read-only) | IPv4 or IPv6. |
| `request.cpCode` | `number` (read-only) | Property CP code. |
| `request.device` | `object \| null` (read-only) | `null` without Edge Device Characteristics entitlement. |
| `request.host` | `string` (read-only) | Value of incoming `Host`. |
| `request.method` | `string` (read-only) | HTTP method. |
| `request.path` | `string` (read-only) | Path without query string; defaults to `/`. |
| `request.query` | `string` (read-only) | Query string; `""` if none. |
| `request.scheme` | `string` (read-only) | `"http"` or `"https"`. |
| `request.url` | `string` (read-only) | `"/path?query"`. |
| `request.userLocation` | `object` (read-only) | All sub-fields read-only. |
| `request.respondWith(status, headers, body, [deny_reason])` | `void` | Terminates flow. Body ≤ 2048 chars. |
| `request.addHeader(name, value)` | `void` | `value`: string or array. Not in `onBotSegmentAvailable`. |
| `request.getHeader(name)` | `string[] \| undefined` | Returns array of values. |
| `request.getHeaders()` | `Object<string, string[]>` | Lower-cased keys. |
| `request.setHeader(name, value)` | `void` | Overwrites. Not in `onBotSegmentAvailable`. |
| `request.removeHeader(name)` | `void` | Not in `onBotSegmentAvailable`. |
| `request.getVariable(name)` | `string \| undefined` | `PMUSER_*` (uppercase). |
| `request.setVariable(name, value)` | `void` | `PMUSER_*` (uppercase). Name+value ≤ 1024 chars. |
| `request.route()` | `void` | `onClientRequest` only. |
| `request.text()` | `Promise<string>` | `onClientRequest` only. |
| `request.json()` | `Promise<any>` | `onClientRequest` only. |
| `request.arrayBuffer()` | `Promise<ArrayBuffer>` | `onClientRequest` only. |
| `request.wasTerminated()` | `boolean` | True if `respondWith()` was called. |

### 4.2 `Response` Object (mutable in `onOriginResponse` / `onClientResponse`)

| API | Signature | Notes |
|---|---|---|
| `response.status` | `number` (get/set) | 2xx/3xx/4xx/5xx. |
| `response.addHeader(name, value)` | `void` | Appends; does not overwrite. |
| `response.getHeader(name)` | `string[] \| undefined` | Case-insensitive name; `undefined` when absent. |
| `response.getHeaders()` | `Object<string, string[]>` | Lower-cased keys. |
| `response.setHeader(name, value)` | `void` | Replaces. |
| `response.removeHeader(name)` | `void` | Case-insensitive. |

### 4.3 `request.cacheKey` (onClientRequest only)

| API | Notes |
|---|---|
| `excludeQueryString()` | Excludes entire query string from key. |
| `includeQueryString()` | Default behavior; include entire query string. |
| `includeQueryArgument(name: string)` | Include only this arg; OVERRIDES any earlier include/exclude on query string. |
| `includeCookie(name: string)` | End-user cookies only. |
| `includeHeader(name: string)` | End-user headers only. |
| `includeVariable(name: string)` | Must start with `PMUSER_`. |

### 4.4 `request.device` (read-only)

`acceptsThirdPartyCookies`, `brandName`, `hasAjaxSupport`, `hasCookieSupport`, `hasFlashSupport`, `isMobile`, `isTablet`, `isWireless`, `marketingName`, `mobileBrowser`, `mobileBrowserVersion`, `modelName`, `os`, `osVersion`, `physicalScreenHeight` (mm), `physicalScreenWidth` (mm), `resolutionHeight` (px), `resolutionWidth` (px), `xhtmlSupportLevel`.

May return `null` overall when the contract lacks the Edge Device Characteristics entitlement — always guard.

### 4.5 `request.userLocation` (read-only)

| Property | Type | Example |
|---|---|---|
| `areaCodes` | `Array<string>` | `["617"]` |
| `bandwidth` | `string` | |
| `city` | `string` | `"CAMBRIDGE"` (within ~50-mile radius) |
| `continent` | `string` | `"NA"` |
| `country` | `string` | `"US"` (ISO-3166 two-letter) |
| `dma` | `string` | |
| `fips` | `Array<string>` | five-digit county codes |
| `latitude` | `string` | `"42.364948"` |
| `longitude` | `string` | `"-71.088783"` |
| `networkType` | `string` | `"mobile"` |
| `region` | `string` | `"MA"` (ISO-3166 region) |
| `timezone` | `string` | `"GMT"` |
| `zipCode` | `string` | `"02114+02134+02138-02142"` — single string; `+` separator, `-` range |

### 4.6 `request.botScore.responseSegment` (onBotSegmentAvailable only)

| Method | Meaning |
|---|---|
| `isHuman()` | No detections; score = 0. |
| `isCautiousResponse()` | Least likely bot. |
| `isStrictResponse()` | Mix of bot and human traffic. |
| `isSafeguarResponse()` | Set aside for special handling. **Exact spelling — note missing second "d".** |
| `isAggressiveResponse()` | Highest bot score. |
| `isUnexpectedResponse()` | Segment not recognized by EdgeWorkers runtime. |

### 4.7 `httpRequest` Module

```
import { httpRequest } from 'http-request';
httpRequest(url [, options]) → Promise<httpResponse>
```

Options object:

| Key | Type | Default |
|---|---|---|
| `method` | `string` | `"GET"` |
| `headers` | `Object<string, string[]>` | `{}` |
| `body` | `string \| ReadableStream` | none |
| `timeout` | `number` (ms) | platform default |

`httpResponse`:

| Member | Signature |
|---|---|
| `body` | `ReadableStream` (read-only) |
| `ok` | `boolean` (read-only; true for 2xx) |
| `status` | `number` (read-only) |
| `getHeader(name)` | `Array<string> \| undefined` |
| `getHeaders()` | mutable `Object<string, string[]>` |
| `json()` | `Promise<any>` (buffered) |
| `text()` | `Promise<string>` (buffered) |

`httpResponseHeaders.get(name)` returns a single comma-joined string (or `null`); use `getHeader()` for `Set-Cookie`.

### 4.8 `createResponse` Module (responseProvider only)

```
import { createResponse } from 'create-response';
// Positional:
createResponse(status, headers, body, [deny_reason])
// Options-object:
createResponse([body, [options]])    // options = {status?, headers?, deny_reason?}
```

- `body`: `string` (≤ 16 KB) or `ReadableStream` (no limit).
- Invalid params throw an exception.
- Defaults: `status=200`, `headers={}`, `deny_reason=""`.

### 4.9 `cookies` Module

```
import { Cookies, SetCookie } from 'cookies';
new Cookies([cookieHeader: string|Array], [{ decode?: fn }])
new SetCookie([cookieHeader: string|Object], [{ decode?: fn }])
```

`Cookies` methods: `.get(name) → string`, `.getAll(name) → Array`, `.names() → Array<string>`, `.add(name, value)`, `.delete(name)` (removes all with that name), `.toHeader([{ encode?: fn }]) → string`.

`SetCookie` assignable properties: `name`, `value`, `domain`, `expires` (Date, GMT), `httpOnly`, `maxAge` (seconds), `path`, `sameSite` (`'Strict' | 'Lax' | 'None'`), `secure`.
`SetCookie.toHeader([{ encode?: fn }]) → string` (encodes value by default).

Required metadata tag to preserve `Set-Cookie`:
```xml
<edgeservices:cookie.pass-set-cookie-policy/>
```

### 4.10 `url-search-params` Module

```
import URLSearchParams from 'url-search-params';
new URLSearchParams(init)             // init: string | object | URLSearchParams
URLSearchParams.get(name) → string | null
```
**Default import (not named).** Not exposed as a global.

### 4.11 `log` Module

```
import { logger } from 'log';
logger.debug(format, ...args)
logger.info(format, ...args)
logger.warn(format, ...args)
logger.error(format, ...args)
logger.trace(format, ...args)
```
Output is emitted only when *enhanced debug headers* or *DataStream 2* is enabled. Otherwise the format string is left as-is and no log headers are sent. `console.*` is not supported.

### 4.12 `encoding` Module

```
import { TextEncoder, TextDecoder, base64, base64url, base16 } from 'encoding';

new TextEncoder()                           // UTF-8 only; .encoding === "UTF-8"
TextEncoder.encode(text) → Uint8Array

new TextDecoder([utfLabel='UTF-8'], [options])
TextDecoder.decode([buffer], [{ stream?: boolean }]) → string
TextDecoder.fatal, ignoreBOM, encoding      // read-only

atob(encodedData) → string                  // binary ASCII only
btoa(stringToEncode) → string               // binary ASCII only

base64.decode(str, [outputFormat]) → Uint8Array | string  // "string" → string
base64.encode(bytes) → string

base64url.decode(str, [outputFormat]) → Uint8Array | string
base64url.encode(bytes) → string

base16.decode(str, [outputFormat]) → Uint8Array | string
base16.encode(bytes) → string               // hex
```
Streaming decode: after the final chunk, call `decoder.decode()` with no args to flush.

### 4.13 `streams` Module

```
import {
  ReadableStream, WritableStream, TransformStream,
  ByteLengthQueuingStrategy, CountQueuingStrategy
} from 'streams';
```
WHATWG-compliant constructors. `pipeThrough(transform)` and `pipeTo(writable)` on `ReadableStream`.

### 4.14 `text-encode-transform` Module

```
import { TextEncoderStream, TextDecoderStream } from 'text-encode-transform';
new TextEncoderStream()    // strings → Uint8Array (UTF-8)
new TextDecoderStream()    // Uint8Array → strings (UTF-8)
```
Use with `readable.pipeThrough(...)`. Use `pipeThrough()`, not Node-style `.pipe()`.

### 4.15 `html-rewriter` Module

```
import { HtmlRewritingStream } from 'html-rewriter';
new HtmlRewritingStream()                            // stateful; one per stream
rewriter.onElement(selector: string, handler: (el: Element) => void)
```
`Element` API (sync handler only):

- `before(newText: string)`
- `after(newText: string, options?: { insert_implicit_close?: boolean })`
- `append(newText: string, options?: { insert_implicit_close?: boolean })` (FIFO across calls)
- `prepend(newText: string)` (LIFO across calls)
- `getAttribute(name) → string | undefined` (case-insensitive)
- `setAttribute(name, value)`
- `removeAttribute(name) → string | undefined`
- `replaceChildren(newText, options?)` (last call wins)
- `replaceWith(newText, options?)`
- `selector` (string property), `tag` (lower-case tag name)

Use as transform: `htmlResponse.body.pipeThrough(rewriter)`. No automatic escaping — escape user-supplied content manually.

### 4.16 `crypto` Module (Web Crypto Subtle)

```
import { crypto } from 'crypto';

crypto.subtle.generateKey(algorithm, extractable, keyUsages) → Promise<CryptoKey|CryptoKeyPair>
crypto.subtle.importKey(format, keyData, algorithm, extractable, keyUsages) → Promise<CryptoKey>
   // format: "raw" | "pkcs8" | "spki" | "jwk"
crypto.subtle.exportKey(format, key) → Promise<ArrayBuffer | Object>
crypto.subtle.sign(algorithm, key, data) → Promise<ArrayBuffer>
crypto.subtle.verify(algorithm, key, signature, data) → Promise<boolean>
crypto.subtle.encrypt(algorithm, key, data) → Promise<ArrayBuffer>
crypto.subtle.decrypt(algorithm, key, data) → Promise<ArrayBuffer>
```
Algorithm examples:
```
{ name: "ECDSA", namedCurve: "P-256", hash: "SHA-256" }
{ name: "HMAC", hash: "SHA-256" }
{ name: "RSASSA-PKCS1-v1_5", hash: "SHA-256" }
{ name: "RSA-PSS", hash: "SHA-256" }
{ name: "AES-CBC", iv: Uint8Array }
// AES-GCM, AES-CTR similar with algorithm-specific params
```

### 4.17 External Modules — Signatures

- **`jwt`**: `jwt.verify(token, publicKeyPem) → boolean`. No automatic key fetching — supply the key.
- **`cwt`**: `cwt.sign(payload, privateKeyPem) → signedCwt`; in-memory only (no streaming).
- **`hls`**: `hls.parse(manifestString) → manifest`; `manifest.addVariant({uri, bandwidth})`; `hls.stringify(manifest) → string`. Only `hls` supports live program replacement.
- **`dash`**: manifest manipulation and content insertion (no live replacement).
- **`watermarking`**: ABR OTT content only.
- **`edgekv`**: KV store access (see separate EdgeKV guide for exact API).

---

## 5. Cross-Reference

### 5.1 Object × Handler Availability Matrix

| Object / API | onClientRequest | onOriginRequest | onOriginResponse | onClientResponse | responseProvider | onBotSegmentAvailable |
|---|---|---|---|---|---|---|
| `request` (read-only props) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `request.respondWith()` | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ |
| `request.addHeader / setHeader / removeHeader` | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ |
| `request.cacheKey.*` | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| `request.body` (ReadableStream) | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ |
| `request.text() / json() / arrayBuffer() / route()` | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| `request.botScore` | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ |
| `request.device` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `request.userLocation` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `request.getVariable / setVariable` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `response.*` (status, headers) | n/a | n/a | ✓ | ✓ | n/a | n/a |
| `createResponse()` | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ |
| `httpRequest()` (sub-request) | ✓ (async) | ✓ (async) | ✓ (async) | ✓ (async) | ✓ (async) | ✓ (async) |
| `logger.*` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `Cookies` / `SetCookie` | ✓ | ✓ | ✓ | ✓ (Set-Cookie needs metadata tag) | ✓ | ✓ |
| `URLSearchParams` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `HtmlRewritingStream` | ✓ | ✓ | ✓ | ✓ | ✓ (primary use) | ✓ |
| `crypto.subtle.*` | ✓ (async) | ✓ (async) | ✓ (async) | ✓ (async) | ✓ (async) | ✓ (async) |
| `streams.*`, `text-encode-transform.*`, `encoding.*` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### 5.2 Object Interaction Map

- **`request.respondWith()`** terminates the flow → all downstream handlers and `response` mutations are bypassed.
- **`request.cacheKey.includeCookie/includeHeader`** ↔ **end-user `Cookie` / request headers only** (not headers added by EW or PM).
- **`request.cacheKey.includeVariable`** ↔ **`request.setVariable('PMUSER_*')`** — variables defined here can be referenced in the cache key.
- **`responseProvider`** ↔ **`createResponse()`** ↔ **`request.body` (ReadableStream)** ↔ **`httpRequest()`** ↔ **`HtmlRewritingStream`** ↔ **stream transforms** (`TextDecoderStream`, `TextEncoderStream`, custom `TransformStream`).
- **`onBotSegmentAvailable`** ↔ **`request.botScore.responseSegment`** ↔ **`request.respondWith()`** (only mutator allowed in this handler).
- **`Cookies` / `SetCookie`** read with `request.getHeader('Cookie')`, write with `request.setHeader('Cookie', ...)` (request side) or `response.setHeader('Set-Cookie', ...)` (response side; requires metadata tag for `onClientResponse`).
- **`crypto.subtle`** ↔ **`encoding` module** for converting between base64/base64url ↔ `Uint8Array` ↔ strings before signing/verifying.
- **`logger`** output requires enhanced debug headers OR DataStream 2; in `responseProvider` also requires multi-part response header.

### 5.3 Module Co-dependencies

```
responseProvider  ──┬── create-response       (createResponse)
                    ├── http-request          (httpRequest → upstream body)
                    ├── html-rewriter         (HtmlRewritingStream — pipeThrough)
                    ├── streams               (custom transforms)
                    └── text-encode-transform (TextEncoderStream / TextDecoderStream)

crypto.subtle     ──── encoding              (base64 / base64url / TextEncoder)

cookies           ──┬── request.getHeader('Cookie')
                    └── response.setHeader('Set-Cookie', ...)  [+ metadata tag]
```

---

## 6. Known Failure Patterns

### 6.1 Dynamic import — fails at runtime
```javascript
// ❌ WRONG — dynamic import is NOT supported at runtime
export async function responseProvider(request) {
  const { createResponse } = await import('create-response');
  return Promise.resolve(createResponse(200, {}, 'hi'));
}

// ✅ CORRECT — static top-of-file import
import { createResponse } from 'create-response';
export function responseProvider(request) {
  return Promise.resolve(createResponse(200, {}, 'hi'));
}
```

### 6.2 `require()` — compilation error
```javascript
// ❌ WRONG — CommonJS not supported; compile error
const { httpRequest } = require('http-request');

// ✅ CORRECT
import { httpRequest } from 'http-request';
```

### 6.3 Using `fetch()` for sub-requests — not supported
```javascript
// ❌ WRONG — global fetch is unavailable
const resp = await fetch('https://origin.example.com/api');

// ✅ CORRECT
import { httpRequest } from 'http-request';
const resp = await httpRequest('https://origin.example.com/api');
```

### 6.4 Importing `create-response` outside `responseProvider`
```javascript
// ❌ WRONG — runtime error: create-response not allowed here
import { createResponse } from 'create-response';
export function onClientRequest(request) { /* ... */ }

// ✅ CORRECT — only inside responseProvider
import { createResponse } from 'create-response';
export function responseProvider(request) {
  return Promise.resolve(createResponse(200, {}, 'ok'));
}
```

### 6.5 Sub-request from a non-async handler
```javascript
// ❌ WRONG — handler returns void; Promise is discarded
export function onClientRequest(request) {
  httpRequest('/api');   // never completes from EW's POV
}

// ✅ CORRECT — async or return the Promise
export async function onClientRequest(request) {
  await httpRequest('/api');
}
// or
export function onClientRequest(request) {
  return httpRequest('/api');
}
```

### 6.6 Mutating headers in `onBotSegmentAvailable`
```javascript
// ❌ WRONG — addHeader/setHeader/removeHeader unavailable here
export function onBotSegmentAvailable(request) {
  request.setHeader('X-Bot', 'true');   // TypeError / no-op
}

// ✅ CORRECT — only respondWith and botScore reads are allowed
export function onBotSegmentAvailable(request) {
  if (request.botScore.responseSegment.isAggressiveResponse()) {
    request.respondWith(403, {}, 'Blocked');
  }
}
```

### 6.7 `respondWith()` body too large
```javascript
// ❌ WRONG — body > 2048 chars triggers error
request.respondWith(200, {}, hugeHtmlString);   // 5 KB → fails

// ✅ CORRECT — use responseProvider + createResponse (16 KB string, or stream)
```

### 6.8 `createResponse()` string body too large
```javascript
// ❌ WRONG — string > 16 KB throws exception
createResponse(200, {}, megabyteString);

// ✅ CORRECT — use a ReadableStream body (no size limit)
const stream = new ReadableStream({
  start(c) { c.enqueue(new TextEncoder().encode(part)); c.close(); }
});
createResponse(200, { 'Content-Type': ['text/html'] }, stream);
```

### 6.9 Misspelling `isSafeguarResponse`
```javascript
// ❌ WRONG — TypeError: isSafeguardResponse is not a function
if (request.botScore.responseSegment.isSafeguardResponse()) { /* ... */ }

// ✅ CORRECT — note missing second "d"
if (request.botScore.responseSegment.isSafeguarResponse()) { /* ... */ }
```

### 6.10 JWK `ext` / `extractable` mismatch
```javascript
// ❌ WRONG — importKey rejects: ext:true with extractable:false
await crypto.subtle.importKey('jwk',
  { ext: true, /* ... */ },
  { name: 'HMAC', hash: 'SHA-256' },
  false,                                // extractable
  ['verify']);

// ✅ CORRECT — match the flags
await crypto.subtle.importKey('jwk',
  { ext: false, /* ... */ },
  { name: 'HMAC', hash: 'SHA-256' },
  false,
  ['verify']);
```

### 6.11 HMAC missing `hash` — silently uses SHA-1
```javascript
// ❌ WRONG — defaults to SHA-1; HS256 JWT verification fails
await crypto.subtle.importKey('jwk', jwk, { name: 'HMAC' }, false, ['verify']);

// ✅ CORRECT — specify hash in the algorithm
await crypto.subtle.importKey('jwk', jwk, { name: 'HMAC', hash: 'SHA-256' }, false, ['verify']);
```

### 6.12 Setting hop-by-hop headers in `respondWith` / `createResponse`
```javascript
// ❌ WRONG — breaks response
request.respondWith(200, { 'Transfer-Encoding': ['chunked'] }, '...');

// ✅ CORRECT — omit hop-by-hop headers; let the platform manage them
request.respondWith(200, { 'Content-Type': ['text/plain'] }, '...');
```

### 6.13 Cache-key mutation outside `onClientRequest`
```javascript
// ❌ WRONG — ignored / error
export function onOriginRequest(request) {
  request.cacheKey.includeQueryArgument('id');
}

// ✅ CORRECT — only in onClientRequest
export function onClientRequest(request) {
  request.cacheKey.includeQueryArgument('id');
}
```

### 6.14 `URLSearchParams` assumed global
```javascript
// ❌ WRONG — ReferenceError: URLSearchParams is not defined
const params = new URLSearchParams(request.query);

// ✅ CORRECT — default import from 'url-search-params'
import URLSearchParams from 'url-search-params';
const params = new URLSearchParams(request.query);
```

### 6.15 Async `onElement` handler in HtmlRewritingStream
```javascript
// ❌ WRONG — async handlers unsupported; HTML emitted before promise resolves
rewriter.onElement('a', async el => {
  const data = await httpRequest('/lookup');   // ignored
  el.setAttribute('data-x', await data.text());
});

// ✅ CORRECT — pre-fetch before building the pipeline; handler stays sync
const data = await (await httpRequest('/lookup')).text();
rewriter.onElement('a', el => el.setAttribute('data-x', data));
```

### 6.16 Unescaped insertion via HtmlRewritingStream — XSS
```javascript
// ❌ WRONG — user input inserted raw
rewriter.onElement('div', el => el.append(userControlled));

// ✅ CORRECT — escape manually
function esc(s) {
  return s.replace(/[&<>"']/g, c =>
    ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
rewriter.onElement('div', el => el.append(esc(userControlled)));
```

### 6.17 Forwarding sub-request headers — data corruption
```javascript
// ❌ WRONG — can cause intermittent data corruption
const sub = await httpRequest('/upstream');
return createResponse(sub.status, sub.getHeaders(), sub.body);

// ✅ CORRECT — pass an explicit minimal headers map
return createResponse(
  sub.status,
  { 'Content-Type': sub.getHeader('Content-Type') || ['text/html'] },
  sub.body
);
```

### 6.18 Sub-request with port — rejected
```javascript
// ❌ WRONG — ports are not allowed
await httpRequest('https://origin.example.com:8443/api');

// ✅ CORRECT — no port
await httpRequest('https://origin.example.com/api');
```

### 6.19 `Set-Cookie` from `onClientResponse` stripped
```javascript
// ❌ Symptom — header set in EW does not reach client
export function onClientResponse(request, response) {
  response.setHeader('Set-Cookie', 'session=abc');
}
// FIX — add to EdgeWorker metadata:
//   <edgeservices:cookie.pass-set-cookie-policy/>
```

### 6.20 Persisting state in globals across invocations
```javascript
// ❌ WRONG — different engine instances; state is lost
let counter = 0;
export function onClientRequest(request) {
  counter++;                                   // unreliable
  request.setHeader('X-Counter', String(counter));
}

// ✅ CORRECT — use EdgeKV (external module) or PMUSER_ variables for persistence
```

### 6.21 Streaming error → silent truncation
```javascript
// ❌ WRONG — error mid-stream → client sees 200 OK with truncated body
const stream = new ReadableStream({
  async start(controller) {
    controller.enqueue(chunk1);
    throw new Error('boom');                   // silently truncates
  }
});

// ✅ CORRECT — catch errors before starting the stream, return proper status
try { /* prepare */ } catch (e) {
  return createResponse(500, {}, 'failed');
}
```
