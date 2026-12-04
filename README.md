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
On the server, a `pre_start` hook makes `.docker/data/elasticsearch` writable for Elasticsearch (UID 1000).
The hook needs Docker Compose 5.3.0 or later.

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

## Migration from Kibana 6.8.23

The old installation uses Kibana 6.8.23. This stack uses Kibana 9.
Kibana 6 exports saved objects as a `.json` file. Kibana 8 and later versions import only `.ndjson` files.
Kibana imports a file only from the same major version or from the previous major version.
Thus the saved objects (index patterns, searches, visualizations, and dashboards) must go through Kibana 7.17 and Kibana 8.19.

```mermaid
flowchart LR
    k6[Kibana 6.8.23] -- export.json --> k7[Kibana 7.17<br>temporary]
    k7 -- export.ndjson --> k8[Kibana 8.19<br>temporary]
    k8 -- export.ndjson --> k9[Kibana 9<br>this stack]
```

The procedure does not move the log data. Curator deletes the log data after 30 days.
Point the Bibbox machines to the new Logstash and keep the old installation for 30 days, if the old data is necessary.

### 1. Export from Kibana 6.8.23

1. Open the old Kibana.
2. Go to **Management** > **Saved Objects**.
3. Click **Export Everything**. A dialog shows the number of objects for each type.
4. Keep all types selected and click **Export All**.
5. Save the `export.json` file.

### 2. Convert in Kibana 7.17

Start a temporary Elasticsearch and Kibana on your computer:

```sh
docker network create migrate
docker run -d --name es --network migrate -e discovery.type=single-node -e xpack.security.enabled=false \
  docker.elastic.co/elasticsearch/elasticsearch:7.17.29
docker run -d --name kb --network migrate -e ELASTICSEARCH_HOSTS=http://es:9200 \
  docker.elastic.co/kibana/kibana:7.17.29
```

Wait until Kibana is ready. This command then shows `green`:

```sh
docker exec kb curl -s localhost:5601/api/status | jq .status.overall.state
```

Change `export.json` to the format of the import API and import it.
The result must show 0 errors:

```sh
jq '{objects: map({id: ._id, type: ._type, attributes: ._source})}' export.json > import.json
docker exec -i kb curl -s -X POST 'localhost:5601/api/kibana/dashboards/import?force=true' \
  -H 'kbn-xsrf: x' -H 'Content-Type: application/json' --data-binary @- < import.json \
  | jq '[.objects[] | select(.error)] | length'
```

Export the objects as `export-7.ndjson`:

```sh
docker exec kb curl -s -X POST localhost:5601/api/saved_objects/_export \
  -H 'kbn-xsrf: x' -H 'Content-Type: application/json' \
  -d '{"type":["index-pattern","search","visualization","dashboard"],"excludeExportDetails":true}' \
  > export-7.ndjson
```

Remove the containers:

```sh
docker rm -f kb es
```

### 3. Convert in Kibana 8.19

Start the two containers again with version `8.19.8` for the two images.
Wait until Kibana is ready. This command then shows `available`:

```sh
docker exec kb curl -s localhost:5601/api/status | jq .status.overall.level
```

Import `export-7.ndjson`. The result must show `"success":true`:

```sh
docker cp export-7.ndjson kb:/tmp/in.ndjson
docker exec kb curl -s -X POST localhost:5601/api/saved_objects/_import -H 'kbn-xsrf: x' -F file=@/tmp/in.ndjson
```

Export the objects as `export-8.ndjson` with the export command from step 2.

Then remove the containers and the network:

```sh
docker rm -f kb es
docker network rm migrate
```

### 4. Import into this stack

1. Open the new Kibana.
2. Go to **Stack Management** > **Saved Objects**.
3. Click **Import** and select the `export-8.ndjson` file.
4. Go to **Stack Management** > **Data Views**.
5. Make sure that the data views agree with the indices of this stack: `fbs-*`, `bibbox-*`, and `syslog-*`.
6. Open each dashboard and make sure that each visualization shows data.

As an alternative to items 1 to 3, use the import command from step 3 with the name of the Kibana container of this stack.

Kibana 8 removed some old visualization types and changed others.
Make a visualization again in the new Kibana, if it shows an error after the import.
