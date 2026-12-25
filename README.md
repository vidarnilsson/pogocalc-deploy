# pogocalc-deploy

The Helm chart for [pogocalc](https://github.com/vidarnilsson/pogocalc) and
[pogocalc-frontend](https://github.com/vidarnilsson/pogocalc-frontend). The
frontend is off until `frontend.enabled` is set in `chart/values.yaml`.

`chart/` is deployed by Argo CD into the namespace `pogocalc`. It needs the
CloudNativePG and Sealed Secrets operators, and Traefik.

The app answers on every name in `ingress.hosts` (`values.yaml`), all routed to the
same Service. `api.pogocalc.app` is the address to use; `pogocalc.vinlaro.com` stays
until every installed Shortcut has been updated, since each one has its address
inside it. The frontend lives on `pogocalc.app`, set as `frontend.host`, so it is not listed here.
The app itself has no host settings: it has no CORS rules, cookies or absolute URLs
(the only link it prints is to `https://pogocalc.app`, in the out-of-date message).
Adding a name means adding it to the list and making sure traffic for it reaches the
cluster; the list rejects an empty entry, which would match every hostname.

1. Run `scripts/seal-secrets.sh <sealed-secrets-cert.pem>` and commit the two
   files it writes. They only work in this cluster and namespace. It asks for the
   Grafana admin password and generates the database one. Running it again
   changes both, so then restart Grafana:
   `kubectl -n pogocalc rollout restart deployment/grafana`.
2. Point an Argo CD application at `chart/`.

Grafana is public at the `grafana.host` value and requires a login.
There are no database backups yet.
