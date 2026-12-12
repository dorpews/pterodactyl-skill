---
name: pterodactyl
description: Work with Pterodactyl (and forks) panels and Wings through their HTTP APIs. Covers application vs client API keys, servers, eggs, allocations, startup/environment edits, file uploads, power actions, console commands and the safety rules that prevent destroying a server.
---

# Pterodactyl

Use this skill whenever a task mentions a Pterodactyl panel, Wings, eggs, nodes, allocations, `ptla_`/`ptlc_` keys, or managing Minecraft servers through a hosting panel API.

## Mental model

A Pterodactyl deployment has three parts:

- **Panel** (PHP/Laravel): the web UI and the HTTP API. It stores all metadata (servers, eggs, allocations) in its own database.
- **Wings** (Go daemon): runs one per node, owns the server containers and files. The panel talks to Wings; you normally talk to the panel and the panel relays file/power operations to Wings.
- **Node**: a machine. Each node has **allocations** (`ip:port`), each allocation belongs to at most one server.

Key vocabulary: **nest** groups eggs; an **egg** is a template (docker images, startup command, install script, variables); a **server** is an egg instance with limits, an allocation and environment values; the **startup command** is the egg command with `{{VARIABLE}}` placeholders filled from the server environment.

## The two APIs

| | Application API | Client API |
|---|---|---|
| Base | `/api/application` | `/api/client` |
| Key prefix | `ptla_` | `ptlc_` |
| Scope | Admin: users, nodes, allocations, nests, eggs, all servers | Acts as the account: only servers it can see |
| Can create servers | Yes | No |
| Can power/console/files | **No** | **Yes** |

Rules that save time:

- The key prefix tells you the surface. Mixing them gives `403 You are attempting to use an application API key on an endpoint that requires a client API key` (or the reverse).
- Application keys cannot start/stop servers and cannot upload files. Client keys cannot create servers or edit eggs.
- Client API keys can be **IP allow-listed**. A `403 This IP address (...) does not have permission to access the API using these credentials` means the allow-list, not a bad key. The panel sees your request from its own view (often `127.0.0.1` behind a reverse proxy), so allow that plus your real egress IP, or leave the list empty.
- Auth header is always `Authorization: Bearer <key>` plus `Accept: application/json`.

## Common endpoints

Application API:

- `GET /api/application/servers?per_page=25&page=1`
- `GET /api/application/servers/{id}` (internal numeric id)
- `POST /api/application/servers` to create
- `GET /api/application/users`, `/api/application/nodes`, `/api/application/nests/{nest}/eggs`
- `GET /api/application/nodes/{node}/allocations?per_page=50&page=1` to find free allocation ids
- `PATCH /api/application/servers/{id}/build` for limits and allocation
- `PATCH /api/application/servers/{id}/details` for name/owner/description

Client API (address servers by their short **identifier** or UUID, not the internal id):

- `GET /api/client/servers/{identifier}` and `/resources` (state, memory, cpu, uptime)
- `POST .../power` with `{"signal":"start|stop|restart|kill"}`
- `POST .../command` with `{"command":"say hi"}`
- `GET .../logs` (rolling console buffer)
- Files: `GET .../files/list?directory=plugins`, `GET .../files/contents?file=path`, `POST .../files/write?file=path` (raw body, `Content-Type: text/plain`), `POST .../files/create-folder` `{"root":"/","name":"x"}`, `POST .../files/delete` `{"root":"/","files":["a"]}`, `POST .../files/compress`, `POST .../files/decompress` `{"root":"/","file":"world.tar.gz"}`, `POST .../files/chmod`, `POST .../files/copy`, `POST .../files/rename`.

`files/write` accepts arbitrary bytes in the body, so it also uploads `.jar` plugins and archives (`curl --data-binary @file`). After upload, re-list the directory and compare sizes.

Creating a server needs, at minimum: `name`, `user`, `egg`, `docker_image`, `startup`, `environment`, `limits` (`memory`, `swap`, `disk`, `io`, `cpu`), `feature_limits` (`databases`, `allocations`, `backups`) and `allocation.default` (allocation **id**, never `ip:port`).

## Eggs and startup

- Egg fields: `docker_images`, `startup`, `config` (`files` parser, `startup.done` regex, `stop` command), `script` (install container/entrypoint/privileged), and variables (`env_variable`, `default_value`, `rules`, `user_viewable`, `user_editable`).
- **Servers only receive environment variables declared by their egg.** Sending undeclared ones can return 200 while silently dropping them. If you need a new value, add the variable to the egg first (or put the value directly in a config file on disk).
- Startup edits must resend the **full** environment, not just the changed key, plus `egg_id`, `docker_image` and `skip_scripts`. Read the server first, merge, write.
- On modern forks the admin route is `PUT /api/admin/servers/{id}/startup`; the classic application API may expose a different one. Trust the panel's own error messages over documentation.
- Eggs are edited through the admin API: `POST /api/admin/eggs`, `PUT /api/admin/eggs/{id}`, and the install script through `PUT /api/admin/eggs/{id}/scripts` with `{script_install, script_is_privileged, script_entry, script_container, copy_script_from}`. Some forks require `docker_images` as a plain string.

## Hard-won gotchas

- **Never probe unknown or destructive HTTP methods on a real server.** On one fork `DELETE /api/application/servers/{id}/power` returned 204 and *deleted the server*. If you must discover a route, use a non-existent id only when the fork validates ids first, or read the panel's JS bundle (`/assets/bundle.*.js` and its chunks) to see the real routes before calling anything.
- A 404 usually means the route does not exist on that fork; a 405 lists the supported methods (`MethodNotAllowedHttpException ... Supported methods: ...`). Read them, but do not act on them blindly.
- `POST .../power` returns 204 without a body. Poll `/resources` (`current_state`: `running`, `starting`, `offline`) to know the outcome.
- Console commands go to the live server console. Interactive programs (e.g. `psql`) keep state between commands; disable pagers (`\pset pager off`) and expect `--More--` prompts if you query wide tables.
- The logs endpoint is a ring buffer. Snapshot the line count before an action and diff afterwards to see only the new output.
- Panels behind Cloudflare work fine over HTTPS; timeouts are usually Wings or the node, not the API.
- Some panels are a React rewrite of the UI (routes like `/panel`, `/server/$id`) while keeping Pterodactyl-compatible APIs. Do not infer API routes from the UI URLs.
- Pagination: always pass `per_page` (often capped at 100) and walk pages until `data` is empty. Some keys get `403` on node/allocation listing even when server listing works.

## Safety checklist

1. Classify the task: metadata (application) vs runtime (client).
2. Verify which key you hold and whether it is IP-restricted.
3. Read and snapshot current state before writing (server attributes, environment, allocation).
4. Make the smallest change, then re-`GET` to verify it actually persisted.
5. For files, verify uploaded size/contents after writing.
6. Back up before destructive operations, and never call a delete/power route you have not confirmed.
