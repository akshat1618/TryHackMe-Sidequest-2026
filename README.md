# TryHackMe Sidequest 2026

Walkthroughs and learning notes for challenges from TryHackMe Sidequest 2026. Each challenge has its own directory containing its walkthrough and, where available, supporting evidence.

## Challenges

| Challenge | Focus | Walkthrough |
| --- | --- | --- |
| SQ1 – The Unwinnable Game | Web enumeration, JavaScript analysis, HMAC-SHA256, and vault access | [SQ1 walkthrough](challenges/SQ1-The-Unwinnable-Game/README.md) |

Challenge-specific values and outcomes are documented only when observed in an authorized lab. Replace marked placeholders with values discovered in your own session; no flags or screenshots are fabricated here.

## Tools and key learnings

Tools used in the SQ1 workflow include a web browser with developer tools, `curl`, a content-discovery tool such as `ffuf`, and Python 3. The walkthrough focuses on tracing client-side request construction, understanding keyed message authentication codes, and automating repeatable requests without exposing secrets.

Key learning areas include:

- Enumerating a web application and its static assets.
- Reading JavaScript to understand client-side validation and API request formats.
- Recognizing why a hard-coded HMAC key cannot be treated as a server-side secret.
- Reproducing an observed HMAC-SHA256 signing scheme and accessing a vault only through the authorized challenge.

## Disclaimer

All testing described in this repository is performed in authorized TryHackMe lab environments. Do not use these techniques against systems without explicit permission.
