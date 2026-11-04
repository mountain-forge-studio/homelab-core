# Homelab Backstage backend

The [entrypoint](src/index.ts) registers GitHub OAuth, catalog, scaffolder,
PostgreSQL search, permissions, notifications, signals, and user settings.
Guest authentication, Kubernetes, MCP actions, and local TechDocs are excluded.

All plugin databases use separate schemas in the dedicated PostgreSQL database.
Only explicitly enrolled catalog users can sign in. The allow-all permission
policy is appropriate only for trusted administrators.

See the [repository README](../../../../README.md) for deployment and local
configuration. The image is built with the app-root [Dockerfile](../../Dockerfile),
not a package-local Dockerfile.
