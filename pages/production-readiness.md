# Production readiness

When building any new service, I want the production kit out of the box, not something I need to bolt on through postmortem later.

I think this is the safest way to start any new service. The operational behavior is already there because, we know the goal isn't to remain in any lower environment forever.

So that's where crocket comes in:

## What's in the box today

This is in the latest stable release.

**A public security process.** Report vulnerabilities through [GitHub Security Advisories](https://github.com/sean3z/crocket/security/advisories/new), not a public issue. [SECURITY.md](https://github.com/sean3z/crocket/blob/main/SECURITY.md) sets targets: acknowledge a report within 3 business days, say whether we can confirm it within 10, and ship a fix or a mitigation within 90 days of confirming an issue we accept. Security fixes ship on the latest [stable release](https://github.com/sean3z/crocket/blob/main/SECURITY.md#supported-versions) only. Older tags aren't maintained.

**Signed images, SBOMs, and provenance.** Every `ghcr.io/sean3z/crocket-hello` image the [release workflow](https://github.com/sean3z/crocket/blob/main/.github/workflows/release.yml) pushes is signed with keyless Sigstore (cosign). The same job attests CycloneDX and SPDX SBOMs, plus build provenance you can check with `gh attestation verify`. Stable and experimental tags attach the SBOM files to the [GitHub Release](https://github.com/sean3z/crocket/releases). The verify commands are in [SECURITY.md](https://github.com/sean3z/crocket/blob/main/SECURITY.md#signed-images-and-sboms).

That bill of materials covers the hello image's packages, not the headers your application compiles, and not h2o, which is compiled into crocket and pinned in [`cmake/h2o.cmake`](https://github.com/sean3z/crocket/blob/main/cmake/h2o.cmake).

**Fuzzing.** The parsers that read untrusted bytes — JSON, query strings, routes, requests, HTTP/2, protobuf, and JWT when auth is built — have fuzz targets. Pull-request CI runs each corpus plus two seconds of mutations. A daily AddressSanitizer job runs each target for 45 seconds and keeps crash inputs. See [Fuzzing](https://github.com/sean3z/crocket/blob/main/README.md#fuzzing) and [`.github/workflows/fuzz.yml`](https://github.com/sean3z/crocket/blob/main/.github/workflows/fuzz.yml).

**Graceful drain and health checks.** Every app gets `GET /healthz` (liveness) and `GET /readyz` (readiness, including managed `ready()` checks and the database pool). On SIGINT or SIGTERM, `/readyz` turns 503, crocket stops accepting, and in-flight requests drain for up to `timeouts.drain` (10 seconds by default). Then `on_shutdown` runs and managed state is destroyed. The [deploying](/guide/v0.5/deploying/) guide covers the Kubernetes probes.

**Prometheus metrics and a saturation signal.** Attach the `Metrics` fairing and you get Prometheus text at `GET /metrics`, labeled by route template. `crocket_saturation` is a 0..1 gauge for HPA or KEDA. It asks whether another pod would help, and it drops when a dependency is saturated, so a slow database doesn't look like a reason to add pods. See [Metrics](https://github.com/sean3z/crocket/blob/main/README.md#metrics) and the [scaling](/guide/v0.5/scaling/) guide.

**TLS certificate reload.** With TLS on, crocket reloads the certificate and key on SIGHUP, and when either file changes and then stays the same for a second, the way cert-manager replaces them. New connections get the new certificate; open ones keep theirs. A certificate that doesn't load, or doesn't match its key, is logged and the previous one stays in use. See [Configuration](https://github.com/sean3z/crocket/blob/main/README.md#configuration) and [deploying](/guide/v0.5/deploying/).

**Authentication and an outbound client.** `crocket::auth` is opt-in JWT and OpenID Connect, with typed claims and simple role checks. `crocket::client` is an opt-in HTTP client with retries, timeouts, and circuit breakers. Neither is pulled in unless you link it. See [Authentication](https://github.com/sean3z/crocket/blob/main/README.md#authentication) and [Outbound HTTP](https://github.com/sean3z/crocket/blob/main/README.md#outbound-http-crocketclient).

What's left and what comes after is tracked in the [1.0 roadmap](https://github.com/sean3z/crocket/issues/37).

## Reporting a vulnerability

Please report it privately through [GitHub Security Advisories](https://github.com/sean3z/crocket/security/advisories/new). There's no separate security email. Include the crocket version or commit, how to reproduce it, and the impact you see.

Don't open a public issue for a vulnerability that isn't fixed yet, and don't put a crashing input in a public place. The full policy is in [SECURITY.md](https://github.com/sean3z/crocket/blob/main/SECURITY.md).

If something on this page is wrong, [open an issue](https://github.com/sean3z/crocket/issues) or comment on [the roadmap](https://github.com/sean3z/crocket/issues/37).
