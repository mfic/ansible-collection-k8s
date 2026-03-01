# Ansible Collection: mfic.k8s

Rolling maintenance roles for kubeadm Kubernetes clusters with Longhorn storage awareness.

## Roles

| Role | Description |
|------|-------------|
| `mfic.k8s.restart` | Rolling OS reboot of all nodes, one at a time |
| `mfic.k8s.update` | Rolling kubeadm upgrade with system update and optional reboot (reuses restart tasks) |

## Requirements

- Ansible >= 2.14
- kubeadm-managed Kubernetes cluster
- kubectl access from a control-plane node

## Installation

Via `requirements.yml`:

```yaml
collections:
  - name: mfic.k8s
    source: https://github.com/mfic/ansible-collection-k8s.git
    type: git
```

```bash
ansible-galaxy collection install -r requirements.yml
```

Or install directly:

```bash
ansible-galaxy collection install git+https://github.com/mfic/ansible-collection-k8s.git
```

## Usage

### Restart (rolling reboot)

```yaml
- name: Reboot worker nodes
  hosts: k8s_workers
  become: true
  serial: 1
  roles:
    - role: mfic.k8s.restart

- name: Reboot control-plane nodes
  hosts: k8s_control_plane
  become: true
  serial: 1
  roles:
    - role: mfic.k8s.restart
```

### Update (rolling upgrade)

```yaml
- name: Upgrade control-plane nodes
  hosts: k8s_control_plane
  become: true
  serial: 1
  vars:
    k8s_target_version: "1.33.1"
  roles:
    - role: mfic.k8s.update

- name: Upgrade worker nodes
  hosts: k8s_workers
  become: true
  serial: 1
  vars:
    k8s_target_version: "1.33.1"
  roles:
    - role: mfic.k8s.update
```

**Important play settings:**

- `serial: 1` — process one node at a time
- Control-plane nodes first for upgrades, workers first for restarts

## Role Variables

### mfic.k8s.restart

| Variable | Default | Description |
|----------|---------|-------------|
| `k8s_restart_kubectl_host` | First control-plane node | Host to delegate kubectl commands to |
| `k8s_restart_kubeconfig` | `/etc/kubernetes/admin.conf` | Path to kubeconfig |
| `k8s_restart_drain_timeout` | `300` | Seconds before drain gives up |
| `k8s_restart_drain_grace_period` | `120` | Grace period for pod eviction |
| `k8s_restart_node_ready_timeout` | `600` | Seconds to wait for node Ready |
| `k8s_restart_node_ready_delay` | `15` | Interval between Ready polls |
| `k8s_restart_pre_reboot_delay` | `5` | Seconds before reboot |
| `k8s_restart_post_reboot_delay` | `30` | Seconds after reboot before checks |
| `k8s_restart_reboot_timeout` | `600` | Max wait for reboot completion |
| `k8s_restart_api_ready_retries` | `30` | API server readiness polls (CP only) |
| `k8s_restart_api_ready_delay` | `10` | Seconds between API polls |
| `k8s_restart_longhorn_enabled` | `true` | Enable Longhorn-aware scheduling |
| `k8s_restart_longhorn_namespace` | `longhorn-system` | Longhorn namespace |
| `k8s_restart_longhorn_poll_delay` | `15` | Seconds between Longhorn health polls |
| `k8s_restart_longhorn_poll_retries` | `80` | Max Longhorn health polls |

### mfic.k8s.update

All `k8s_restart_*` variables above are accepted via `k8s_update_*` prefix (mapped automatically). Additional variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `k8s_target_version` | **(required)** | Target Kubernetes version (e.g. `1.33.1`) |
| `k8s_update_system_upgrade` | `true` | Run apt dist-upgrade |
| `k8s_update_system_reboot` | `true` | Reboot after system upgrade if required |

## How It Works

### Restart flow (per node)

1. **Preflight** — verify all nodes Ready, Longhorn volumes healthy
2. **Discover** — resolve Kubernetes node name by InternalIP
3. **Drain** — cordon + drain node (Longhorn scheduling disabled first)
4. **Reboot** — OS reboot, wait for kubelet + API server (CP only)
5. **Uncordon** — uncordon, wait Ready, restore Longhorn scheduling
6. **Verify** — confirm all nodes Ready, system pods Running

### Update flow (per node)

1. Steps 1-2 from restart (via `include_role`)
2. **Configure APT** — add Kubernetes repository for target minor version
3. **Upgrade kubeadm** — install target version, run `kubeadm upgrade apply` (first CP) or `kubeadm upgrade node` (others)
4. **Drain** — from restart (via `include_role`)
5. **System upgrade** — `apt dist-upgrade` + reboot if needed
6. **Upgrade kubelet** — install target kubelet/kubectl, restart kubelet
7. **Uncordon + Verify** — from restart (via `include_role`)
8. **Version check** — confirm kubelet reports target version

Only one minor version bump per run is supported (kubeadm enforces this).

### Operator retry

Both roles wrap the full node lifecycle in `block/rescue`. If any task fails, the operator is prompted to press Enter to retry the node or Ctrl+C then A to abort the playbook.

## License

MIT
