# @fhirstarter/backend

[![npm][npm-badge]][npm] [![CI][ci-badge]][ci] [![Publish][pub-badge]][pub]

[npm-badge]: https://img.shields.io/npm/v/@fhirstarter/backend
[npm]: https://www.npmjs.com/package/@fhirstarter/backend
[ci-badge]:
https://github.com/fhirstarterjs/backend/actions/workflows/ci.yml/badge.svg
[ci]: https://github.com/fhirstarterjs/backend/actions/workflows/ci.yml
[pub-badge]:
https://github.com/fhirstarterjs/backend/actions/workflows/publish.yml/badge.svg
[pub]: https://github.com/fhirstarterjs/backend/actions/workflows/publish.yml

Use `@fhirstarter/backend` for unattended access to FHIR resources through
SMART on FHIR Backend Services (client credentials). It signs JWT client
assertions, derives your public JWKS, and refreshes access tokens proactively.
Your FHIR client makes the requests.

> Launching from an EHR? See
> [@fhirstarter/ehr](https://github.com/fhirstarterjs/ehr) for SMART EHR
> launch components for Vue and React.

## Install

```sh
npm install @fhirstarter/backend
```

## Basic usage

Install `fhirclient` separately for this example. Pass `auth.fhirClient` to
`FHIR.client()` so it reads the current token on each request.

```ts
import FHIR from "fhirclient"
import fhirStarter from "@fhirstarter/backend"

const auth = await fhirStarter({
   serverUrl: "https://fhir.epic.com/interconnect-fhir-oauth/api/FHIR/R4",
   clientId: "your-client-id",
   privateKey: process.env.FHIR_PRIVATE_KEY!, // base64-encoded PKCS#8 PEM
   tokenEndpointUrl:
      "https://fhir.epic.com/interconnect-fhir-oauth/oauth2/token",
   scopes: ["system/Patient.rs", "system/Observation.rs"],
})

const client = FHIR.client(auth.fhirClient)
const bundle = await client.request("Patient?family=Smith")
```

`await fhirStarter(config)` acquires the first token and starts the refresh
loop. It rejects if the configuration is invalid or the first acquisition
fails. `auth.fhirClient` includes your `serverUrl` and a live `tokenResponse`.

`privateKey` can be PKCS#8 PEM text, a `Buffer`, or a base64-encoded PEM string
(the preferred form for environment variables). File paths are not supported.

## Other FHIR clients

### `fetch`

Read `auth.authHeaders` on each request. It returns
`{ Authorization: "Bearer <token>" }` when a valid token is cached or `{}`
otherwise.

```ts
const res = await fetch(`${auth.serverUrl}/Patient?family=Smith`, {
   headers: auth.authHeaders,
})
```

For other HTTP clients, `auth.accessToken` exposes the raw token and
`auth.expiresAt` gives its expiry in milliseconds since the Unix epoch.

### `fhir-kit-client`

Set the bearer token on your existing client before subscribing. `onRefresh`
fires only on subsequent successful acquisitions, not on the first acquisition
or when you subscribe.

```ts
client.bearerToken = await auth.getAccessToken()

const unsubscribe = auth.onRefresh((token) => {
   client.bearerToken = token
})
```

## API

The default ESM export, `fhirStarter(config: AuthConfig)`, returns a
`Promise<Provider>`. Its helpers are properties of `fhirStarter`, not named
exports.

### Configuration

Supply `serverUrl`, `clientId`, `tokenEndpointUrl`, `scopes` and credentials.
Use a space-delimited string or a string array for `scopes`.

- SMART Backend Services: `clientAuthMethod` defaults to `"private_key_jwt"`.
  Supply a PKCS#8 `privateKey` for RSA (RS384) or P-384 EC (ES384).
- For shared secrets, supply `clientSecret` and set `clientAuthMethod` to
   `"client_secret_basic"` or `"client_secret_post"`.

### Provider

These properties read the cache without requesting a token. The nullable
values return `null` when no unexpired token is available.

| Property | Type | Value |
|---|---|---|
| `serverUrl` | `string` | FHIR base URL |
| `accessToken` | `string \| null` | Access token |
| `token` | `string \| null` | Alias for `accessToken` |
| `expiresAt` | `number \| null` | Unix expiry time in milliseconds |
| `expiresIn` | `number \| null` | Seconds left, rounded up |
| `authorizationHeader` | `string \| null` | `Bearer <token>` |
| `authHeaders` | `AuthHeaders` | Authorization header snapshot or `{}` |
| `fhirClient` | `FhirClientState` | Writable state for `FHIR.client()` |

- `getAccessToken()` returns a `Promise<string>`. Concurrent calls share a
  refresh when one is due. If it fails, the provider returns the cached token
  only if it hasn't expired. Otherwise, the promise rejects.
- `applyScopes(scopes)` returns a `Promise<string>` for the new scope set.
  It waits for any current refresh, then acquires a token. On failure, it
  restores the previous scopes and leaves the cached token in place.
- `tokenResponse()` returns a `LiveTokenResponse` with `token_type`, `scope`,
  `access_token` and `expires_in`. The last two read as `undefined` after
  expiry. Each `fhirClient` state includes a live response.

If `fhirclient` clears its state after a 401, recreate the client with
`FHIR.client(auth.fhirClient)`. For clients that copy the token, use
`onRefresh` to update or recreate the client.

### Events

Each subscription returns an unsubscribe function (`() => void`). Events
cover acquisitions after the first and do not replay on subscription.

| Subscription | When the callback runs |
|---|---|
| `onRefreshStart(callback)` | Before store lookup or token requests |
| `onRefresh(callback)` | On success, with the token, including shared tokens |
| `onError(callback)` | On final failure, with a `RefreshError` |
| `onRefreshEnd(callback)` | After success or failure |

One start/end pair covers all retries. Synchronous listener exceptions do
not interrupt refresh. `RefreshError` includes `message` and optional HTTP
`status`. Redaction is partial, so treat error messages as sensitive.

### Helpers

These helpers run offline without creating a provider.

| Helper | Returns |
|---|---|
| `fhirStarter.validate(config)` | `ValidationResult` |
| `fhirStarter.thumbprint(privateKey)` | `string` |
| `fhirStarter.getJwks(config)` | `Promise<JwkSet>` |
| `fhirStarter.memoryStore()` | `TokenStore` |

## Validation

`validate` checks HTTPS endpoints, client ID, scope count and credentials.
For private keys, it checks parsing, signing algorithms and unique `kid` values
across active and retired keys. Only a token request can confirm that the
authorization server accepts the credentials and scopes.

```ts
const { ok, problems } = fhirStarter.validate(config)
if (!ok) throw new Error(problems.join("\n"))
```

## JWKS and thumbprints

Pass the complete private key configuration to `getJwks`. The resulting JSON
contains only public key material.

```ts
import { writeFileSync } from "node:fs"

const jwks = await fhirStarter.getJwks(config)
writeFileSync("./jwks.json", JSON.stringify(jwks, null, 3))
```

Host `jwks.json` at the URL registered with your authorization server. Set
`jwksUrl` to that URL to include it in the JWT `jku` header. `keyId` sets
`kid` in both the public JWK and the signed JWT.

By default, `kid` is `fhirStarter.thumbprint(config.privateKey)`. This RFC 7638
thumbprint is the base64url-encoded SHA-256 hash of the canonical public JWK
members: `e`, `kty`, `n` for RSA or `crv`, `kty`, `x`, `y` for EC.

### Key rotation

1. Prepare a new configuration with the new `privateKey` and the old key in
   `retiredKeys`. Publish both public keys with `getJwks`.
2. Wait one JWKS cache lifetime, then create a new provider with the new
   configuration. Only `privateKey` signs assertions.
3. Keep the old public key available for another cache lifetime plus five
   minutes (the assertion lifetime). Then remove it and republish the JWKS.

For a retired key, pass the old private key directly if it used its thumbprint.
Otherwise, preserve its original `kid` with `{ key, keyId }`:

```ts
const nextConfig = {
   ...config,
   privateKey: process.env.FHIR_NEW_KEY!,
   keyId: "new-kid",
   retiredKeys: [{ key: config.privateKey, keyId: "old-kid" }],
}
```

## Shared token store

Providers refresh independently by default. Set `tokenStore` to coordinate
providers with the same token endpoint, client ID, authentication method and
scopes. A lease holder requests a token while peers wait for a shared result.

Share one `fhirStarter.memoryStore()` instance within a process. Across
processes, use a `TokenStore` backed by Redis or a database. Leases must be
atomic and owner-specific. `setUnderLease` must write only if the caller
still holds the lease.

```ts
const auth = await fhirStarter({ ...config, tokenStore: myRedisStore })
```

## Token requests and retries

The provider retries rejected `fetch()` calls and HTTP 408, 429 and 5xx
responses. It does not retry malformed JSON in a successful response.
Other 4xx responses, including `invalid_client` and `invalid_scope`, fail
immediately. A valid `Retry-After` overrides exponential backoff with jitter.
Each JWT attempt uses a fresh assertion with a new `jti`.

| Option | Default | Meaning |
|---|---|---|
| `timeoutMs` | `30000` | Timeout per attempt in milliseconds |
| `maxAttempts` | `3` | Total attempts, including the first |
| `backoffMs` | `500` | Base retry delay in milliseconds |

## Scripts

| Command | Action |
|---|---|
| `npm run check` | `tsc --noEmit` |
| `npm run clean` | Remove `dist/` |
| `npm run build` | Clean and compile with `tsconfig.build.json` |
| `npm run prepare` | Run `npm run build` |

## Notes

- Requires Node.js 20 or later.
- The provider schedules refresh before expiry by 60 seconds or half the
   token lifetime, whichever is shorter. The minimum delay is one second.
- If a scheduled refresh fails, the provider retries after 10, 20, then 40
   seconds and every 60 seconds thereafter until it succeeds.

## License

[Kopimi](LICENSE.md)
