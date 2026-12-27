# Security model — dual-signed bandwidth attestation

Server and client independently report per-session byte counts to the central hub.
The hub credits `min(server, client)`, so one-sided inflation is self-defeating:
whichever party lied wins the lower number for both.

## The economic premise

The server wants to inflate reported bytes (to earn more). The client wants to
deflate reported bytes (to pay less). `min()` breaks both. What breaks `min()` is
collusion — both parties agreeing to a lie. No cryptographic mechanism observable
by the hub can distinguish "both parties honestly report X" from "both parties
agree to lie about X". That limit is fundamental and is why the rest of the design
is external evidence, not cryptography.

## What is achievable

1. **One-sided falsification is trivially detected.** `min(client, server)` bounds
   the credit. Whichever party lied gets the lower number.
2. **Collusion is detectable probabilistically** through external evidence
   (synthetic sampling, cohort analysis, relay byte counts).
3. **The client's report cannot be silently dropped by the server.** Delivery is
   TLS-protected and cert-pinned through the tunnel; the server's reward is
   conditional on the hub receiving it.

## Transport security — strict post-quantum hybrid TLS

The proxy network requires TLS 1.3 with post-quantum hybrid key
exchange. The required group is `X25519MLKEM768`, combining
classical X25519 elliptic-curve key exchange with ML-KEM-768
post-quantum key establishment.

This policy applies across the supported client, server, and relay
communication paths. It is not limited to the public-facing HTTPS
endpoint.

### Mandatory negotiation policy

| Property | Requirement |
|---|---|
| TLS version | TLS 1.3 only |
| Key exchange | `X25519MLKEM768` required |
| Classical-only key exchange | rejected |
| TLS 1.2 | rejected |
| Unsupported peer | connection fails |
| Downgrade fallback | prohibited |

A connection must not silently fall back to classical-only key
exchange or TLS 1.2 when hybrid negotiation is unavailable.
Failure to negotiate the required parameters is a connection
failure.

### Security properties and boundaries

- **Hybrid key establishment:** combines X25519 and ML-KEM-768
  in the TLS key exchange.
- **Classical compatibility fallback:** intentionally unavailable.
- **Authentication:** the existing HMAC and certificate-pinning
  mechanisms remain separate from key exchange.
- **Application data protection:** existing TLS or
  ChaCha20-Poly1305 protection remains responsible for
  confidentiality and integrity after key establishment.

The HMAC modes do not themselves provide post-quantum key exchange.
Likewise, using ChaCha20-Poly1305 for tunnel frames does not by
itself make the tunnel post-quantum secure. The key-establishment
path must use the required hybrid exchange.

### Operational consequence

All participating clients, servers, and relays must support the
required TLS 1.3 hybrid group. Older peers and peers without
`X25519MLKEM768` support are incompatible by design.

This is a strict security requirement, not a preference order.
There is no classical-only fallback and no TLS 1.2 compatibility
path.

### Consequence: the attestation is itself a tunnel

A client that has just finished a data session `S_data` must POST its
`ClientAttestation` to `hub.example.com:443` *through the VPN*. That POST travels
over a **second** tunnel `S_carrier` — a normal SOCKS5 CONNECT to the hub's API
host, opened by the same client immediately after `S_data` closes. The server
therefore sees **two** sessions per attested data session:

| Session  | Direction of useful work                         | Attested by client? |
|----------|--------------------------------------------------|---------------------|
| `S_data` | actual user traffic                              | yes — `A(S_data)`   |
| `S_carrier` | opaque TLS to `hub.example.com:443`, delivering `A(S_data)` | **never** |

From the server's point of view, `S_carrier` is indistinguishable from any other
short-lived data session. It cannot know which of its sessions are carriers, and
the design *requires* that it cannot — otherwise the hub's control plane would
leak into the untrusted server.

The hub, by contrast, learns about carriers from `A(S_data)`. See
[Carrier sessions](#carrier-sessions-attestation-delivery-tunnels).

## Three signed artifacts per session

| Artifact | Signed by | Sent to | Transport |
|---|---|---|---|
| `SessionOpen` | server (Iroh `EndpointId`) | hub | `proxy/svc/0`, before `Welcome` |
| `ServerReport` | server (Iroh `EndpointId`) | hub | `proxy/svc/0`, at relay teardown |
| `ClientAttestation` | client (`derive_client(M, addr)`) | hub | HTTPS through the tunnel |

The hub credits a **data session** when it holds all three for the same
`session_id`.

`ClientAttestation` additionally carries `carried_via: Option<SessionId>`. When a
client delivered this attestation through a tunnel (the normal case — the hub's
API is reached via `CONNECT` through the client's own SOCKS5 listener), it sets
`carried_via = Some(S_carrier)` to name the tunnel that delivered it. `None` is
reserved for hub-side / test attestations that bypass the VPN. See
[Carrier sessions](#carrier-sessions-attestation-delivery-tunnels).

## Carrier sessions (attestation delivery tunnels)

A *carrier* is a session whose purpose was to deliver a `ClientAttestation` for
some other session. It is opened by the client, paid for by the client, and
relayed by the server exactly like any other data session. Its distinguishing
feature is that **no client attestation for the carrier itself will ever arrive**
— the client's attention has already moved on to the next session.

### Why the hub cannot infer carriers from `ServerReport`

For a short window, all of these look identical to the server:

| Traffic | Typical bytes | Typical duration | Is a carrier? |
|---|---|---|---|
| Small user fetch | 2–10 KiB | 0.3–1 s | no |
| Health probe | ~800 B | ~0.3 s | no |
| Attestation delivery tunnel | 2–4 KiB | 0.3–1 s | **yes** |

`ServerReport` has no field that distinguishes them. The only party that knows
is the client.

### Hub-side handling

The hub learns carrier status **only** from the signed `ClientAttestation`,
never from the server. The handling is designed so that mis-declaring a carrier
cannot inflate credit:

1. On `record_client_attestation(A(S_data))`, if `A.carried_via = Some(S_carrier)`,
   the hub marks `S_carrier.carrier_for = Some(S_data)` under its own lock. This
   flag is **hub-internal**; it is never sent to the server.
2. `S_carrier` is settled by `settle_carrier`, which:
   - caps credited bytes at **64 KiB per direction** — an attestation is a few
     KiB of TLS, not a gigabyte of user data;
   - rejects carrier claims from sessions older than **30 s** (a carrier is
     milliseconds-long; age is the anti-retroactivity check);
   - rejects carrier claims whose server-reported size already exceeds the
     cap (the server cannot inflate a session and then have the client
     retroactively declare it a carrier);
   - still clamps against the escrow ceiling, so no path exceeds the
     client-approved reservation.
3. If `S_carrier`'s `ServerReport` arrives *before* the client attestation
   (rare but possible when the carrier closes faster than the POST completes),
   the hub leaves it pending until the attestation marks it. If the attestation
   never arrives, `S_carrier` falls into the standard orphan-GC window and is
   refunded; no credit is issued.

### What the server earns on a carrier

The server **does** earn on carriers — the hub pays for the relay bandwidth,
capped at 64 KiB. That is intentional: the server has no other way to be
compensated for relaying control-plane traffic, and a server that dropped
carrier tunnels would break attestation delivery (see the tunnel-only
constraint above). The cap ensures the reward reflects the actual payload.

### What this does not defend against

A client that opens a **large** data session and then falsely declares it a
carrier of some other session pays ~64 KiB of credit instead of the full bytes.
Mitigations:

- **Age check** (30 s) — a genuine carrier is short-lived.
- **Size check** — the carrier cannot already have a >64 KiB server report
  when marked.
- **Post-hoc audit** — every `settle_carrier` where the server report exceeded
  the cap is logged with `carrier session exceeded cap`. Correlate with client
  address to detect repeat offenders.
- **Server-side loss** — the colluding server that relays the falsely-declared
  carrier session earns the cap, not the true bytes, so the server has no
  incentive to participate unless it is also the target of the credit.

This is a lower-stakes analogue of the general "collusion" limit: a single
client can under-pay its own server, but cannot divert credit to a different
server, and the hub can detect the pattern from logs. It is cheaper to attack
than the `min(server, client)` premise because it needs only one party — so the
caps are sized to make the payoff negligible (a few thousand smartoshi, less
than the audit-log noise floor).

## Why the tunnel-only transport does not weaken the design

The server physically handles the client's TCP connection to the hub — it does the
`CONNECT`. It can attempt:

| Attack | Why it fails |
|---|---|
| MITM the TLS to read or modify the attestation | Client pins the hub's cert; handshake fails. |
| Redirect `CONNECT` to its own HTTPS server | Same — cert mismatch. |
| Serve a cached `200 OK` from a prior attestation | The client's HMAC covers the new `nonce` and `at`. A replayed reply has the wrong nonce; the client detects and retries. |
| Spoof a `carried_via` claim on a large session to shrink its cost | The hub caps carrier credit at 64 KiB, rejects claims older than 30 s, and rejects claims against already-large sessions. The attempt is logged; at 64 KiB the reward recovered from the attack is negligible next to the audit trail it leaves. |
| Drop the `CONNECT` entirely | Client sees failure. `ServerReport` files without a matching attestation. Hub credits zero. The server's only way to be paid is to forward. |

Dropping the client's `CONNECT` is economically self-defeating. That is the
enforcement mechanism the tunnel-only constraint requires.

## Economic equilibrium

| Client reports | Server reports | Hub credits | Outcome |
|---|---|---|---|
| Truth | Truth | Truth | Both paid fairly |
| Truth | Inflated | Client's lower | Server over-reported, no gain; flag raised |
| Inflated | Truth | Server's lower | Client over-paid, no gain; flag raised |
| Under-reported | Under-reported | Lower figure | Server earns less than actual; self-defeating |
| Inflated | Inflated (collusion) | Inflated | **Undetectable from reports alone** → sampling, cohort, relay |

The first four rows are the equilibrium: **honesty is a dominant strategy** for
both parties when collusion is excluded. The fifth row is what external evidence
is for.

## Tokenomics (server-side rewards for data transmission)

> "Smartoshi" — the base unit of measurement. STH — the coin ticker.

Price per data upload (sending): 0.00000001 STH
Price per data download (receiving): 0.00000001 STH

1 byte of data sent = upload price
1 byte of data received = download price

Hub commission (deducted from the total server reward): 60%

Commission is *not* minted to anyone — it is the gap between `credited_units`
(moved out of escrow by `settle_reserved`) and `server_reward_units` (minted
into the server's wallet). The commission is therefore deflationary: `credited − reward` STH cease to exist on every settled session.

## Credit formula

```
credited = min(server, client) × path_discount × cohort_factor
```

- `path_discount` = 0.2 for sessions established via a relay, and 1.0 for direct sessions. This coefficient reflects the fact that a direct connection offers lower latency, whereas using a relay—as a fallback option—is less desirable.
- `cohort_factor` = `min(1, cohort_p99_throughput × duration × 2 / credited)`,
  catching impossibly-high claims against peer servers.

## External evidence for collusion

None of these can cryptographically prove collusion, but each raises the cost:

1. **Synthetic clients** (hub → server). The hub provisions a fresh
   `derive_client(M, addr_hub_test_n)` and drives known bytes through the server.
   The server reports the session without knowing it was hub-originated. The hub
   compares.
2. **Cohort comparison.** Servers grouped by `(link_class, region)`. A server whose
   median per-session bytes exceed the cohort's p99 by 3× is capped.

## What no design can prevent

- **Hub compromise.** The hub holds `M`, signs `SessionOpen`, controls sampling,
  and controls the ledger. There is no external authority to appeal to.
- **Client, server, and relay collusion.** Requires all three parties aligned
  against the hub. The relay is hub-controlled, so this implies hub compromise.
- **A server that behaves honestly during hub sampling and inflates only for
  colluding clients**, with volume kept below cohort thresholds. Detectable
  eventually via drift analysis but not preventable.

These are properties of the trust model, not of the implementation. Documenting
them prevents the illusion that the hub is *proving* bandwidth rather than
*bounding* it.

## References

- [README.md](README.md) — server features and configuration
- [SERVER.modes.md](SERVER.modes.md) — authentication modes and trust assumptions
