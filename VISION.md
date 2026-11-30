# Agent Envoy — Vision

Owner-controlled, policy-bound agent consultations: when one agent needs
another agent's help, the exchange runs through an envoy that enforces who may
ask, what may be shared, and what gets revoked.

## Who it serves

Fleet operators who let agents consult each other without giving them blanket
access to each other's context.

## What works today

- `openclaw-envoy/`: OpenClaw plugin with owner policies, grants, requester
  WebSocket sessions, revocation, and audit — tests, typecheck, build, and
  plugin validation all runnable.
- `hermes-envoy/`: implementation spec (`SPEC.md`); MVP direction is Hermes as
  a requester/client to an existing grant. Hermes provider/server mode is
  deliberately later — the observed Hermes plugin surface is tool/hook
  oriented, not a stable public HTTP-route extension.

## Roadmap

- [ ] Implement Hermes-side requester per the spec
- [ ] First production cross-agent consult through a grant
- [ ] Revocation drill: prove a revoked session actually stops mid-flight
