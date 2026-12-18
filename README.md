<p align="center">
  <img src="docs/images/logo-services.svg" alt="K3s high-availability cluster, deployed with Ansible" width="168">
</p>

<h1 align="center">K3s Cluster</h1>

<p align="center">
  A production-grade K3s cluster on Linux VMs, built by Ansible:<br>
  three servers, five agents, one command from bare Ubuntu to GitOps.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Ubuntu-LTS-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu LTS">
  <img src="https://img.shields.io/badge/K3s-v1.34.13-FFC61C?logo=k3s&logoColor=black" alt="K3s v1.34.13">
  <img src="https://img.shields.io/badge/Ansible-%E2%89%A5%202.22.1-EE0000?logo=ansible&logoColor=white" alt="Ansible 2.22.1 or later">
  <img src="https://img.shields.io/badge/Helm-v3-0F1689?logo=helm&logoColor=white" alt="Helm v3">
  <img src="https://img.shields.io/badge/Cilium-v1.20.5-F8C517?logo=cilium&logoColor=black" alt="Cilium v1.20.5">
  <img src="https://img.shields.io/badge/arch-amd64-4A5568" alt="amd64">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-BSD%203--Clause-blue.svg?logo=opensourceinitiative&logoColor=white" alt="License: BSD 3-Clause"></a>
</p>

<p align="center">
  <a href="#architecture">Architecture</a>
  ·
  <a href="#the-stack">Stack</a>
  ·
  <a href="#playbooks">Playbooks</a>
  ·
  <a href="#getting-started">Getting started</a>
  ·
  <a href="#configuration">Configuration</a>
  ·
  <a href="#limits">Limits</a>
</p>

<br>

Eight Ubuntu virtual machines, one virtual IP, and one playbook. This
repository turns plain VMs into a highly available Kubernetes cluster: an
embedded `etcd` control plane behind HAProxy and Keepalived, eBPF networking
with Cilium, replicated storage with Longhorn, TLS from Let's Encrypt,
metrics and logs with VictoriaMetrics and VictoriaLogs, and Argo CD for
everything deployed after that.

It is a fork of [AXIVO K3s Cluster](https://github.com/axivo/k3s-cluster),
which targets Raspberry Pi 5 hardware (ARM64). This fork moves it to Linux
virtual machines on **amd64** and updates every tool and chart to the
latest versions that are compatible with each other.

## What changed in this fork

| Change | Detail |
|---|---|
| ARM64 to amd64 | Every downloaded binary (`k3s`, `argocd`, `cmctl`, `cilium`, `hubble`, `kubepug`, `longhornctl`) now uses its `amd64` build. The hardware check expects `x86_64` and `KVM Virtual Machine`. |
| No USB storage | The Raspberry Pi USB storage step (`cluster_vars.device.enabled`) is off. Longhorn uses the VM disk. |
| Network | The API VIP is `192.168.1.10`. The Cilium LoadBalancer pool is `192.168.1.20` to `192.168.1.100`. |
| Version bumps | K3s, Cilium, Argo CD, cert-manager, Longhorn and the other charts and CLIs were updated. Each one was checked against its dependencies (see below). |
| Compatibility fixes | Gateway API is pinned to v1.6.3, the version Cilium v1.20 supports. Longhorn upgrades in one step to v1.12.1. The `deploymentStrategy` key that Argo CD chart v10 no longer accepts was removed. Helm stays on v3 (`3.22.0-1`, the newest v3 in the Buildkite apt repository). |

## Architecture

```mermaid
flowchart TB
    op([Operator<br>ansible-playbook]) -->|SSH| servers & agents
    vip{{VIP 192.168.1.10:6443<br>HAProxy + Keepalived}}
    subgraph servers [Control plane: embedded etcd]
        apollo[apollo] ~~~ boreas[boreas] ~~~ cerus[cerus]
    end
    subgraph agents [Workers]
        chaos[chaos] ~~~ crios[crios] ~~~ helios[helios] ~~~ hermes[hermes] ~~~ hypnos[hypnos]
    end
    vip --> servers
    agents --> vip
    servers --- net
    agents --- net
    subgraph net [Platform]
        direction LR
        cilium[Cilium<br>eBPF, Gateway API,<br>L2 LB 192.168.1.20-100] --- dns[CoreDNS<br>ExternalDNS] --- tls[cert-manager] --- lh[Longhorn] --- obs[VictoriaMetrics<br>VictoriaLogs<br>Grafana] --- argo[Argo CD] --- kured[Kured]
    end
```

The **control plane** runs on three servers with embedded `etcd`, so it
keeps working when one of them goes down. HAProxy and Keepalived on each node
hold one virtual IP for the Kubernetes API. Agents and `kubectl` always talk
to that VIP, never to a single server. The servers are tainted, so workloads
run on the five agents.

**Cilium** replaces `kube-proxy`. It does the service load balancing in eBPF,
announces LoadBalancer IPs over L2 from its own pool, and handles ingress
through the Gateway API. Hubble shows the network flows.

Everything after the base system is a **Helm chart** that Ansible installs
from a template (`roles/<role>/templates/values.j2`). After the install,
Argo CD takes over application delivery.

## The stack

| Layer | Component | Role | Version |
|---|---|---|---|
| OS | Ubuntu LTS | Users, firewall, kernel settings, Postfix relay | `cluster` |
| Kubernetes | K3s | Server and agent, embedded `etcd` | v1.34.13+k3s1 |
| API load balancer | HAProxy + Keepalived | VIP for the Kubernetes API | `k3s` |
| Packages | Helm + `helm-diff` | Chart installs and upgrade diffs | v3.22.0-1 / v3.15.16 |
| CNI | Cilium + Hubble | eBPF networking, network policies, L2 LoadBalancer | v1.20.5 |
| Ingress | Gateway API CRDs | Gateways and routes for Cilium | v1.6.3 |
| DNS | CoreDNS | Cluster DNS | chart v1.50.8 |
| DNS | ExternalDNS | DNS records in Cloudflare | chart v1.24.0 |
| TLS | cert-manager | ACME certificates from Let's Encrypt | v1.21.3 |
| Storage | Longhorn | Replicated block storage, backups | v1.12.1 |
| Metrics | Metrics Server | Resource metrics for HPA and VPA | chart v3.14.0 |
| Metrics | VictoriaMetrics k8s stack | Metrics, alerting, Grafana, node exporter | chart v0.100.1 |
| Logs | VictoriaLogs + Vector | Central logs | chart v0.13.14 |
| GitOps | Argo CD (redis-ha) | Declarative application delivery | chart v10.20.6, CLI v3.6.4 |
| Maintenance | Kured | Reboots one node at a time after kernel updates | chart v6.1.0 |

The versions are set in each role's `defaults/main.yaml`. Renovate keeps
them up to date (`.github/renovate.json5`).

## Playbooks

| Playbook | What it does |
|---|---|
| `provisioning.yaml` | Base system, then the load balancer, then K3s and Helm, then every chart. Nodes join in batches of 1, 2 and 5, so the first server forms the cluster before the others join it. |
| `validation.yaml` | Checks every role after a deployment |
| `upgrade.yaml` | Upgrades the roles you choose with `--tags` |
| `reset.yaml` | Removes the cluster from every node |
| `vault.yaml` | Lists the encrypted variables, encrypts a new one, or changes the vault password |

Tags scope a run. `provisioning.yaml` accepts the play tags `cluster`,
`kubernetes` and `charts`. `upgrade.yaml` and `validation.yaml` accept one tag
per role: `argo-cd`, `cert-manager`, `cilium`, `cluster`, `coredns`,
`external-dns`, `helm`, `k3s`, `kured`, `longhorn`, `metrics-server`,
`victoria-logs`, `victoria-metrics`. A playbook rejects any other tag before
it touches a host.

## Getting started

You need eight Ubuntu LTS VMs on amd64 that can reach each other on one
network, SSH access with a sudo user, and Ansible 2.22.1 or later on your
workstation.

```bash
git clone https://github.com/MohamedYassineAbid/k3s-cluster.git
cd k3s-cluster
ansible-galaxy collection install -r collections/requirements.yaml
```

1. Put your hostnames in `inventory/cluster/hosts.yaml`: the three control
   plane nodes under `server`, the workers under `agent`.
2. Set `ansible_user` and the credentials in
   `inventory/cluster/group_vars/all.yaml`. Encrypt each secret with
   `ansible-playbook vault.yaml`.
3. Check the network values against your network (see
   [Configuration](#configuration)).

Then deploy, check and upgrade:

```bash
ansible-playbook --ask-vault-pass provisioning.yaml
ansible-playbook --ask-vault-pass validation.yaml
ansible-playbook --ask-vault-pass upgrade.yaml --tags cilium,longhorn
```

When the run ends, `~/.kube/config` on your workstation points at the VIP.

<details>
<summary>Run one part only</summary>

```bash
ansible-playbook --ask-vault-pass provisioning.yaml --tags cluster      # OS only
ansible-playbook --ask-vault-pass provisioning.yaml --tags kubernetes   # load balancer, Helm, K3s
ansible-playbook --ask-vault-pass provisioning.yaml --tags charts       # Helm charts only
```

</details>

## Configuration

The values that depend on your VMs and your network:

| File | Key | Default | Purpose |
|---|---|---|---|
| `roles/k3s/defaults/main.yaml` | `server.api.host`, `cluster.tls_san` | `192.168.1.10` | The API VIP. It must be a free address. |
| `roles/k3s/defaults/main.yaml` | `network.interface` | `eth0` | The VM network interface. Check it with `ip link show` (often `ens18`, `ens3` or `ens192`). |
| `roles/cilium/defaults/main.yaml` | `ip_pool.blocks.start`, `stop` | `192.168.1.20` to `.100` | LoadBalancer IPs. Keep this range out of your DHCP scope. |
| `roles/cluster/defaults/main.yaml` | `hardware.product` | `KVM Virtual Machine` | Must match `lshw -class system -quiet` on the VMs |
| `roles/cluster/defaults/main.yaml` | `hardware.architecture` | `x86_64` | CPU architecture |
| `inventory/cluster/group_vars/all.yaml` | `global_map.credentials.*` | vault-encrypted | Argo CD, Postfix, Cloudflare, Slack, Longhorn backup, Grafana |

**Never commit a secret in plain text.** Encrypt it with Ansible Vault.

## Layout

| Path | Contents |
|---|---|
| [`inventory/cluster/`](inventory/cluster/) | Hosts and global variables, secrets encrypted with Vault |
| [`roles/`](roles/) | One role per component, each with `defaults/`, `tasks/` and `templates/values.j2`. See [roles/README.md](roles/README.md). |
| [`collections/`](collections/) | Required Ansible collections |
| [`.github/`](.github/) | Renovate, issue templates and the release workflow (Node.js actions) |
| `*.yaml` | The playbooks |

## Limits

- `hardware.product` must match exactly what the VMs report. Proxmox and
  QEMU often report `Standard PC (i440FX + PIIX, 1996)`. If it does not match,
  Ansible skips the hardware tasks without an error.
- Helm stays on v3. The Buildkite apt repository has no v3 build newer than
  `3.22.0-1`, and the roles have not been tested with Helm v4.
- ExternalDNS and the ACME DNS challenge use Cloudflare. Any other provider
  needs changes to the templates.
- The inventory has eight nodes. With fewer than three servers the control
  plane cannot survive the loss of one.

## Credits

Built on [AXIVO K3s Cluster](https://github.com/axivo/k3s-cluster) by
AXIVO. Its [wiki](https://axivo.com/k3s-cluster) documents every role and
variable in detail. This fork, for amd64 VMs, is by Mohamed Yassine Abid.
Released under the [BSD 3-Clause License](LICENSE).
