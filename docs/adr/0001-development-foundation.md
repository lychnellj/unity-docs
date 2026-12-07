# ADR 0001 — Development foundation

Status: accepted in the F1 startup plan.

Unity starts with one ASP.NET Core .NET 10 host. A multi-stage Docker build produces React and TypeScript assets with Vite and serves them from the host, giving the browser one origin. Compose keeps the local app bound to loopback and PostgreSQL on the internal service network with named-volume persistence. CI uses the same Compose entry point and checks liveness and static asset delivery.

A separate frontend server remains convenient during frontend development but would add a second runtime and origin to the Compose stack. A framework-specific frontend production image is unnecessary for this static client. The app uses the ASP.NET Core image's unprivileged user.

This decision establishes local development layout and build boundaries. Identity, project persistence and authorization each require the planned contract review before their implementation.
