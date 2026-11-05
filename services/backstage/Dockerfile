FROM node:24-trixie-slim AS build-tools

RUN apt-get update \
    && apt-get install -y --no-install-recommends python3 g++ make \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
RUN chown node:node /app
USER node

FROM build-tools AS build
COPY --chown=node:node .yarn ./.yarn
COPY --chown=node:node .yarnrc.yml package.json yarn.lock backstage.json ./
COPY --chown=node:node packages/app/package.json ./packages/app/package.json
COPY --chown=node:node packages/backend/package.json ./packages/backend/package.json
RUN --mount=type=cache,target=/home/node/.yarn/berry/cache,uid=1000,gid=1000 \
    node .yarn/releases/yarn-4.13.0.cjs install --immutable
COPY --chown=node:node . .

ENV NODE_OPTIONS="--max-old-space-size=2560"
RUN node .yarn/releases/yarn-4.13.0.cjs tsc \
    && node .yarn/releases/yarn-4.13.0.cjs build:backend \
    && mkdir -p packages/backend/dist/skeleton packages/backend/dist/bundle \
    && tar xzf packages/backend/dist/skeleton.tar.gz -C packages/backend/dist/skeleton \
    && tar xzf packages/backend/dist/bundle.tar.gz -C packages/backend/dist/bundle

FROM build-tools AS production-dependencies
ENV NODE_ENV=production
COPY --from=build --chown=node:node /app/.yarn ./.yarn
COPY --from=build --chown=node:node /app/.yarnrc.yml /app/package.json /app/yarn.lock /app/backstage.json ./
COPY --from=build --chown=node:node /app/packages/backend/dist/skeleton/ ./
RUN --mount=type=cache,target=/home/node/.yarn/berry/cache,uid=1000,gid=1000 \
    node .yarn/releases/yarn-4.13.0.cjs workspaces focus --all --production

FROM node:24-trixie-slim AS runtime
WORKDIR /app
USER node
ENV NODE_ENV=production
ENV NODE_OPTIONS="--max-old-space-size=1536 --no-node-snapshot"

COPY --from=production-dependencies --chown=node:node /app/node_modules ./node_modules
# Preserve workspace-local dependencies as well as the hoisted root modules.
COPY --from=production-dependencies --chown=node:node /app/packages ./packages
COPY --from=build --chown=node:node /app/packages/backend/dist/bundle/ ./
COPY --chown=node:node package.json backstage.json ./
COPY --chown=node:node app-config.yaml app-config.production.yaml ./

EXPOSE 7007
CMD ["node", "packages/backend", "--config", "app-config.yaml", "--config", "app-config.production.yaml"]
