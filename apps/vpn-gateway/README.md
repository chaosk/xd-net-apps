# vpn-gateway

[pod-gateway](https://github.com/angelnu/pod-gateway) + Gluetun routes pod traffic through a VPN. The [gateway-admission-controller](https://github.com/angelnu/gateway-admision-controller) webhook injects init/sidecar into matching pods.

## Per-pod opt-in

- Webhook runs only in namespaces labeled **`allows-vpn-gateway: "true"`** (never on **`vpn-gateway`**).
- **`gatewayDefault: false`** — pods without the label are unchanged.
- Label pod template: **`vpn-gateway: "true"`** (ES/Redis stay off VPN).

```text
tubearchivist / bgutil (vpn-gateway=true)
  → VXLAN → vpn-gateway-pod-gateway-main.vpn-gateway.svc → Gluetun → VPN

qbittorrent (vpn-gateway=true)
  → same path (torrent client egress only)

jdownloader (vpn-gateway=true)
  → same path (hoster / HTTP downloads)

bitmagnet (vpn-gateway=true)
  → same path (DHT and torrent egress; Postgres stays in-cluster via bitmagnet-db-rw)

archivist-es / archivist-redis (no label)
  → normal cluster routing
```

Helm release **`vpn-gateway`** (`angelnu-charts/pod-gateway`) via `kustomization.yaml` (`kubectl kustomize --enable-helm`). VPN credentials: `secrets/vpn-gateway.yaml` → Secret **`vpn-gateway`** in namespace **`vpn-gateway`**.

## Setup

1. SOPS-encrypt `secrets/vpn-gateway.yaml`, sync **platform-secrets**
2. `kubectl kustomize apps/vpn-gateway --enable-helm | kubectl apply -f -`
3. Recreate opted-in pods (e.g. `kubectl apply -k apps/tubearchivist`, `kubectl apply` for qBittorrent) with **`vpn-gateway: "true"`** on the pod template

## Tunnel health → Ready

Gluetun exposes a local HTTP health server (200 = tunnel OK, 500 = healthcheck failing). A **readinessProbe** runs `/gluetun-entrypoint healthcheck` inside the container so a dead WireGuard path marks the gateway pod NotReady (available replicas drop). That drives **`VpnGatewayDown`** in `apps/monitoring`.

Do **not** use kubelet `httpGet` against the pod IP for this: Gluetun’s firewall typically times out node→pod probes to `:9999` even when `http://127.0.0.1:9999/` is healthy inside the container.

Gluetun may still log “restarting VPN because it failed to pass the healthcheck” while NotReady; that is expected until the provider path recovers.

## Verify

```bash
kubectl get pods -n vpn-gateway -o wide
kubectl get pods -n tubearchivist -o wide

# Local health (200 when tunnel OK; 500 while Gluetun's healthcheck is failing)
kubectl exec -n vpn-gateway deploy/vpn-gateway-pod-gateway-main -c gluetun -- \
  wget -qO- -S http://127.0.0.1:9999/ 2>&1 | head
# Same check the readinessProbe runs (exit 0 = Ready path)
kubectl exec -n vpn-gateway deploy/vpn-gateway-pod-gateway-main -c gluetun -- \
  /gluetun-entrypoint healthcheck; echo exit:$?

kubectl exec -n tubearchivist deploy/tubearchivist -c tubearchivist -- wget -qO- https://api.ipify.org
kubectl exec -n tubearchivist deploy/archivist-es -- wget -qO- https://api.ipify.org
```

After changing `values-pod-gateway.yaml` or the VPN secret:  
`kubectl rollout restart deployment -n vpn-gateway -l app.kubernetes.io/instance=vpn-gateway`

## Cluster DNS from VPN pods

Routed pods use gateway dnsmasq (`172.16.0.1`). `cluster.local` queries must be forwarded to **CoreDNS**, not Gluetun/VPN DNS. Set **`DNS_LOCAL_SERVER`** in `values-pod-gateway.yaml` to your kube-dns ClusterIP, and **`FIREWALL_OUTBOUND_SUBNETS`** on Gluetun so the gateway can reach Service/Pod networks.

`DNS_LOCAL_CIDRS` also forwards `local`. dnsmasq 2.93 sends its DNSSEC DS query for `cluster.local` to CoreDNS and returns SERVFAIL for every cluster name. With `local` forwarded, it stops at the parent zone and treats cluster names as unsigned, as 2.92 did. Public names are still validated. dnsmasq reads its config only at startup, so restart `deploy/vpn-gateway-pod-gateway-main` after changing this.

pod-gateway is pinned to a `dev` digest in `values-pod-gateway.yaml`. Release `v1.13.0` only trusts KSK-2017, and the root DNSKEY set is signed by KSK-2024, so that image returns SERVFAIL for signed names. The same tag is injected into client init containers and sidecars. Image updater does not track this image, because `~v1` would replace the pin with `v1.13.0`.

```bash
kubectl get svc -n kube-system -l k8s-app=kube-dns -o jsonpath='{.items[0].spec.clusterIP}{"\n"}'
kubectl exec -n tubearchivist deploy/tubearchivist -c tubearchivist -- getent hosts archivist-redis.tubearchivist.svc.cluster.local
```

## Verify VPN egress

Routed pods have no IPv6 default route; use **IPv4** when testing public egress:

```bash
kubectl exec -n tubearchivist deploy/tubearchivist -c tubearchivist -- curl -4 -sS --max-time 15 https://api.ipify.org
kubectl exec -n tubearchivist deploy/archivist-es -- curl -4 -sS --max-time 15 https://api.ipify.org
```

The first command prints the VPN exit IP; the second prints the cluster/home IP.

## Add another VPN-routed pod

1. Label the namespace **`allows-vpn-gateway: "true"`** and add it under **`routed_namespaces`** in `values-pod-gateway.yaml`.
2. Add **`vpn-gateway: "true"`** to the pod template labels.
3. Re-apply vpn-gateway and recreate the pod.
