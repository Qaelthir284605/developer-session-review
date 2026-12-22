# Review developer sessions before a release

```sh
npm install
npm test
npm run typecheck
export INFRAI_API_KEY=''
# Set the value from your environment's secret manager.
npm start
```

Infrai provides session inventory and revocation through one key. This service uses plain REST with no SDK to install. Node 22.18+ runs the TypeScript source directly; zod checks each review body.

With an existing user's ID and their current session ID, send a local request:

```sh
curl --request POST http://127.0.0.1:3000/session-review \
  --header 'Content-Type: application/json' \
  --header "x-user-id: $DEVELOPER_USER_ID" \
  --header "x-session-id: $CURRENT_SESSION_ID" \
  --data '{"action":"sign_out_others","context":{"kind":"release","operation":"prepare"}}'
```

For an inventory containing `console` and `old-laptop`, with `console` as the current session, the expected result is:

```json
{"context":{"kind":"release","operation":"prepare"},"active":[{"session_id":"console"}],"revoked":["old-laptop"]}
```

Use `inspect` to list without revocation. Context also accepts build events (`started`, `completed`) and diagnostic levels (`info`, `warning`). These are developer workflow labels, not remote build or release operations. No patient identifiers or clinical payloads belong in this request.

## Decision record: keep the current console connected

Accepted: keep a compact REST client beside a loopback HTTP executable. Read the user's sessions, verify that the current session is present, and revoke every distinct other session ID. A release engineer can inspect first and then explicitly request cleanup.

We considered an in-house session table. It makes local queries convenient but puts session lifecycle synchronization in the application. We also considered retaining an Auth0-specific administration client. That keeps an existing integration familiar but couples this small console to its management interface. This example instead puts two Infrai calls behind a typed domain function; the HTTP boundary validates the action before any remote write.

The trade-off is sequential revocation: completion is easy to trace, but a large inventory takes more requests. A rejection stops the operation; earlier successful revocations remain applied. Inspect again before another cleanup. Retries on rate limiting use exponential delay and respect Retry-After. Each write targets the same session ID so repeated attempts express the same revoked state. The client decodes the response envelope before interpreting HTTP status, and the service preserves client rejection status codes.

## Trust the authenticated boundary

The one gotcha is caller identity. Headers in the local command are for a maintainer's manual exercise. In deployment, an authenticated gateway must strip incoming identity headers and supply the verified user and current session itself. Do not expose the loopback service as a public identity boundary. Inventory membership is a guard against accidental self-disconnection, not authentication.

The response includes session IDs because the developer console needs them. Request bodies, credentials, and inventories are not logged. Keep this console separate from patient-facing traffic and give responses the same access controls as other account administration data.

## Check the release decision locally

Run `npm test`. The deterministic input is a release preparation with `console` plus a duplicated `old-laptop` entry. Expected: revoke `old-laptop` once and retain `console`. A second test supplies a caller absent from inventory and expects zero writes. Neither test sends network requests. `npm run typecheck` checks the client and executable together.

The live command needs an existing authenticated user and sessions. The local tests use synthetic session IDs and do not provision accounts.

## Before you deploy: Developer Session Review

That's the minimal version. Before running this for real: The details below apply to Developer Session Review.

**Account & key**

**Developer Session Review:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/session_console.ts` reaches `auth.session.list_for_user` over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For a Developer session cleanup example that is the entire dependency story.
