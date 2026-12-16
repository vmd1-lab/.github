# vmd1 lab

A personal homelab: a k3s cluster reconciled by FluxCD, with a small fleet of edge nodes running their own OS image.

## Platform

| Repo | What it is |
|---|---|
| [kubernetes](https://github.com/vmd1-lab/kubernetes) | Public mirror of the cluster's Kubernetes manifests |
| [edge-node-image](https://github.com/vmd1-lab/edge-node-image) | Read-only Debian 13 image for the edge nodes, with A/B updates and a node agent |
| [cli](https://github.com/vmd1-lab/cli) | `vmd1`, one command-line tool for the homelab |
| [ca](https://github.com/vmd1-lab/ca) | Personal certification authority for TLS, mTLS, SSH and artifact signing |

## Services and web

| Repo | What it is |
|---|---|
| [mail-worker](https://github.com/vmd1-lab/mail-worker) | Cloudflare Email Worker for rule-based forwarding, with an admin UI |
| [cdn](https://github.com/vmd1-lab/cdn) | Static assets for various projects, served by Cloudflare |
| [error-pages](https://github.com/vmd1-lab/error-pages) | Error pages for the Traefik edge |
| [router-console](https://github.com/vmd1-lab/router-console) | A local admin UI for a home router's own API |

The main infrastructure repo is private; [kubernetes](https://github.com/vmd1-lab/kubernetes) mirrors its manifests with sensitive details removed.
