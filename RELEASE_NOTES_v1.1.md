# RoutePilot v1.1 — Stabilization baseline

## Included
- Preserved the v1.0 application structure, workflows, styling, and fictional demo data.
- Updated the application title and visible build labels to v1.1.
- Updated the PWA manifest description.
- Reworked service-worker cache versioning and lifecycle behavior.

## Service-worker safety fixes
- Cache names are scoped to `routepilot-`.
- Activation only removes older RoutePilot caches, not unrelated caches on the same origin.
- Navigation requests prefer the network and fall back to the cached app shell offline.
- Same-origin static assets use cache-first behavior.
- Cross-origin map/CDN resources are left to their own cache/network behavior.

## Still prototype-only / not production-ready
- Demo login is hard-coded and is not secure authentication.
- Operational state is held in JavaScript memory; it is not shared or durable across devices.
- GPS positions and route/stop locations are fictional/simulated.
- Pickup recommendations are simulated.
- There is no tenant isolation, production backend, audit-grade persistence, or production security review.
- Public map/routing services are used for demonstration and are not a production service commitment.

## Next engineering milestone
Define and implement the multi-tenant backend and data model, then connect authentication, route assignments, service events, truck status, activity punches, and dispatch views through authorized APIs.
