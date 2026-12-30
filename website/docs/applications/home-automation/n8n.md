---
title: "Nodemation (n8n)"
---

Homepage: [https://n8n.io](https://n8n.io)

Extendable workflow automation tool that enables you to connect anything to everything. More pragrmatically, it helps you interconnect API with each other to build your own information / work flows.

## Usage

Set `n8n_enabled: true` in your `inventories/<your_inventory>/group_vars/nas.yml` file.

n8n is secured by default, he user and password can be set with:

```yaml
    n8n_basic_auth_user: "<user name>"
    n8n_basic_auth_password: "<user password>"
```

The default for these is "n8n_user" and "n8n_change_me" respectively, it is recommended to change these.

n8n sets a `Secure` session cookie by default, which breaks login over plain HTTP. The role therefore defaults `n8n_secure_cookie: false` so the port can be used directly on the LAN. Set `n8n_secure_cookie: true` if you reach n8n over HTTPS through Traefik (`n8n_available_externally: true`).

n8n builds its public URLs (OAuth callbacks, webhook URLs, the MCP server's OAuth discovery documents) from an instance base URL that otherwise defaults to `http://localhost:5678`. The role sets `N8N_EDITOR_BASE_URL` and `N8N_WEBHOOK_URL` to `n8n_base_url`, which defaults to `http://<NAS IP>:<n8n_port>` and switches to `https://<n8n_hostname>.<ansible_nas_domain>` when `n8n_available_externally: true`. Set `n8n_base_url` explicitly if you reach n8n through another hostname.

To use the n8n MCP server from Claude Code and similar clients, point them at `http://<NAS IP>:<n8n_port>/mcp-server/http`. Over plain HTTP, authenticate with the MCP Server API key from n8n's MCP settings in an `Authorization: Bearer <key>` header: Claude Code's OAuth flow refuses to send tokens to a non-HTTPS endpoint other than localhost. Over HTTPS (`n8n_available_externally: true`), OAuth login works as is. Clients fail with `ECONNREFUSED` if `n8n_base_url` does not match an address the client can actually reach, because discovery then redirects them to `localhost:5678`.
