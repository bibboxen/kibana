# Repository Guidelines

## Project Overview

This repository is a Logstash setup with Elasticsearch and Kibana (`COMPOSE_PROJECT_NAME=kibana-bibbox`).
The stack stores the log files from the Bibbox machines and makes them searchable.
The remote is `https://github.com/bibboxen/kibana.git`, branch `main`.

The repository comes from the ITK Dev docker template (`# itk-version: 3.2.4`).
It contains only infrastructure configuration. It contains no application code and no Dockerfile.
All services use stock images.

The stack replaces an old host installation with nginx, TLS certificates, and Kibana on `127.0.0.1:5601`.
The old domain is `kibana.adm.aarhuskommune.dk`.

## Architecture & Data Flow

Log data:

```text
Bibbox machines (JSON lines on TCP) -> logstash:28777 -> elasticsearch:9200 -> kibana:5601
Syslog senders (TCP and UDP)        -> logstash:28778 -> elasticsearch:9200 -> kibana:5601
```

Web access:

```text
client -> Traefik (external, network "frontend") -> nginx:8080 (network "app") -> kibana:5601
```

Deletion of old data:

```text
cron job on the host -> curator (one run) -> elasticsearch:9200
```

`README.md` shows the same flow as a mermaid diagram. Keep the diagram aligned with the compose files.

- Traefik is not part of this repository. Traefik finds the `nginx` container through Docker labels.
- Traefik does the TLS termination and the redirect from HTTP to HTTPS.
- The `frontend` network is `external: true`. It must be available before the stack starts.
- The `app` network is a bridge network for the services of this project. Only `nginx` connects to the two networks.
- The nginx image renders `/etc/nginx/templates/*.template` with the `NGINX_*` environment variables at container start.
- The template sends all requests to the `kibana` upstream (`${NGINX_KIBANA_SERVICE}`) with upstream keepalive.
- No service has a `healthcheck`. `depends_on` gives only the start sequence.

### Logstash pipeline

Logstash merges `bibbox.conf` and `syslog.conf` into one pipeline.
The filter and the outputs of each file apply to all events.
Thus each output must have a condition on `[type]`.

|Input|Condition|Index|
|---|---|---|
|TCP 28777|`[type] == "fbs"`|`fbs-%{+YYYY.MM.dd}`|
|TCP 28777|All other types, but not `syslog`|`bibbox-%{type}-%{+YYYY.MM.dd}`|
|Syslog 28778|`[type] == "syslog"`|`syslog-%{+YYYY.MM.dd}`|

The outputs in `bibbox.conf` have the condition `[type] != "syslog"`, so Logstash stores each syslog event one time.
Old `bibbox-syslog-*` indices can be in Elasticsearch. Curator deletes them after 30 days.

`PIPELINE_ECS_COMPATIBILITY: disabled` keeps the old field names, such as `host` and `program`.

### Security model

- Elasticsearch has `xpack.security.enabled: "false"`. Kibana then shows no login page.
- Kibana 9 has no separate security switch. It follows the Elasticsearch setting.
- Traefik protects the site with basic authentication. The `<project>-auth` middleware (`basicauth.users`) is in the `nginx` labels.
- The users come from the `BASIC_AUTH_USERS` variable. The format is `<user>:<hash>`, with a comma between two users.
- nginx has no authentication. A request that does not go through Traefik gets no login prompt.
  The local stack publishes port 8080 of nginx, so that port gives access without a login.
- Elasticsearch has no authentication. Each container on the `app` network can read and write all data.
- Do not publish port 9200. Do not attach `elasticsearch` or `kibana` to the `frontend` network.
- Logstash, Kibana, and Curator connect to Elasticsearch without credentials. The stack uses no passwords in environment variables.
- The Logstash ports have no authentication. On the server, they have fixed host ports.

### Differences between the two compose files

|Item|`docker-compose.yml` (local)|`docker-compose.server.yml` (server)|
|---|---|---|
|Host rule|`COMPOSE_DOMAIN`|`COMPOSE_SERVER_DOMAIN`|
|nginx port|`"8080"` on a random host port|None, Traefik only|
|Logstash ports|`28777`, `28778`, `28778/udp` on random host ports|The same ports with fixed host ports|
|Traefik routers|`<project>` with `redirect-to-https`|`<project>-http` on `web` (redirect) and `<project>` on `websecure`|
|`.docker/nginx.conf` mount|No|Yes|
|Elasticsearch data|Named volume `elasticsearch-data`|`.docker/data/elasticsearch`|
|`SERVER_PUBLICBASEURL` in Kibana|Not set|`https://${COMPOSE_SERVER_DOMAIN}`|
|`restart`|Not set|`unless-stopped` (not on `curator`)|
|`pre_start` hook on `elasticsearch`|None|`chown 1000:1000` on the data directory, as `root`|

All other items are the same in the two files.

## Key Directories

- `.docker/templates/`: nginx templates. The compose files mount this directory read-only at `/etc/nginx/templates`.
- `.docker/logstash/pipeline/`: Logstash pipeline. The compose files mount this directory read-only.
- `.docker/curator/`: Curator configuration. The compose files mount this directory read-only at `/config`.
- `.docker/data/`: persistent volumes on servers. Map the data of a container to `.docker/data/<container-name>`. Git ignores the contents.

## Development Commands

The repository has no build step, no lint step, no scripts, and no package manager.

```sh
docker network create frontend              # Only if the Traefik setup did not create the network
htpasswd -nB <user>                         # Make the value for BASIC_AUTH_USERS
docker compose --env-file .env --env-file .env.local up -d   # Start the local stack
docker compose port nginx 8080              # Show the random host port (no login on this port)
docker compose logs -f nginx
docker compose down

# Server
docker compose -f docker-compose.server.yml up -d
docker compose -f docker-compose.server.yml run --rm curator
```

Set `BASIC_AUTH_USERS` before the first start: in `.env.local` for the local stack and in `.env` on the server.
Put the value in single quotes, because the hash contains `$` characters.
If the variable is not set, each `docker compose` command stops with an error. This includes the Curator cron job.

## Code Conventions & Common Patterns

- **Template files**: The `# itk-version` header shows that the compose files and `.docker/` come from the ITK Dev docker template. Keep the header. Keep changes to these files small.
- **Keep the two compose files aligned**: Make each service change in the two files, unless the change is for one environment only.
- **Server-only services**: Put them in `docker-compose.server.override.yml`. The file does not exist at this time. See the RabbitMQ example in `.docker/data/README.md`.
- **Required variables**: Use `${VAR:?}` in compose files. A variable that is not set then stops the parse with an error.
- **Elastic version**: All Elastic images use `${ELASTIC_VERSION:?}`. Change the version only in `.env`.
- **Names**: Use `${COMPOSE_PROJECT_NAME}` as the prefix for Traefik routers (`-http`) and middlewares (`-auth`), and for container hosts (`${COMPOSE_PROJECT_NAME}-<service>-1:<port>`).
- **Traefik labels**: Each exposed service sets `traefik.enable=true` and `traefik.docker.network=frontend`. Each exposed service redirects HTTP to HTTPS with the `redirect-to-https` middleware.
- **nginx configuration**: Set values with `NGINX_*` environment variables in the compose files. Refer to them as `${NGINX_*}` in the template. Do not write fixed hosts or ports in the template.
- **nginx variables**: `${UPPER_CASE}` is a template variable. `$lower_case` is an nginx runtime variable.
- **Unprivileged nginx**: The image is `nginx/nginx-unprivileged`. Listen on port 8080. Write the pid file and the temporary files below `/tmp`.
- **Logs**: Write the access log to `/dev/stdout` and the error log to `/dev/stderr`.
- **Indices**: Use one index for each day with the suffix `%{+YYYY.MM.dd}`. The Curator `timestring` (`%Y.%m.%d`) must agree with this suffix.
- **New index prefix**: Add a condition to the Logstash output and a `delete_indices` action to `.docker/curator/delete.yml`.
- **Retention time**: The three actions in `delete.yml` each have `unit_count: 30`. Change all three together.
- **Init steps**: Use a `pre_start` hook on the service. Do not add a separate setup container. `pre_start` needs Compose 5.3.0 or later. Only `elasticsearch` in the server stack uses a hook at this time.
- **Volumes**: Mount configuration read-only (`:ro`).

## Important Files

- `docker-compose.yml`: local stack.
- `docker-compose.server.yml`: server stack.
- `.env`: `COMPOSE_PROJECT_NAME`, `COMPOSE_DOMAIN` (`bibbox-kibana.local.itkdev.dk`), and `ELASTIC_VERSION` (`9.2.0`). The file is in Git. Do not put secrets in it.
- `.env.local`: local values such as `BASIC_AUTH_USERS`. Git ignores the file. Compose reads it only with `--env-file`.
- `.docker/templates/default.conf.template`: nginx upstream and server block.
  It trusts `X-Forwarded-For` from `172.16.0.0/16` and `192.168.39.0/24`.
- `.docker/nginx.conf`: main nginx configuration. Only the server stack uses it.
- `.docker/logstash/pipeline/bibbox.conf`: TCP input on port 28777, JSON filter on `message`, and Elasticsearch outputs.
- `.docker/logstash/pipeline/syslog.conf`: syslog input on port 28778 (TCP and UDP) and Elasticsearch output.
- `.docker/curator/curator.yml`: Elasticsearch connection for Curator.
- `.docker/curator/delete.yml`: Curator actions. They delete the `fbs-*`, `bibbox-*`, and `syslog-*` indices after 30 days.
  The date in the index name gives the age.
  The `curator` service has the `cron` profile, so `docker compose up` does not start it.
  A cron job on the host runs it each day. `README.md` has the cron line.
- `.docker/data/README.md`: rule for persistent volumes.
- `README.md`: diagram, service table, installation, and cron setup.

`COMPOSE_SERVER_DOMAIN` is necessary for the server stack. The repository does not set it. Set it in `.env` on the server.
All commands with `docker-compose.server.yml` stop with an error without it. This includes the Curator cron job.

On the server, the `pre_start` hook of `elasticsearch` sets the owner of `.docker/data/elasticsearch` to UID 1000.

The compose files have no `-metrics` router for `/cron-metrics`. The ITK Dev template has one, but this stack has no such location.
Do not add the router again, because it bypasses the basic authentication.

## Runtime/Tooling Preferences

- Docker with the Compose v2 plugin (`docker compose`).
- An external Traefik instance on the `frontend` network. It supplies the `web` and `websecure` entrypoints.
- Images: `nginx/nginx-unprivileged:alpine` (no version pin), the Elastic images at `ELASTIC_VERSION`, and `untergeek/curator:9.0.0`.
- The Curator version has a fixed value in the two compose files. Examine it when you change `ELASTIC_VERSION`.
- Elasticsearch is a single node with a 1 GB heap and `cluster.max_shards_per_node: 2000`. Logstash uses a 512 MB heap.
- The `htpasswd` command is necessary to make a user hash (package `apache2-utils`).
- No Node, PHP, or other language runtime is necessary on the host.

## Testing & QA

The repository has no tests, no linters, no CI, and no Git hooks. It has no coverage requirement.

Do these checks manually after each change:

```sh
BASIC_AUTH_USERS=x docker compose config -q
BASIC_AUTH_USERS=x COMPOSE_SERVER_DOMAIN=example.org docker compose -f docker-compose.server.yml config -q
```

`docker compose run --rm --no-deps nginx nginx -t` does not pass, because the upstream host does not resolve.
Start the stack and test through Traefik:

```sh
docker compose --env-file .env --env-file .env.local up -d
curl -sk -o /dev/null -w '%{http_code}\n' https://bibbox-kibana.local.itkdev.dk/api/status                       # 401
curl -sk -o /dev/null -w '%{http_code}\n' -u <user>:<password> https://bibbox-kibana.local.itkdev.dk/api/status  # 200 when Kibana is ready
docker compose logs logstash | grep 'Pipelines running'
```

Run the Curator actions one time:

```sh
docker compose run --rm curator
```
