<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=30&duration=3000&pause=1000&color=5B8DDB&center=true&vCenter=true&width=600&height=50&lines=vmd1+lab;k3s+across+three+countries;GitOps+with+Flux;Home-grown+edge+platform" alt="vmd1 lab">
</p>

<p align="center">
  A self-hosted homelab: a <b>k3s</b> cluster reconciled by <b>FluxCD</b>, with edge nodes running their own OS image.
</p>

<p align="center">
  <a href="https://vmd1.dev/"><img src="https://img.shields.io/badge/vmd1.dev-5B8DDB?style=flat&logo=astro&logoColor=white" alt="Website"></a>
  <a href="https://vmd1.dev/k3s/"><img src="https://img.shields.io/badge/Blog_series-FFA500?style=flat&logo=rss&logoColor=white" alt="Blog series"></a>
  <a href="https://github.com/vmd1"><img src="https://img.shields.io/badge/@vmd1-24283E?style=flat&logo=github&logoColor=white" alt="vmd1 on GitHub"></a>
</p>

## Platform

<table>
<tr>
<td width="50%" valign="top">

### [Kubernetes](https://github.com/vmd1-lab/kubernetes)

The manifests behind a self-hosted cluster that spans three countries, reconciled by FluxCD.

<a href="https://github.com/vmd1-lab/kubernetes/commits"><img src="https://img.shields.io/github/last-commit/vmd1-lab/kubernetes?style=flat" alt="Last commit"></a> <img src="https://img.shields.io/badge/k3s-FFC61C?style=flat&logo=k3s&logoColor=black" alt="k3s"> <img src="https://img.shields.io/badge/Flux-5468FF?style=flat&logo=flux&logoColor=white" alt="Flux"> <img src="https://img.shields.io/badge/Traefik-24A1C1?style=flat&logo=traefikproxy&logoColor=white" alt="Traefik">

<a href="https://github.com/vmd1-lab/kubernetes">Code</a> · <a href="https://vmd1.dev/k3s/">Blog series</a>

</td>
<td width="50%" valign="top">

### [Edge node image](https://github.com/vmd1-lab/edge-node-image)

A read-only Debian 13 image for 1 GB edge nodes, with A/B updates and a node agent.

<a href="https://github.com/vmd1-lab/edge-node-image/commits"><img src="https://img.shields.io/github/last-commit/vmd1-lab/edge-node-image?style=flat" alt="Last commit"></a> <img src="https://img.shields.io/badge/Debian-A81D33?style=flat&logo=debian&logoColor=white" alt="Debian"> <img src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white" alt="Go">

<a href="https://github.com/vmd1-lab/edge-node-image">Code</a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [vmd1 CLI](https://github.com/vmd1-lab/cli)

One command-line tool for the homelab, built from modules.

<a href="https://github.com/vmd1-lab/cli/commits"><img src="https://img.shields.io/github/last-commit/vmd1-lab/cli?style=flat" alt="Last commit"></a> <img src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white" alt="Go">

<a href="https://github.com/vmd1-lab/cli">Code</a>

</td>
<td width="50%" valign="top">

### [vmd1 CA](https://github.com/vmd1-lab/ca)

A personal certification authority for TLS, mTLS, SSH and artifact signing.

<a href="https://github.com/vmd1-lab/ca/commits"><img src="https://img.shields.io/github/last-commit/vmd1-lab/ca?style=flat" alt="Last commit"></a> <img src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white" alt="Go">

<a href="https://github.com/vmd1-lab/ca">Code</a>

</td>
</tr>
</table>

## Services and web

| Repo | What it is |
|---|---|
| [mail-worker](https://github.com/vmd1-lab/mail-worker) | Cloudflare Email Worker for rule-based forwarding, with an admin UI |
| [cdn](https://github.com/vmd1-lab/cdn) | Static assets for various projects, served by Cloudflare |
| [error-pages](https://github.com/vmd1-lab/error-pages) | Error pages for the Traefik edge |
| [router-console](https://github.com/vmd1-lab/router-console) | A local admin UI for a home router's own API |

## Toolbox

<p align="center">
  <img src="https://devicons.io/devicons/icons/kubernetes.svg" alt="Kubernetes" title="Kubernetes" height="40">
  &nbsp;
  <img src="https://devicons.io/devicons/icons/flux.svg" alt="Flux" title="Flux" height="40">
  &nbsp;
  <img src="https://cdn.simpleicons.org/traefikproxy/24A1C1" alt="Traefik" title="Traefik" height="40">
  &nbsp;
  <img src="https://devicons.io/devicons/icons/docker-icon.svg" alt="Docker" title="Docker" height="40">
  &nbsp;
  <img src="https://devicons.io/devicons/icons/cloudflare-icon.svg" alt="Cloudflare" title="Cloudflare" height="40">
  &nbsp;
  <img src="https://cdn.simpleicons.org/tailscale/888888" alt="Tailscale" title="Tailscale" height="40">
  &nbsp;
  <img src="https://devicons.io/devicons/icons/grafana.svg" alt="Grafana" title="Grafana" height="40">
  &nbsp;
  <img src="https://devicons.io/devicons/icons/postgresql.svg" alt="PostgreSQL" title="PostgreSQL" height="40">
  &nbsp;
  <img src="https://devicons.io/devicons/icons/redis.svg" alt="Redis" title="Redis" height="40">
  &nbsp;
  <img src="https://devicons.io/devicons/icons/debian.svg" alt="Debian" title="Debian" height="40">
  &nbsp;
  <img src="https://devicons.io/devicons/icons/go.svg" alt="Go" title="Go" height="40">
  &nbsp;
  <img src="https://devicons.io/devicons/icons/python.svg" alt="Python" title="Python" height="40">
</p>

<p align="center">
  <sub>The main infrastructure repo is private; <a href="https://github.com/vmd1-lab/kubernetes">kubernetes</a> mirrors its manifests with sensitive details removed.</sub>
</p>
