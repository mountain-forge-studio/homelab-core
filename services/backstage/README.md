# Homelab Backstage application

Generated with `@backstage/create-app@0.9.3` and configured for GitHub OAuth and
PostgreSQL. Kubernetes, guest authentication, and local TechDocs generation
are excluded. See the [repository README](../../README.md) for deployment,
environment variables, allowed catalog users, runner setup, and development.

The root [Dockerfile](Dockerfile) builds the frontend and backend in a Node 24
build stage, prunes development dependencies, and copies the production bundle
into a non-root runtime image. Build context is this directory.
