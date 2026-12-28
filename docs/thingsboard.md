# ThingsBoard

IoT platform (Community Edition, monolith `tb-node`) — UI, MQTT, CoAP transports
in one pod. Database is DigitalOcean-managed PostgreSQL via ExternalSecret
(`thingsboard-db-creds` synced from OpenBao `clusters/thingsboard`).

## Exposure model

| Plane | Endpoint | Path |
|---|---|---|
| UI / REST | `https://thingsboard.hnatekmar.xyz` | Kong ingress (8080) |
| **MQTT over TLS** | `thingsboard.hnatekmar.xyz:8883` | **direct pod bind via hostNetwork** |
| MQTT plaintext | `:1883` | node-bound; **firewall-close externally**, TLS-only discipline |

## MQTT TLS

ThingsBoard **terminates MQTT TLS natively** on 8883 — no proxy hop:

- `cert-manager` `Certificate` (`argocd/thingsboard/certificate.yaml`, issuer
  `letsencrypt-prod`, HTTP-01 solved by Kong for the already-live host) writes
  secret `thingsboard-mqtt-tls`.
- The Deployment mounts it at `/certs` and wires `MQTT_SSL_*` PEM env vars
  (paths `tls.crt` / `tls.key`).
- Live reload (`tb-node >= 4.2.2.2`): TB polls the PEM at `/certs` every 60 s
  (`TB_TRANSPORT_SSL_CERTIFICATE_RELOAD_ENABLED`, default on) and rebuilds the
  MQTT SSL context — renewal is a **no-op operationally**: no restarts, no
  redeploy, no hooks. 4.2.0 read the PEM only at startup; see *Cert renewal*.
- Mount deliberately **not** `subPath`, so kubelet syncs renewed secret content.

Devices authenticate with their access token as the MQTT username; the cert
covers confidentiality only. Trust anchor = ISRG root (LE) — already present in
device OS/SDK trust stores, nothing to distribute.

## Cert renewal

cert-manager renews `thingsboard-mqtt-tls` ~30 days before expiry; kubelet
swaps the files under `/certs` within about a minute. Whether the running node
picks the new cert up depends on its version:

| tb-node | after the secret rotates |
|---|---|
| < 4.2.2.2 (incl. 4.2.0) | keeps the old cert until the pod restarts |
| >= 4.2.2.2 | reloads within 60 s, no restart |

On 4.2.0 the 2026-11-11 renewal never reached the listener: the pod kept
serving the 2026-09-12 cert and MQTT TLS broke on 2026-12-11 when that one
expired, while `kubectl -n thingsboard get certificate thingsboard-mqtt` still
reported `Ready` — the Certificate object tracks the secret, not the process.
Recreating the pod was the fix; on < 4.2.2.2 a restart is the only way to pick
up a renewed cert (`kubectl -n thingsboard delete pod -l app.kubernetes.io/name=thingsboard`,
a `rollout restart` is reverted by ArgoCD selfHeal).

Compare what the listener serves with what the secret holds:

```bash
openssl s_client -connect 88.198.65.246:8883 -servername thingsboard.hnatekmar.xyz </dev/null 2>/dev/null \
  | openssl x509 -noout -serial -enddate
kubectl -n thingsboard get secret thingsboard-mqtt-tls -o jsonpath='{.data.tls\.crt}' | base64 -d \
  | openssl x509 -noout -serial -enddate
```

## Verification

```bash
# cert ready?
kubectl -n thingsboard get certificate thingsboard-mqtt

# TLS handshake with SAN check
openssl s_client -connect <node-ip>:8883 -servername thingsboard.hnatekmar.xyz </dev/null

# end-to-end publish (device token as username)
mosquitto_pub -h thingsboard.hnatekmar.xyz -p 8883 -u "$ACCESS_TOKEN" \
  -t v1/devices/me/telemetry -m '{"temperature":23.7}'
```

The UI connectivity widget (Devices → check connection) also prints ready-made
MQTTS commands (`DEVICE_CONNECTIVITY_MQTTS_ENABLED`).

## Upgrades

Release policy: moving within a release line (MAINTENANCE/PATCH) needs no
upgrade script **when coming from 4.2.1 or later** — the new node applies the
DB changes on startup. Coming from **4.2.0** the upgrade script must run once
with the node stopped; running it against an already upgraded DB aborts
harmlessly with `database version ... is not supported for upgrade`. A new
release line (4.3.x) always needs the script, with TB stopped.

4.2.0 → 4.2.2.9 therefore takes a maintenance window:

```bash
# 1. Freeze the app-of-apps — otherwise selfHeal scales TB back up
kubectl -n argocd patch application init --type merge -p '{"spec":{"syncPolicy":{"automated":null}}}'

# 2. Stop the old node
kubectl -n thingsboard scale deployment thingsboard --replicas=0

# 3. One-shot DB upgrade with the target image (UPGRADE_TB=true entrypoint path)
kubectl apply -f - <<'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: thingsboard-upgrade
  namespace: thingsboard
spec:
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
        - key: node-role.kubernetes.io/master
          operator: Exists
          effect: NoSchedule
      containers:
        - name: upgrade
          image: thingsboard/tb-node:4.2.2.9
          env:
            - name: UPGRADE_TB
              value: "true"
            - name: SPRING_DATASOURCE_URL
              valueFrom:
                secretKeyRef:
                  name: thingsboard-db-creds
                  key: url
            - name: SPRING_DATASOURCE_USERNAME
              valueFrom:
                secretKeyRef:
                  name: thingsboard-db-creds
                  key: username
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: thingsboard-db-creds
                  key: password
EOF
kubectl -n thingsboard wait --for=condition=complete job/thingsboard-upgrade --timeout=20m
kubectl -n thingsboard logs job/thingsboard-upgrade | tail -3   # Upgrade finished successfully!
kubectl -n thingsboard delete job thingsboard-upgrade

# 4. Merge the image bump, then hand the app back to ArgoCD
kubectl -n argocd patch application init --type merge -p '{"spec":{"syncPolicy":{"automated":{"prune":true,"selfHeal":true}}}}'
```

## Firewall / operator notes

- Hetzner Cloud firewall: allow TCP **8883**; close **1883** once devices moved.
- `hostNetwork: true` means the pod binds node ports directly — keep 8883 free
  on the node (a DaemonSet or stray listener that takes 8883 surfaces as a pod
  restart-loop). `strategy: Recreate` keeps a rollout from racing the old pod
  for the same ports.

## Follow-ups (not in this change)

- Next release line: `4.2.2.9 → 4.3.x` (needs the upgrade script again, see Upgrades).
- Resources + probes on the Deployment (AGENTS.md asks for them on prod workloads).
- Optional: dedicated `mqtt.hnatekmar.xyz` name if UI/ingress host ever migrates.
