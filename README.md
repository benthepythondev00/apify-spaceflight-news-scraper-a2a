# Spaceflight News Scraper A2A Agent

A [Spaceflight News Scraper - Articles and Launch Data Apify Actor](https://apify.com/benthepythondev/spaceflight-news-scraper) wrapper that exposes an [Agent-to-Agent (A2A) protocol v1.0](https://a2a-protocol.org/latest/) Agent Card, an `agents.json` catalog entry and a JSON-RPC 2.0 server.

Spaceflight News Scraper A2A answers one question for AI agents, media monitors and research workflows: what current spaceflight articles does the Actor return for a requested query and count? Agents discover the card at `/.well-known/agent-card.json`, read the two skills and send `query` and `maxResults` to `POST /a2a`. The server runs the public Apify Actor, then returns normalized article rows or a deterministic article summary computed from those rows.

Everything uses the Python standard library (Python 3.9 or newer). There are no third-party dependencies.

## What is in this repository

| File | Purpose |
| --- | --- |
| `server.py` | A2A v1.0 HTTP server: `GET /.well-known/agent-card.json`, `GET /.well-known/agents.json`, `POST /a2a` (JSON-RPC 2.0), `GET /health`. |
| `agent-card.json` | Committed A2A v1.0 Agent Card for the Spaceflight News Scraper agent. |
| `agents.json` | `agents.json` catalog entry (array format) with the agent's two capabilities and JSON Schemas. |
| `data/spaceflight-news-scraper-actor.json` | Snapshot of the live Apify Store metadata used to build the card. |
| `scripts/generate_card.py` | Regenerates the card, catalog and snapshot from the public Apify Store API (`--write`, `--check`). |
| `tests/test_server.py` | Offline test suite: card schema, JSON-RPC methods, task lifecycle, cancellation, auth, article summary calculations and a local mock of the Apify API. |
| `Dockerfile` | Container entry point for the server. |

## Quick start

```bash
git clone https://github.com/benthepythondev00/apify-spaceflight-news-scraper-a2a.git
cd apify-spaceflight-news-scraper-a2a
python3 -m unittest discover -s tests -v

export APIFY_TOKEN=<your Apify API token>
export A2A_PUBLIC_URL=https://your-agent-host.example
python3 server.py --host 127.0.0.1 --port 8787
```

`GET /health` returns `{"status": "healthy"}`. The Agent Card is served at `http://127.0.0.1:8787/.well-known/agent-card.json`.

Environment variables:

| Variable | Required | Purpose |
| --- | --- | --- |
| `APIFY_TOKEN` | yes for requests | Apify API token used to run `benthepythondev/spaceflight-news-scraper`. |
| `A2A_PUBLIC_URL` | recommended | Public HTTPS origin baked into the served card and catalog URLs. |
| `A2A_BEARER_TOKEN` | when exposed publicly | When set, `POST /a2a` requires `Authorization: Bearer <token>` and the served card declares the bearer scheme. |
| `APIFY_BASE_URL` | no | Override the Apify API base (default `https://api.apify.com`). |
| `A2A_ACTOR_ID` | no | Override the Actor id (default `benthepythondev~spaceflight-news-scraper`). |
| `A2A_RUN_TIMEOUT` | no | Seconds to wait for one Actor run (default `240`). |

The committed `agent-card.json` and `agents.json` use the RFC 2606 reserved host `https://apify-spaceflight-news-scraper-a2a.example.com` as the deployment placeholder. The server replaces that origin at request time with `A2A_PUBLIC_URL` (or the request `Host` header), so the card served at `/.well-known/agent-card.json` always advertises the real endpoint. If you deploy the server at `https://agent.example.org`, set `A2A_PUBLIC_URL=https://agent.example.org` and the served interface URL becomes `https://agent.example.org/a2a`.

## Agent Card

The card at `GET /.well-known/agent-card.json` follows the A2A v1.0 AgentCard shape:

- `supportedInterfaces`: one JSON-RPC interface (`protocolBinding: "JSONRPC"`, `protocolVersion: "1.0"`) at `/a2a`.
- `provider`: `benthepythondev`, `https://apify.com/benthepythondev`.
- `documentationUrl`: the live product page on apify.com.
- `capabilities`: `streaming`, `pushNotifications` and `extendedAgentCard` are `false`.
- `skills`: `spaceflight.articles` and `spaceflight.articles_summary`.
- Caching headers: `Cache-Control: public, max-age=3600` and an `ETag` (conditional `If-None-Match` returns 304).

The same server serves `GET /.well-known/agents.json`, an array-based multi-agent catalog entry with each capability's `input_schema` and `output_schema` (see the [agents.json spec](https://www.a2a-registry.org/resources/agents-json-spec)).

## Skills

Both skills map to the Apify Actor input:

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `query` | string | no | Optional title or summary keywords, sent to the Spaceflight News API `search` parameter. Empty or whitespace-only values return the latest articles. The wrapper trims the value and caps it at 200 characters. Default `""`. |
| `maxResults` | integer | no | 1 to 1000 article records. Default 3, matching the Actor default. |

The Actor queries `https://api.spaceflightnewsapi.net/v4/articles/` with `search` and `limit` and normalizes each result into one row. A verification run on 2026-12-16 (`GZ9JbegTkC1TBvOLS`, input `{"query": "Artemis", "maxResults": 3}`) finished `SUCCEEDED` and returned three matching articles, confirming that `query` filters through the source search parameter. The Spaceflight News API returns at most 500 articles per request (a `limit=1000` request returned 500 results on 2026-12-16), so `maxResults` above 500 yields at most 500 rows.

Each row contains these fields:

| Field | Description |
| --- | --- |
| `article_id` | Spaceflight News API article identifier. |
| `title` | Article headline. |
| `authors` | Author names from the Actor's `authors.*.name` mapping. A single author is returned as a string and several authors as an array of strings; missing authors are `null`. The live run returned `"Marcia Smith"` for a single-author article. |
| `article_url` | Canonical article link. |
| `image_url` | Article image link when the source provides one. |
| `news_site` | Publisher name reported by the source. |
| `summary` | Source summary text. |
| `published_at` | Published timestamp from the source. |
| `updated_at` | Updated timestamp from the source. |
| `featured` | Boolean featured flag from the source. |
| `launches` | Array of source launch objects (for example `launch_id` and `provider`) when the article references launches; `null` when the source list is empty. |
| `events` | Array of source event objects (for example `event_id` and `provider`) when the article references events; `null` when the source list is empty. |
| `source` | `Spaceflight News API`. |
| `scraped_at` | UTC timestamp when the Actor normalized the row. |

Fields the source does not return for an article are `null`. The Actor raises an error and fails the run when the source returns no matching rows, which this server reports as `TASK_STATE_FAILED`. A run with an empty dataset completes with `count: 0` and a plain-text note.

### `spaceflight.articles`

Returns normalized spaceflight article rows from the Actor. Each row includes the 14 fields above.

Output artifact: JSON with `skill`, `input`, `count`, `items` and the `runId`, `datasetId` and `source` (the apify.com product URL), plus a plain-text summary part.

### `spaceflight.articles_summary`

Runs the same request and computes findings from the returned rows only:

- `result_count`
- `news_sites`: count of rows with a non-empty `news_site`, unique site count and per-site article counts and shares rounded to four decimals
- `authors`: articles with at least one author, total author mentions, unique author count and per-author article counts
- `featured`: counts of boolean true, boolean false and missing or non-boolean values
- `dates`: parseable `published_at` and `updated_at` coverage with counts, earliest and latest values as returned
- `launches`: articles with at least one launch entry, total entries and unique `launch_id` values
- `events`: articles with at least one event entry, total entries and unique `event_id` values
- `missing_fields`: core output fields with a null or empty value
- `first_result`: digest of the first returned row

No figure is estimated or invented.

## JSON-RPC endpoint

Send JSON-RPC 2.0 requests to `POST /a2a` with the A2A `A2A-Version: 1.0` header. Methods implemented: `SendMessage`, `GetTask`, `ListTasks`, `CancelTask`. Unsupported capabilities return the A2A error codes: `-32004` for streaming and extended card requests, `-32003` for push notification configuration, `-32001` for unknown tasks, `-32002` for canceling a finished task, `-32009` for an unsupported `A2A-Version`.

Catalog example:

```bash
curl -s -X POST http://127.0.0.1:8787/a2a \
  -H 'Content-Type: application/json' \
  -H 'A2A-Version: 1.0' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "SendMessage",
    "params": {
      "message": {
        "messageId": "msg-1",
        "role": "ROLE_USER",
        "parts": [
          {"data": {"query": "Artemis", "maxResults": 5}}
        ]
      }
    }
  }'
```

The response is `{"result": {"task": {...}}}` with `status.state` set to `TASK_STATE_COMPLETED` and the rows in `artifacts[0].parts[0].data`. A plain-text part also works: `"Show the latest 10 spaceflight articles about Artemis"` maps to `query=Artemis` and `maxResults=10`, and `"Show me the latest spaceflight news articles"` uses the default count. Add `configuration.returnImmediately: true` to return the task before the Actor finishes, then poll `GetTask` or call `CancelTask`.

Summary example: include `"skill": "spaceflight.articles_summary"` in the data part, or write a request such as `"Summarize the latest spaceflight articles"` or `"Breakdown of news sites and launches for maxResults 25"`.

A task is kept in process memory (last 500 tasks) and is not persisted across restarts. Use `historyLength` and `includeArtifacts` on `GetTask` and `ListTasks` to control response size.

## Deploying

Run behind an HTTPS reverse proxy and set `A2A_PUBLIC_URL` to the public origin. Set `A2A_BEARER_TOKEN` whenever the endpoint is reachable from the public internet, because every successful request runs the paid Apify Actor on the server's Apify account.

```bash
docker build -t spaceflight-news-a2a .
docker run --rm -p 8787:8787 \
  -e APIFY_TOKEN=<your Apify token> \
  -e A2A_PUBLIC_URL=https://your-agent-host.example \
  -e A2A_BEARER_TOKEN=<random token> \
  spaceflight-news-a2a
```

## Registry discovery

- Agent Card: `https://<your-host>/.well-known/agent-card.json`
- Multi-agent catalog: `https://<your-host>/.well-known/agents.json`
- Public A2A registries can index the card URL once the server is reachable; the A2A protocol discovery guide lists well-known URI and registry mechanisms: https://a2a-protocol.org/latest/topics/agent-discovery/

## Keeping the card current

```bash
python3 scripts/generate_card.py --check   # compares live Apify Store metadata with the committed files
python3 scripts/generate_card.py --write   # refreshes data/spaceflight-news-scraper-actor.json, agent-card.json and agents.json
```

The generator reads the public Apify Store API and needs no key. `--check` exits non-zero if the Actor title, description, version, icon, categories, pricing model or example input drifts from the committed snapshot.

## Pricing and terms

The Spaceflight News Scraper Actor is pay-per-event on Apify: `$0.00005` when a run starts and `$0.0020` per record written to the default dataset on the Free plan, with plan discounts. The live prices, plan discounts, limits and terms are on the product page: https://apify.com/benthepythondev/spaceflight-news-scraper

Article data comes from the Spaceflight News API at https://api.spaceflightnewsapi.net/v4/articles/, a public API. Preserve attribution and source links, and verify consequential legal, safety or editorial decisions against the original publisher.

This project is an independent A2A wrapper around the public Apify Actor. It is not endorsed by Apify or the Spaceflight News API operators. The Actor page on apify.com is the authoritative source for pricing and terms.

## License

MIT. See `LICENSE`.
