# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Document local workspace installation because Core and Realtime are not available on public PyPI.
- Add bounded Server-Sent Events framing and a pull-driven response over Orbit Core's native ASGI
  streaming contract, with cleanup of the upstream iterator on completion, failure, cancellation,
  and disconnect.
- Leave authentication, authorization, replay storage, fanout, heartbeats, and connection limits to
  applications and deployments; the package does not provide a WebSocket or pub/sub backend.
