# homelab-core

GitOps-managed core services for the Ubuntu Services node: Backstage and its
dedicated PostgreSQL 16 database, running on bare-metal Docker Engine. No
Kubernetes, local reverse proxy, or workloads for the Media / AI hosts.

## Layout and operating model

- [docker-compose.yml](docker-compose.yml): stack, health checks, networks,
  memory/CPU limits, and named PostgreSQL storage.
- [services/backstage/](services/backstage/): application generated with
  `@backstage/create-app@0.9.3`, committed Yarn lockfile, GitHub sign-in, and
  multi-stage [Dockerfile](services/backstage/Dockerfile).
- [catalog-info.yaml](catalog-info.yaml): initial system, portal, database,
  administrator group, and explicitly allowed user.
- [.env.example](.env.example): host-local configuration template.
- [.github/workflows/deploy.yml](.github/workflows/deploy.yml): deploys the
  exact triggering commit on pushes to `main` or manual runs on `main`.

The frontend and backend share one public HTTPS origin. Caddy on the Media host
must forward that hostname to the Services node's LAN address on port 7007,
including `/api/*` and WebSockets. TLS and Cloudflare credentials stay on the
Media host. Do not publish port 7007 to the Internet. Binding a LAN IP is not an
access-control rule: restrict access to trusted clients / the Media host using
network ACLs or Docker-aware firewall rules. Docker-published ports can bypass
ordinary UFW rules.

PostgreSQL has no published port and uses an internal network. Backstage also
has an outbound network for GitHub OAuth and integrations. No Docker socket is
mounted into containers. Guest authentication, Kubernetes, and local TechDocs
generation are deliberately absent. The supplied permission policy allows all
operations **for signed-in catalog users**: only enroll trusted administrators;
use a restrictive custom policy before inviting less-trusted users.

Runtime container limits total 2.75 GiB (2 GiB Backstage, 768 MiB PostgreSQL).
Backstage's Node heap is capped at 1.5 GiB. Build steps cap the Node heap at
2.5 GiB, but this is not a total build-memory limit: native compilers, bundlers,
Docker, the runner, and running services also need memory. Monitor `free -h`
and `docker stats` on this 8 GB node; builds can briefly pressure memory. If
necessary, move image builds to a separate trusted runner and deploy a
registry-published digest. Deployments have a brief restart outage; this is not
blue/green or automatic rollback.

## 1. Prepare the Ubuntu Services host

Run the following in a Bash terminal on the **Services host**, not Windows.
Install Docker Engine from the official Ubuntu repository:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl git rsync util-linux
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
. /etc/os-release
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: ${UBUNTU_CODENAME:-$VERSION_CODENAME}
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker info >/dev/null
sudo docker compose version
```

Use current Docker Compose v2.20+ (or later major releases) for `--wait` and
`--wait-timeout`. If Docker does not yet publish packages for your Ubuntu release,
stop and consult its [supported Ubuntu releases](https://docs.docker.com/engine/install/ubuntu/);
do not silently substitute another distribution's packages.

Create a dedicated runner account and persistent locations:

```bash
sudo adduser --disabled-password --gecos "" homelab-runner
sudo usermod -aG docker homelab-runner
sudo install -d -o homelab-runner -g homelab-runner -m 0750 \
  /opt/actions-runner /opt/homelab-core
sudo install -d -o root -g homelab-runner -m 0750 /etc/homelab-core
```

Docker-group membership is effectively root access. Use a **private repository**,
protect `main`, require review for workflow changes, and do not run pull-request
or other untrusted code on this runner. Restrict organization runner groups to
this repository if applicable. Consider runner isolation from other LAN systems.

## 2. Configure secrets, GitHub OAuth, and the catalog

From a trusted checkout on the Services host, copy the template once:

```bash
sudo install -o root -g homelab-runner -m 0640 \
  .env.example /etc/homelab-core/.env
sudoedit /etc/homelab-core/.env
openssl rand -hex 32  # Generate each database / session secret separately.
```

Replace **every** placeholder. `SERVICES_BIND_IP` must be an address assigned to
this host, not the template's documentation-only `192.0.2.10`. Set both base URLs
to the same HTTPS URL, with no trailing slash. Use simple alphanumeric or hex
database credentials to avoid dotenv quoting/interpolation mistakes.

Register an OAuth App in
[GitHub developer settings](https://github.com/settings/developers):

- Homepage: `https://YOUR_BACKSTAGE_HOSTNAME`
- Authorization callback:
  `https://YOUR_BACKSTAGE_HOSTNAME/api/auth/github/handler/frame`
- Put its client ID and secret in `AUTH_GITHUB_CLIENT_ID` and
  `AUTH_GITHUB_CLIENT_SECRET`.
- Generate a stable `AUTH_SESSION_SECRET`; rotating it invalidates sessions.
- `GITHUB_TOKEN` is a **separate**, least-privilege integration token. Read access
  to catalog repositories is sufficient initially; grant write permissions only
  to repositories where you intentionally enable scaffolder actions. It is not
  the runner token or the GitHub Actions `GITHUB_TOKEN`.

Add a `User` document to [catalog-info.yaml](catalog-info.yaml) for each trusted
admin, with `metadata.name` exactly matching that person's GitHub login. The
configured `usernameMatchingUserEntityName` resolver looks up the catalog User
by that name; sign-in fails if no matching User entity is present. Commit catalog
edits before triggering deployment.

Each User must include `spec.memberOf` (use `[]` for no group memberships).
An empty `spec: {}` fails catalog validation, preventing sign-in even when the
GitHub login matches.

The workflow rejects unchanged `REPLACE_WITH_` placeholders. Secrets are never
copied from the repository, and the runner's checkout cleanup cannot erase the
host environment file. Do not print expanded Compose configuration in Actions:
it contains credentials. Use `config --quiet`.

## 3. Register the self-hosted GitHub Actions runner

1. In this repository's **Settings > Actions > Runners > New self-hosted runner**,
   select **Linux / x64**. Use GitHub's current download commands and SHA-256
   verification command; do not reuse an old runner version or registration token.
2. Open a shell as the dedicated account:

   ```bash
   sudo -iu homelab-runner
   cd /opt/actions-runner
   # Paste the download, checksum verification, and extraction commands from GitHub.
   ```

3. Configure with the repository URL and short-lived token shown by GitHub:

   ```bash
   ./config.sh --url https://github.com/YOUR_OWNER/homelab-core \
     --token YOUR_SHORT_LIVED_REGISTRATION_TOKEN \
     --name services-n95 --labels homelab-services --work _work
   exit
   ```

   Keep the default `self-hosted`, `Linux`, and `X64` labels. Never commit the
   registration token or runner credential files. The account must not be root.
   If the runner reports missing system dependencies, install them using its
   documented `sudo ./bin/installdependencies.sh` from the runner directory, then
   retry configuration.

4. Install and start the runner as a systemd service:

   ```bash
   cd /opt/actions-runner
   sudo ./svc.sh install homelab-runner
   sudo ./svc.sh start
   sudo ./svc.sh status
   sudo -iu homelab-runner docker info >/dev/null
   sudo -iu homelab-runner docker compose version
   ```

   A newly started service picks up Docker-group membership. Restart this
   particular service after any later group-membership changes.

5. Create the **services** environment under **Settings > Environments** and
   restrict deployment branches to `main`. Configure required reviewers if your
   GitHub plan supports them. Confirm the runner is **Idle** with all four labels.
6. Push reviewed files to `main`, or select **Actions > Deploy Services node >
   Run workflow** on `main`.

The checkout is the exact triggering SHA, not an unpinned `git pull`. Deploys
are serialized by Actions concurrency and a host `flock`. Validation, image
build, and PostgreSQL pull happen before updating the deployment directory.
The application is tagged with that SHA. Source/config files are synchronized
to `/opt/homelab-core` so container bind mounts survive checkout cleanup.
`docker compose up -d --remove-orphans --no-build --wait --wait-timeout 240`
fails the job if services do not become healthy. A failed deployment does not
automatically revert an already-recreated container.

## 4. Verify and operate

On the Services host:

```bash
cd /opt/homelab-core
export BACKSTAGE_IMAGE_TAG="$(cat .deployed-revision)"
docker compose --env-file /etc/homelab-core/.env config --quiet
docker compose --env-file /etc/homelab-core/.env ps
docker compose --env-file /etc/homelab-core/.env logs --tail 100 backstage
curl --fail http://YOUR_SERVICES_LAN_IP:7007/.backstage/health/v1/readiness
```

Visit the public HTTPS origin and complete GitHub sign-in. Verify that the
catalog entities appear and an unlisted GitHub account is rejected. PostgreSQL
readiness alone does not prove application migrations or OAuth work; the
Backstage readiness check and browser sign-in are separate checks.

For a manual first deployment from a trusted Services-host checkout:

```bash
export BACKSTAGE_IMAGE_TAG="$(git rev-parse HEAD)"
docker compose --env-file /etc/homelab-core/.env config --quiet
docker compose --env-file /etc/homelab-core/.env build backstage
docker compose --env-file /etc/homelab-core/.env pull postgres
docker compose --env-file /etc/homelab-core/.env up -d --remove-orphans \
  --no-build --wait --wait-timeout 240
```

Do not mix this manual deployment path with the runner-managed path after
automation is enabled; it changes the catalog bind-mount source. The project
name and volume name remain stable: `homelab-core` and
`homelab-core_postgres-data`. Normal redeployments preserve database data.
**Never run `docker compose down -v` unless intentionally destroying the data.**
Changing `POSTGRES_PASSWORD` in the environment does not change a password in
an initialized database; rotate the database role and environment together.

Back up the database regularly to a separate protected location:

```bash
cd /opt/homelab-core
umask 077
export BACKSTAGE_IMAGE_TAG="$(cat .deployed-revision)"
docker compose --env-file /etc/homelab-core/.env exec -T postgres \
  sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' \
  > "$HOME/backstage-$(date +%F-%H%M%S).dump"
```

All plugin data is in separate schemas in this single database. Test restores;
a named volume is not a backup. Retain host secrets separately in protected
storage. Avoid automatic image/volume pruning: old SHA-tagged application
images are useful for recovery. Database migrations may make image-only
rollback unsafe; use a tested database restore or a forward fix. PostgreSQL
and Node base tags receive updates on rebuild/pull; review upgrades and
consider pinning image digests for stricter reproducibility.

## Application development

Use Node.js 24 (matching the Docker build) and the committed Yarn 4 release:

```bash
cd services/backstage
node .yarn/releases/yarn-4.13.0.cjs install --immutable
node .yarn/releases/yarn-4.13.0.cjs tsc
node .yarn/releases/yarn-4.13.0.cjs build:backend
```

No Node/Yarn installation is needed on the Services host for Docker builds.
The app intentionally uses the PostgreSQL/OAuth configuration for both
development and production. For local development, supply the environment
variables and ignored local config overrides; never enable guest auth on the
deployed instance. TechDocs can be added later with externally built artifacts,
without exposing the host Docker socket.

References: [Backstage Docker deployment](https://backstage.io/docs/deployment/docker/),
[GitHub authentication](https://backstage.io/docs/auth/github/provider/),
[registering runners](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners).
