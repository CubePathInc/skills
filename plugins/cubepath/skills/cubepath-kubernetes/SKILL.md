---
name: cubepath-kubernetes
description: Create and operate CubePath managed Kubernetes clusters with cubecli - versions and plans, HA control plane, private clusters behind a NAT gateway, node pools and autoscaling, kubeconfig, Helm addons from the catalog, and exposing services through a CubePath load balancer. Use when the user wants a Kubernetes/k8s cluster on CubePath or needs to scale, access or change one.
---

# CubePath managed Kubernetes

Follow the `cubepath-cli` skill first (session, profile, `--json`, confirmations).
Exact flags: [reference/kubernetes.md](reference/kubernetes.md).

CubePath runs the control plane; the workers are VPS in node pools, billed as
VPS. Each node pool is backed by an availability group (spread strategy) named
`k8s-<cluster>-<pool>`. Workers and node pool groups are not listed by
`cubecli vps list` or `cubecli availability-group list`: they only appear under
their cluster (`kubernetes show`, `kubernetes node-pool list`).

**Project collaborators:** you can only work in the projects `cubecli project list`
shows, and only as far as your level goes: Editors can read a cluster, change its settings and install addons; creating a cluster, a node pool or nodes spends money and needs the organization setting that lets collaborators create resources with cost; deleting a cluster, changing or removing node pools, removing addons and regenerating the kubeconfig need the project lead level. Editors and leads can read the kubeconfig of their projects. Anything outside answers 404.
See `cubepath-cli`, section 9.

## Create a cluster

1. Pick inputs:
   - `cubecli kubernetes versions --json`: latest unless the user needs a
     specific one;
   - `cubecli kubernetes plans --json` (optionally `--version`): this list is
     not per location, so check the plan is in stock in the chosen location
     with `cubecli vps plan list --json`;
   - project and location (see `cubepath-cli`).
2. Decide with the user:
   - `--nodes` for the default pool (at least 2 for anything that should
     survive a node failure);
   - `--ha` for a highly available control plane (production);
   - public or private workers (below).
3. Confirm the plan, node count and price, then create:

```bash
cubecli kubernetes create --json --name prod --project 882 --location eu-bcn-1 \
  --plan gp.small --nodes 3 --ha
cubecli kubernetes show <cluster_uuid> --json    # poll until status is active
```

Provisioning takes several minutes. `status` goes `provisioning` -> `active`;
`degraded` or `error` means something needs attention (check the workers'
`k8s_status` in `show`).

### Private workers

Workers without public IPs need an existing private network with an active NAT
gateway (or a `0.0.0.0/0` route) in the same location, or the create is
rejected:

```bash
# see cubepath-networking for network + NAT gateway creation
cubecli kubernetes create ... --network-id <network_id> --allocate-ipv4=false --allocate-ipv6=false
```

Pod and service CIDRs default to `10.42.0.0/16` and `10.43.0.0/16`. Only change
them (`--pod-cidr`, `--service-cidr`) if they overlap the private network or
the user's other ranges.

## Access

```bash
cubecli kubernetes kubeconfig <cluster_uuid> -o ~/.kube/cubepath-prod.yaml
chmod 600 ~/.kube/cubepath-prod.yaml
KUBECONFIG=~/.kube/cubepath-prod.yaml kubectl get nodes
```

Only available once the cluster is `active` or `degraded`. The kubeconfig is a
credential: write it to a file with restrictive permissions, never print it
into the conversation, and do not overwrite `~/.kube/config` without asking.

Each kubeconfig lasts 1 year. CubePath renews it automatically 30 days before
it expires and emails the organization so the new one can be downloaded; the old
one keeps working until its own date. After a renewal, download it again and
update every tool, CI job and GitOps controller that holds a copy.

### Regenerate the kubeconfig

Regenerating issues a new kubeconfig and revokes the previous one within
seconds. Do it when a kubeconfig leaked or when someone who had it leaves the
team, and only when the user asks: everything that uses the old file (local
tools, CI, GitOps controllers such as Argo CD or Flux, other people's machines)
stops working until it gets the new one, so tell the user to expect that and
have them confirm first. The organization's owners, admins and members get a
security email.

```bash
cubecli kubernetes show <cluster_uuid>        # Kubeconfig: generation, Cert expires, Legacy valid
cubecli kubernetes kubeconfig regenerate <cluster_uuid> -o ./<cluster>-kubeconfig.yaml
```

The command asks to type the cluster name; pass `--yes` only after the user
confirmed in the conversation. It waits until the new kubeconfig is ready and
writes it with permissions 0600 (without `-o` it prints only the YAML on
stdout). A second regeneration is refused for 10 minutes (the error says how
long to wait) and while another task runs on the cluster. The user can also do
it from the cluster header of the dashboard, or with the API call
`POST /kubernetes/<cluster_uuid>/kubeconfig/regenerate` (202 with
`base_generation`; done when `credential.regenerating` in
`GET /kubernetes/<cluster_uuid>` is false and `credential.generation` is
greater than `base_generation`). A kubeconfig downloaded before 2026-12-05
cannot be revoked this way; it stays valid until the date the dashboard shows
(`legacy_valid_until`), and regenerating only gives the user a new one.

## Node pools

```bash
cubecli kubernetes node-pool list <cluster_uuid> --json
cubecli kubernetes node-pool create <cluster_uuid> --name gpu --plan <plan> --count 2 \
  --label workload=batch --taint dedicated=batch:NoSchedule
cubecli kubernetes node-pool update <cluster_uuid> <pool_uuid> --min-nodes 2 --max-nodes 6 --auto-scale
cubecli kubernetes node-pool add-nodes <cluster_uuid> <pool_uuid> --count 1
cubecli kubernetes node-pool remove-node <cluster_uuid> <pool_uuid> <vps_id> --force
```

- Adding nodes and pools is billable; removing nodes evicts their pods. Confirm
  both.
- With autoscaling on, the autoscaler may recreate a node you removed by hand;
  adjust `--min-nodes`/`--desired-nodes` instead.
- Before removing a node, suggest `kubectl drain <node>` so workloads move
  cleanly.

### Restart a worker

For a node that hangs, is NotReady or misbehaves, restart it instead of
removing it. Take the `VPS ID` from `cubecli kubernetes show <cluster_uuid>`:

```bash
cubecli kubernetes node-pool restart-node <cluster_uuid> <pool_uuid> <vps_id> --force
```

- A Ready node is drained first (its pods move to the other workers,
  PodDisruptionBudgets honoured, up to 5 minutes), then its server restarts and
  it comes back once Ready. A node that does not answer is restarted directly.
- While it runs, `show` marks the node `(restarting)` and other operations on
  the cluster are refused (409). A cluster with a single worker has an outage.
- `--no-drain` skips the drain and cuts the pods on the node. Only use it after
  a restart failed because the drain did not finish, and confirm with the user.
- Workers are not managed through `cubecli vps`: power, reinstall or destroy of
  a worker VPS is refused there.

## Spot node pools

A node pool whose plan ends in `.spot` is a spot pool: its workers are cheaper
spot servers that CubePath can take back. Find the plans with
`cubecli vps plan list --json` (field `spot`) and check the stock in the
location: spot stock opens and closes by itself (`cubecli spot capacity` also
shows how often each plan was interrupted).

```bash
cubecli kubernetes node-pool create <cluster_uuid> --name burst --plan gp.small.spot --count 3 \
  --label workload=batch --taint capacity=spot:NoSchedule
```

Autoscaling is on by default in `node-pool create`; add `--auto-scale=false` for
a pool of fixed size.

- Every worker of a spot pool carries the label `cubepath.com/capacity-type=spot`.
  CubePath sets it and reserves it: it can not be removed from a spot pool nor
  put on a normal one. Use it in a `nodeSelector` or a node affinity to send
  tolerant workloads there, and a taint of your own plus a toleration to keep
  everything else away.
- **What an interruption looks like.** There is no 2 minutes guaranteed. The
  worker is retired as for any removal: its pods are evicted (drain, up to 120
  seconds), then the node is deleted and the server destroyed. A node with
  nothing blocking can be gone in well under a minute. The drain *is* the notice.
  Each pod is evicted with at most 30 seconds of grace, whatever its
  `terminationGracePeriodSeconds` says, so a `preStop` hook or a state save must
  fit in 30 seconds. Then the pool shrinks.
  The control plane is never spot.
- **PodDisruptionBudgets** are honored while the drain waits for them, but the
  drain does not wait forever: when its time is up the node is deleted with
  whatever is left. Do not count on a budget to keep a pod alive. Write workloads
  that tolerate losing a node: replicas spread over several nodes, shutdown work
  that fits in 30 seconds, work that can restart.
- **Refilling.** With `--auto-scale=false` the pool keeps its desired size: when the
  spot plan has room again, CubePath creates the missing workers (checked every few
  minutes). With autoscaling the autoscaler decides, and the pool is raised to
  `--min-nodes` if it fell below. Until there is room the pool stays smaller.
- Kubernetes workers send the same spot events as spot VPS (with the cluster and
  pool in the body), but no email. Interruptions of a worker appear in
  `cubecli spot interruptions`. A worker is removed only through its node pool,
  never as a plain VPS.

**Recommended pattern: a normal base pool and a spot pool to grow.** Keep the
workloads that must not stop on a normal pool, and let a spot pool absorb the
extra load. Autoscaling is on by default in `node-pool create` (use
`--auto-scale=false` for a fixed size). The base pool is the one the cluster
already has, or one created the same way with a normal plan.

CubePath does not set the autoscaler's priorities: the customer configures them.
Run the cluster autoscaler with `--expander=priority` and create the ConfigMap
`cluster-autoscaler-priority-expander` (in the autoscaler's namespace), whose keys
are priorities and whose values list the pool uuids, the spot pool with the
higher number:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-autoscaler-priority-expander
  namespace: kube-system
data:
  priorities: |-
    50:
      - <spot_pool_uuid>
    10:
      - <base_pool_uuid>
```

Without that flag and ConfigMap there is no preference and no switch to the
normal pool when the spot plan has no stock. With them, a failed spot worker puts
the spot pool in backoff and the autoscaler moves on to the normal pool.

```bash
cubecli kubernetes node-pool create <cluster_uuid> --name burst --plan gp.small.spot \
  --count 2 --label workload=batch
cubecli kubernetes node-pool update <cluster_uuid> <pool_uuid> --min-nodes 1 --max-nodes 10
```

Confirm the extra servers and their price with the user as for any node pool,
and tell them spot workers can be removed at any time.

## Addons

Curated Helm charts installed by CubePath:

```bash
cubecli kubernetes addon list --json
cubecli kubernetes addon show <slug> --json
cubecli kubernetes addon install <cluster_uuid> <slug> [--values values.json]
cubecli kubernetes addon installed <cluster_uuid> --json
```

`--values` takes JSON or a file path with Helm values. Installation is
asynchronous; check `addon installed` for its status.

## Expose a service

There is no automatic `Service type: LoadBalancer`. Expose workloads with a
NodePort (or an ingress controller addon listening on a NodePort) and put a
CubePath load balancer in front of the node pool:

1. `kubectl` a Service of type `NodePort` (for example port 30080).
2. Find the pool's availability group: `availability_group_uuid` of the pool in
   `cubecli kubernetes node-pool list <cluster_uuid> --json`.
3. Create a load balancer in the same location, attached to the cluster's
   private network if it has one, with a listener on 80/443 whose target port
   is the NodePort and whose target is the availability group
   (`--type availability_group --target <group_uuid>`). See `cubepath-networking`.
4. `cubecli kubernetes loadbalancers <cluster_uuid> --json` lists the load
   balancers pointing at the cluster.

Targeting the availability group keeps the load balancer in sync as nodes are
added or removed.

## Delete

`cubecli kubernetes delete <cluster_uuid> --force` destroys the control plane,
every worker VPS and their public IPs. Confirm explicitly, naming the cluster
and its node count. A cluster still `provisioning`, or with a task running,
cannot be deleted yet.
