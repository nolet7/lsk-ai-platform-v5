# client-apps

- **Plane:** A. Experience
- **Architecture box:** Client apps (chat, Slack, API; internal and customer)
- **JD sources:** No direct row in the JD table. Supports JD 3 (developer-facing APIs) by proving the SDK end to end.

## Purpose

Reference client applications that prove the platform works end to end, and show teams the right way to call it.

## Create here

- `chat/`: internal chat client using SSO and streaming responses.
- `slack/`: Slack bot that calls the gateway with the user's entitlements, not a shared key.
- `api-example/`: minimal backend that calls the gateway through the SDK.

## Rules

- Each client authenticates the end user through SSO. The gateway enforces entitlements per group.
- No client stores provider keys, or raw prompts beyond the session.

## Done when

Each client is a working reference a new team can copy, and each one passes the same contract tests as the SDK.
