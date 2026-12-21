# SQ1 – The Unwinnable Game

> **Scope:** This walkthrough describes a method, not a verified target transcript. The challenge statement identifies web enumeration, JavaScript analysis, an exposed HMAC secret, HMAC-SHA256, Python automation, and vault access, but does not provide a target URL, endpoint, request schema, secret, or result. Discover those values in your authorized lab session; do not treat the example placeholders below as real challenge data.

## Challenge information

| Item | Value |
| --- | --- |
| Challenge | SQ1 – The Unwinnable Game |
| Category | Web / cryptography |
| Target | `<TARGET_URL_FROM_YOUR_LAB>` |
| Outcome | Access the challenge vault using the request flow observed in the application |

## Overview

The intended investigation is to enumerate the web application, inspect its JavaScript for the game and request logic, identify the exposed HMAC key and exact signing input, then reproduce the client’s HMAC-SHA256 operation. Automating candidate inputs can help when the application’s rules make a request difficult to submit manually. Use the vault response as evidence of access; this repository does not assert or reproduce a flag.

## 1. Web enumeration

Set the target to the URL supplied by the TryHackMe room. Keep the trailing slash consistent when testing relative paths.

```bash
export TARGET='https://<TARGET_URL_FROM_YOUR_LAB>'
curl -i "$TARGET/"
```

Review the response headers, page source, linked scripts, forms, and client-side routes. Enumerate likely content only against the room target, at a conservative rate:

```bash
ffuf -u "$TARGET/FUZZ" \
  -w /path/to/your/wordlist.txt \
  -fc 404
```

The wordlist path and discovered paths are environment-specific. Record actual status codes and paths from your session rather than assuming a result. Browser developer tools (Network and Sources panels) can also reveal scripts, API calls, request parameters, and responses as you interact with the game.

## 2. Analyze the JavaScript

Download or open the JavaScript files referenced by the page. Search for request handling, signing functions, game-state checks, vault references, and cryptographic APIs:

```bash
curl -s "$TARGET/<SCRIPT_PATH_DISCOVERED_IN_THE_PAGE>" -o /tmp/sq1-app.js
grep -nEi 'hmac|sha-?256|crypto|vault|fetch|XMLHttpRequest|token|sign' /tmp/sq1-app.js
```

Pretty-print minified code in browser developer tools if needed. Trace the complete request construction, and note:

1. Which value or values are signed and their exact byte/string representation.
2. The encoding of the HMAC key and message (for example UTF-8).
3. The digest encoding (commonly lowercase hexadecimal, but verify it).
4. The HTTP method, endpoint, headers, body, and any required session state.
5. Which game rule or input determines a successful request.

Do not assume that a field named `token` is the signed message, or that a JSON object is signed in serialized form. Whitespace, field order, delimiters, timestamps, and encoding can all change the resulting digest.

## 3. Understand the exposed HMAC secret

HMAC is a keyed message authentication code. For SHA-256, the digest is calculated using a secret key and a message:

```text
HMAC-SHA256(key, message) -> digest
```

If the application JavaScript contains the key, every user can retrieve it. A client-side HMAC can demonstrate request construction, but it cannot prove authorization: an attacker can inspect the key and generate valid digests independently. The security issue is not a weakness in HMAC-SHA256 itself; it is placing a server-trusted secret in code delivered to an untrusted client.

Confirm the exact key literal and signing input from the challenge source. Do not copy real secrets into this walkthrough or commit challenge session data.

## 4. Reproduce HMAC-SHA256 in Python

This minimal example computes the digest for an observed key and message. Supply values copied from your authorized lab source analysis; the placeholders are intentionally non-functional.

```python
import hashlib
import hmac

key = b"<KEY_DISCOVERED_IN_CHALLENGE_JAVASCRIPT>"
message = b"<EXACT_MESSAGE_OR_BYTES_SIGNED_BY_THE_CLIENT>"

signature = hmac.new(key, message, hashlib.sha256).hexdigest()
print(signature)
```

The bytes passed as `message` must match the client’s signing input exactly. If the JavaScript first serializes an object, reproduce that serialization precisely before computing the digest. Compare the Python digest with a request observed in the browser before attempting automation.

### Automate candidate inputs

Once you understand the challenge’s input rule and the exact signing format, this standard-library example signs a list of candidate messages and prints request bodies. Set the field names and serialization to match the JavaScript request you observed; they are intentionally placeholders here.

```python
import hashlib
import hmac
import json
import os

key = os.environ["SQ1_HMAC_KEY"].encode("utf-8")
candidates = ["<CANDIDATE_DERIVED_FROM_THE_GAME_RULES>"]
payload_field = "<OBSERVED_SIGNED_VALUE_FIELD>"
signature_field = "<OBSERVED_SIGNATURE_FIELD>"

for candidate in candidates:
    message = candidate.encode("utf-8")  # Replace if the client signs different bytes.
    signature = hmac.new(key, message, hashlib.sha256).hexdigest()
    body = {
        payload_field: candidate,
        signature_field: signature,
    }
    print(json.dumps(body, separators=(",", ":")))
```

This prints candidate bodies; it does not send requests because the correct endpoint, HTTP method, headers, and request schema must come from the challenge JavaScript or observed browser traffic. If you adapt it to make requests, stay within the room target and avoid high-volume guessing. Avoid putting the secret directly in source control or shell history; `SQ1_HMAC_KEY` is shown only to keep it out of the script.

## 5. Access the vault

Use the successful candidate and request format with the application’s observed endpoint. Prefer submitting through the game UI or replaying the exact request shape with a local client. For example, once you have verified the endpoint and fields, a request can be sent with:

```bash
curl -i -X <OBSERVED_METHOD> "$TARGET/<OBSERVED_VAULT_ENDPOINT>" \
  -H 'Content-Type: application/json' \
  --data '<REQUEST_BODY_GENERATED_FROM_THE_OBSERVED_SCHEMA>'
```

Replace every angle-bracket placeholder with the values and format observed in the lab. A successful HTTP response is not guaranteed merely by generating a digest: the server may also require a session, additional fields, or a game-state condition. Record only the response and vault evidence you actually observe. Do not include flags, screenshots, or claimed results unless captured from your own authorized run.

## Vulnerability and mitigations

| Finding | Why it matters | Mitigation |
| --- | --- | --- |
| HMAC key embedded in client-side JavaScript | Anyone who can load the application can retrieve the key and create matching MACs. | Keep signing keys on the server. Never use a browser-delivered secret as an authorization boundary. |
| Client-side game checks or request construction trusted by the server | Users can alter JavaScript or craft requests without using the UI. | Validate state transitions, permissions, and game rules on the server for every request. |
| Secret lifecycle is not isolated from the client | A published key cannot remain confidential. | Rotate exposed keys, store secrets in server-side secret management, and scope keys to the minimum required purpose. |
| Weak request validation or replay controls (if confirmed) | Reused or malformed signed requests may be accepted. | Validate canonical message formats, bind authorization to a user/session and intended action, enforce expiry or nonce checks where appropriate, and rate-limit sensitive endpoints. |

HMAC remains useful for message integrity when the key is protected and both sides have a legitimate need to share it. It does not encrypt the message, and a valid MAC alone does not establish that a client is authorized.

## Tools

- Browser developer tools — inspect page source, JavaScript, requests, and responses.
- `curl` — inspect HTTP responses and replay a verified request.
- `ffuf` — discover web paths in the authorized lab.
- Python 3 standard library (`hmac`, `hashlib`, `json`) — reproduce HMAC-SHA256 and automate candidate signing.

## Key learnings

- Enumerate the application and follow its actual references rather than guessing endpoints.
- Read the client code to determine the exact signed bytes and HTTP request schema.
- A client-side secret is public, even if it is obfuscated or bundled.
- Reproducing a MAC requires the correct key, message bytes, digest, and output encoding.
- Server-side authorization and validation must not rely on client-side game logic.

## Evidence

Place screenshots captured during your own authorized session in [`screenshots/`](screenshots/). No screenshots are included because none were provided or captured for this walkthrough.

## Disclaimer

All testing described here is limited to authorized TryHackMe lab environments. Do not apply these techniques to systems without explicit permission.
