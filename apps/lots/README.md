# LOTS

[LOTS](https://github.com/chaosk/lots) (`ghcr.io/chaosk/lots`), a web app for social deduction games, with LiveKit for voice and video. LOTS runs as one server, because each live game belongs to one process. So there is a single replica, and updates use `Recreate`. The database is the CloudNativePG cluster **`lots-db`**. [`SELF-HOSTING.md`](https://github.com/chaosk/lots/blob/main/SELF-HOSTING.md) in the LOTS repository describes every setting.

## Access

- Site: `https://lots.ecksd.ee` (Pangolin public resource, `NewtSite` **xd-net**).
- Voice signalling: `wss://lots-voice.ecksd.ee` (Pangolin public resource).
- Voice media: TCP **7881** and UDP **7882** on the Pangolin edge (`92.5.41.8`), as raw Pangolin resources in `publicresource-voice.yaml`. The edge opens these ports through `raw_tcp_ports` and `raw_udp_ports` in **xd-net** `pangolin-edge`. LiveKit advertises the edge IP to browsers through `NODE_IP` in `values.yaml`, so change it there if the edge IP changes.

There is no `*.net.ecksd.ee` route.

## Layout

| File | Purpose |
|------|---------|
| `kustomization.yaml` | Namespace, CNPG cluster, backups, Pangolin routes and resources, Helm chart. |
| `postgres.yaml` | CNPG cluster `lots-db` on `local-path`. |
| `backup.yaml` | Barman backups of `lots-db` to Garage. |
| `values.yaml` | LOTS (`lots`) and LiveKit (`lots-voice`) controllers, settings, probes, LiveKit config. |
| `httproute-pangolin.yaml` | **`lots.ecksd.ee`** and **`lots-voice.ecksd.ee`**, both with **`pangolin-operator/site-ref: xd-net`**. |
| `publicresource-voice.yaml` | Raw TCP 7881 and UDP 7882 Pangolin resources for LiveKit media. |

## Secrets

- **`secrets/lots-db.yaml`** holds the CNPG bootstrap (`username`, `password`; owner and database `lots`).
- **`secrets/lots.yaml`** is the app secret `lots`. It holds `DATABASE_URL` (its password must match `lots-db`), `LOTS_SMTP_URL`, `LOTS_DISCORD_CLIENT_ID`, `LOTS_DISCORD_CLIENT_SECRET`, `LOTS_LIVEKIT_SECRET` and `LIVEKIT_KEYS`.
- **`secrets/lots-cnpg-barman-s3.yaml`** lets WAL archiving reach Garage.

`LIVEKIT_KEYS` is `lots: <LOTS_LIVEKIT_SECRET>`, so both keys carry the same secret. Edit the files with `sops`, and **platform-secrets** syncs them.

LOTS refuses to start until `LOTS_SMTP_URL` is a real SMTP address, such as `smtps://user:password@smtp.forwardemail.net:465`. The sender is `LOTS_MAIL_FROM` in `values.yaml`. With both Discord values empty, the Discord button is hidden. To use Discord sign-in, add redirect **`https://lots.ecksd.ee/auth/discord/callback`** in the Discord application. No bot is needed.

LOTS trusts `X-Forwarded-For` only from the pod network (`LOTS_TRUSTED_PROXIES: 10.244.0.0/16`), because Pangolin's newt pod opens the connections.

`ghcr.io/chaosk/lots` must be a public package, since the cluster pulls GHCR images without a pull secret.

## Logs, traces and metrics

LOTS logs one JSON object a line (`LOTS_LOG_FORMAT: json`), which Alloy ships to Loki. The level is `info`; `RUST_LOG=debug` adds each database query. Spans go to Tempo over OTLP/HTTP at `http://tempo.monitoring.svc.cluster.local:4318` (`OTEL_EXPORTER_OTLP_ENDPOINT`). Metrics go to Prometheus's OTLP receiver (`OTEL_EXPORTER_OTLP_METRICS_ENDPOINT`, a full URL). These settings work only in releases after 0.1.0 ([chaosk/lots#25](https://github.com/chaosk/lots/pull/25)).

## First admin

The first person to sign in becomes the admin, so sign in yourself before you share the address.

## Image updates

**Argo CD Image Updater** tracks `ghcr.io/chaosk/lots` release tags (`0.1.0` and later) in `apps/argocd-image-updater/image-updater.yaml`. LiveKit is pinned to the version in LOTS's `compose.yaml`, so bump it by hand when LOTS does.
