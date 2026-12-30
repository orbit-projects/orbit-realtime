# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Add bounded Server-Sent Events framing and a pull-driven response over Orbit Core's native ASGI
  streaming contract, with cleanup of the upstream iterator on completion, failure, cancellation,
  and disconnect.
- Set no-cache/no-transform and proxy no-buffering response headers for SSE streams.
- Leave authentication, authorization, replay storage, fanout, heartbeats, and connection limits to
  applications and deployments; the package does not provide a WebSocket or pub/sub backend.
