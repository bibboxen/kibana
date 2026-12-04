# Bibbox Kibana

A Logstash setup with Elasticsearch and Kibana.
The stack stores the log files from the Bibbox machines and makes them searchable.

## Setup and data flow

```mermaid
flowchart LR
    bibbox[Bibbox machines]
    syslog[Syslog senders]
    client[Web client]
    traefik[Traefik<br>external, TLS,<br>basic authentication]
    cron[Cron job on the host]

    subgraph stack[Docker Compose stack, network app]
        logstash[logstash]
        elasticsearch[(elasticsearch)]
        kibana[kibana]
        nginx[nginx]
        curator[curator]
    end

    bibbox -- "JSON lines, TCP 28777" --> logstash
    syslog -- "TCP and UDP 28778" --> logstash
    logstash -- "fbs-*, bibbox-*, syslog-*" --> elasticsearch
    kibana -- "9200" --> elasticsearch
    client -- HTTPS --> traefik
    traefik -- "network frontend, 8080" --> nginx
    nginx -- "5601" --> kibana
    cron -- "each day" --> curator
    curator -- "deletes indices after 30 days" --> elasticsearch
```

Traefik is not part of this repository.
Only `nginx` connects to the `frontend` network.

## Services

| Service | Function |
|---|---|
| `nginx` | Reverse proxy for Kibana. Traefik sends the web traffic to it and does the basic authentication. |
| `kibana` | Web interface. It has no login of its own. |
| `elasticsearch` | Stores the log data. |
| `logstash` | Receives JSON lines on TCP port 28777 and syslog on port 28778 (TCP and UDP). |
| `curator` | Deletes the log indices that are older than 30 days. A cron job runs it. |

## Installation

Traefik does the basic authentication. The `BASIC_AUTH_USERS` variable contains the users.
Each user has the format `<user>:<hash>`. Put a comma between two users.

Create the value for one user:

```sh
htpasswd -nB <user>
```

Put the value in `.env` on the server. Use single quotes, because the hash contains `$` characters:

```sh
BASIC_AUTH_USERS='<user>:$2y$05$...'
```

For the local stack, put the value in `.env.local`.
Then add `--env-file .env --env-file .env.local` to each local `docker compose` command.

Start the local stack:

```sh
docker compose up -d
docker compose port nginx 8080
```

Start the server stack:

```sh
docker compose -f docker-compose.server.yml up -d
```

The server stack needs `COMPOSE_SERVER_DOMAIN`. Set it in `.env` on the server.
On the server, `.docker/data/elasticsearch` must be writable for UID 1000.

## Deletion of old indices (cron)

The `curator` service deletes the `fbs-*`, `bibbox-*`, and `syslog-*` indices that are older than 30 days.
The service does one run and then stops. `docker compose up` does not start it.

Run it manually:

```sh
docker compose -f docker-compose.server.yml run --rm curator
```

Add a cron job on the server to run it each day at 00:00.
Open the crontab of the deploy user with `crontab -e` and add this line.
Replace `/path/to/kibana` with the directory of this repository.

```cron
0 0 * * * cd /path/to/kibana && docker compose -f docker-compose.server.yml run --rm -T curator
```

The `-T` option is necessary, because cron has no terminal.

To change the retention time, edit `unit_count` in `.docker/curator/delete.yml`.
