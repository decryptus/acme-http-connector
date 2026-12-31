# Roadmap

Keep the project small: connect ACME clients to existing HTTP APIs.

## 0.0.20 — maintenance and new project identity

Status: released and published on PyPI (tag `v0.0.20`).

- Preserve the `certbot-httpreq` package, plugin entry points, configuration path and environment variables.
- Fix cleanup settings, challenge URL state, typed configuration and build dependencies.
- Use explicit TLS verification and finite HTTP timeouts by default.
- Add regression tests and Certbot plugin discovery checks.
- Refresh documentation and copyright years.

## 0.0.21 adapter / 0.1.0 core — shared HTTP connector

Status: released and published on PyPI (tag `v0.0.21`).

- Extract request configuration and transport into `acme-http-connector`.
- Build and publish the core before the dependent `certbot-httpreq` adapter.
- Keep Certbot as a thin adapter with the existing public names.
- Define one small contract for challenge publication, cleanup and certificate deployment.

## 0.0.22 adapter / 0.1.1 core — package documentation

Status: released and published on PyPI (tag `v0.0.22`).

- Improve both PyPI descriptions and link to the full configuration reference.

## 0.0.23 adapter / 0.2.0 core — Certbot and Dehydrated

Status: released and published on PyPI (tag `v0.0.23`).

- Add a Dehydrated 0.7.2 HTTP-01 hook with single and chained challenge support.
- Verify real issuance, renewal, deployment and validation failure with both clients against Pebble.
- Use unittest with explicit collection checks and a Certbot-free core suite.
- Rebuild HTML documentation during publication and validate both PyPI descriptions.

## 0.0.24 adapter / 0.2.1 core — hardening

Status: released and published on PyPI (tag `v0.0.24`).

- Reject HTTP redirects in every connector phase; require the final API URL.

## 0.0.25 adapter / 0.2.2 core — Sonicprobe maintenance

Status: released and published on PyPI (tag `v0.0.25`).

- Require Sonicprobe 0.3.66 in both distributions.
- Require Certbot/ACME 5.x; validate 5.0 and the latest available 5.x.
- Preserve the independent core, plugin names and configuration.
- Published core 0.2.2 and adapter 0.0.25 on PyPI and GitHub (tag `v0.0.25`).
- Verified all four registry artifacts and a clean installation with Certbot/ACME 5.10.0,
  Sonicprobe 0.3.66, both plugin entry points and no broken package requirements.
- CI passed all 52 unit tests on the supported Certbot lanes, the 29-test standalone
  core suite, real Pebble client scenarios, distributions and strict documentation.
- This maintenance release does not deploy or renew any production certificate.

## Unreleased — `master`

Status: merged on `master`, not published (PyPI still serves core 0.2.2 and adapter 0.0.25).

- Require Sonicprobe 0.3.68 in the core (`packages/core/pyproject.toml`) and the
  adapter requirements (#48); published releases keep their documented 0.3.66 floor.

## Later — one integration at a time

- Evaluate acme.sh and Lego adapters against their actual extension interfaces.
- Add DNS-01 only if a concrete use case requires it.

The Certbot adapter and the core’s Dehydrated hook support HTTP-01. No new ACME protocol implementation, server,
dashboard or orchestration service is planned here.
