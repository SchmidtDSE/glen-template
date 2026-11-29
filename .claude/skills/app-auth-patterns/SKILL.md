---
name: app-auth-patterns
description: How GLEN apps on NRP are protected and keep keys out of browsers. Use before putting an app behind a password or sign-in, adding or removing a user, rotating a password, adding chat or private data to a protected app, or when a protected app's chat, MCP or tile requests fail with 401 or 403.
metadata:
  author: boettiger-lab
  version: "2.0"
---

# Auth patterns for GLEN apps

Protection lives in each app's own nginx, built from the shared snippets in `nginx/`
(see `nginx/README.md`), never in HAProxy annotations. Secrets live in Kubernetes Secrets,
never in git, `config.json` or the browser. glen-ops `APPS.md` records which pattern each
app uses.

| Need | Pattern | Apps |
|---|---|---|
| A few people, quick to share | Shared password: `auth-basic.conf` + `llm-token.conf` | bosl-high-seas-private, tpl-internal, naturetrace |
| Named people with Google accounts | oauth2-proxy with an email allowlist, as a separate `<app>-auth` Deployment in front; `llm-private.conf` | coasts, cacao-internal, wallacea-internal, wyoming |
| Named people on Microsoft 365 | oauth2-proxy with Entra ID (planned, not built; one instance serves one provider) | none |

## Shared password

- Include `auth-basic.conf` and `llm-token.conf` (in place of `llm.conf`), mount the
  htpasswd Secret at `/etc/nginx/auth`, and set `AUTH_REALM`.
- `render.sh` derives `APP_TOKEN` from the htpasswd file. Put `'${APP_TOKEN}'` in
  `CONFIG_JSON_VARS` and `"llm_api_key": "${APP_TOKEN}"` in the config, so only someone who
  logged in can read it. The chat sends it as its bearer, which replaces the saved password
  on `/api/llm/`.
- Create or rotate the password, then restart, because `APP_TOKEN` changes with the file:
  ```bash
  PP=$(python3 -c "import secrets; print(secrets.token_urlsafe(12))")
  kubectl -n <ns> create secret generic <app>-htpasswd \
    --from-literal=htpasswd="<user>:$(openssl passwd -apr1 "$PP")" --dry-run=client -o yaml | kubectl apply -f -
  kubectl -n <ns> rollout restart deployment/<app>
  ```
  Carl shares the password himself. Open tabs get 403 on chat until reloaded.
- Check: `/` returns 401, `/health` 200, and `/api/llm/models` 403 without the token.

## Google sign-in

The ingress points at the `<app>-auth` oauth2-proxy Service, which forwards to the app.
The allowlist is `--authenticated-emails-file` in a ConfigMap; add a user by editing it,
applying, and restarting `<app>-auth`. A listed address needs a Google account: staff of
organisations on Microsoft 365 can register their work address with Google.

## Keys and private data

- **LLM:** the page calls its relative `/api/llm`; nginx adds `PROXY_KEY` and relays to
  the namespace's open-llm-proxy. Protected apps use the private-tier key.
- **MCP:** the page calls `/api/mcp`; nginx adds `MCP_AUTH_TOKEN` and strips the browser's
  `Authorization`. Public data goes to the namespace's shared geo-query server.
- **Private buckets:** a private app gets its own geo-query replica (`tpl-mcp`,
  `wallacea-mcp`, `cacao-mcp`, `wyoming-mcp`). Its read-only key lives only in the
  replica's env as a scoped DuckDB secret, so no request carries credentials. A
  containment NetworkPolicy admits only the app's pods. Private tiles come from an rclone
  sidecar at `/tiles/`.
- **Private page content:** clone a private repo with a read-only deploy key in the init
  container (naturetrace, wallacea-internal). NRP forbids code and data in ConfigMaps, so
  do not build new apps whose content is a generated ConfigMap; wyoming, tpl-internal,
  coasts and cacao-internal still do and should move.
- **Logs:** chat requests through open-llm-proxy are logged, including tool results. Check
  with Carl before routing licensed or partner data through a shared proxy.

When an app's auth changes, update its README and its row in glen-ops `APPS.md`. Never
write a password, token or key into a file, commit, PR or issue.
