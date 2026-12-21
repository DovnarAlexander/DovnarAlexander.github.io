---
title: "A PodDisruptionBudget is a counter. Kubernetes 1.38 adds the protocol"
date: 2026-12-21
slug: kubernetes-eviction-request
excerpt: "EvictionRequest, alpha in Kubernetes 1.38, lets a pod's owner act before eviction, and a test on a real 1.38 cluster shows a finished responder still losing to a single-replica PDB."
tags: [Kubernetes, PlatformEngineering, SRE, DevOps, CloudNative]
---

# A PodDisruptionBudget is a counter. Kubernetes 1.38 adds the protocol

Every node drain in Kubernetes asks the same question of your workloads, and it is the wrong one. It asks how many pods of an application may be down at once. It never asks whether this particular pod is in the middle of something.

Kubernetes 1.38, released on 16 December 2026, ships the first API where the pod gets to answer: `EvictionRequest`, alpha, behind the `EvictionRequestAPI` feature gate. I built a 1.38 cluster, ran it end to end, and found one behaviour the release notes do not spell out. I also checked who actually sends these requests today. The short answer is nobody.

<details class="deck-details">
<summary><span class="deck-chevron">▸</span>The 60-second version: flip through the deck<span class="deck-hint">9 slides · swipe →</span></summary>
<div class="deck" data-deck>
<div class="deck-track">
<section class="deck-slide"><span class="ds-kicker">Kubernetes 1.38 · alpha</span><h3 class="ds-title">A PDB can count. It can't say "wait".</h3><p class="ds-body">EvictionRequest is the first API where the pod gets a say before it is evicted.</p></section>
<section class="deck-slide ds-err"><span class="ds-kicker">Today</span><h3 class="ds-title">The PDB checks one number</h3><p class="ds-body">Above zero: the pod stops, even halfway through moving a shard. Zero: the drain retries until someone deletes the PDB.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">Hope vs. a contract</span><h3 class="ds-title">Waiting for a clock, not for the work</h3><p class="ds-body">A <code>preStop</code> sleep guesses. <code>evictionResponders</code> waits for an answer, with a heartbeat.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">The workarounds</span><h3 class="ds-title">What they really wait for</h3><p class="ds-body">A timer, a human, an admin at 2am. Write that down: it is your future responder.</p></section>
<section class="deck-slide ds-cyan"><span class="ds-kicker">The new contract</span><h3 class="ds-title">Request → responders → evictor</h3><p class="ds-body">Responders run one at a time by priority. The built-in evictor at priority 100 goes last, through the PDB.</p></section>
<section class="deck-slide ds-cyan"><span class="ds-kicker">The numbers</span><h3 class="ds-title">20 min · 10 · 100</h3><p class="ds-body">Heartbeat deadline, max responders per pod, priority of the built-in evictor.</p></section>
<section class="deck-slide ds-err"><span class="ds-kicker">Reality check</span><h3 class="ds-title">Who asks in 1.38?</h3><p class="ds-body"><code>kubectl drain</code>: no. Karpenter: issue #3597, backlog. Your own controller: yes.</p></section>
<section class="deck-slide ds-ok"><span class="ds-tag">takeaway</span><h3 class="ds-title">How many, never when</h3><p class="ds-body">A PDB tells the cluster how many. It never told anyone when.</p></section>
<section class="deck-slide"><span class="ds-kicker">Your turn</span><h3 class="ds-title">What is your preStop sleep waiting for?</h3><p class="ds-body">Write it down. That is the responder you will build.</p></section>
</div>
</div>
</details>

## What a PDB actually knows

A PodDisruptionBudget is a number with a selector. `minAvailable: 2` or `maxUnavailable: 1`, matched against a label set, turned by the disruption controller into `disruptionsAllowed`. When something calls the eviction subresource (`kubectl drain`, Karpenter consolidation, a managed node group upgrade), the API server checks that number and either lets the pod go or returns 429.

That is the whole contract. The PDB has no idea what any single pod is doing. It cannot tell a replica that is idle from a replica that is halfway through handing a shard to its neighbour. The KEP behind the new API lists the consequences bluntly: a single-replica application either accepts downtime on every drain or sets `minAvailable: 1` and blocks node maintenance, and an application scaled by HPA cannot express "fine to evict at high load, not at one replica".

<div class="viz-label">what each side can say</div>
<div class="card-grid">
<div class="viz-card accent-cyan"><span class="vc-name">PodDisruptionBudget</span><span class="vc-note">"No more than <em>N</em> of these may be down right now." Checked at the moment of eviction, then forgotten.</span><span class="vc-tag">a counter</span></div>
<div class="viz-card accent-ok"><span class="vc-name">EvictionRequest</span><span class="vc-note">"Someone wants this pod gone." The pod's responders get a turn to act, report progress, and finish before anything is evicted.</span><span class="vc-tag">a protocol</span></div>
</div>

## The workarounds we built instead

Because the PDB can only count, most teams running stateful workloads on Kubernetes end up with some version of the same three tricks.

| Workaround | What it really waits for | What it costs |
|---|---|---|
| `preStop` with `sleep 120` | a fixed timer, not the work | the pod dies anyway when the grace period runs out |
| `karpenter.sh/do-not-disrupt: "true"` | a human to remove the annotation | the node never drains on its own |
| PDB with `maxUnavailable: 0` | an admin, usually at night | the drain hangs until someone deletes the PDB |

Each of these takes a real requirement ("let the shard finish moving") and squeezes it into something a controller can count or a timer can expire. A few months ago I wrote about [Karpenter turning balloon pods into a `CapacityBuffer` object](https://alex-dovnar.in/blog/karpenter-capacity-buffer/). This is the same shape of change. A workaround becomes an API.

## The new contract

The API lives in a new group, `lifecycle.k8s.io/v1alpha1`, with two kinds. `EvictionRequest` is created by whoever wants the pod gone. `Eviction` is created and managed by a new `evictionrequest-controller` in kube-controller-manager, one per target, no matter how many requesters asked.

<div class="viz-label">who does what</div>
<div class="flow">
<div class="flow-step" style="--fs-accent: var(--color-cyan)"><span class="fs-probe">EvictionRequest</span><span class="fs-role">a requester says: I want this pod gone</span></div>
<div class="flow-arrow">→</div>
<div class="flow-step" style="--fs-accent: var(--color-warn)"><span class="fs-probe">Responders</span><span class="fs-role">one at a time, highest priority first, with a heartbeat</span></div>
<div class="flow-arrow">→</div>
<div class="flow-step" style="--fs-accent: var(--color-ok)"><span class="fs-probe">evictor · 100</span><span class="fs-role">plain API eviction, PDB included</span></div>
</div>

The pod declares its responders in a new field. This is the Deployment I used for the test:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shard-0
spec:
  replicas: 1
  selector:
    matchLabels: {app: shard-0}
  template:
    metadata:
      labels: {app: shard-0}
    spec:
      evictionResponders:
        - name: db-operator.example.com/migrate
          priority: 10000
      containers:
        - name: app
          image: registry.k8s.io/pause:3.10
```

The rules on that field, straight from the API docs that ship with 1.38:

- Names are domain-prefixed keys. `*.k8s.io` and `*.kubernetes.io` are reserved.
- Priority goes from 0 to 100000. The pod's managing controller is expected to register at 10000, so others can slot in before or after it. 0 to 999 is reserved for `*.k8s.io` responders.
- At most 10 responders per pod.
- The field is set on creation and immutable afterwards. Not supported for pods in a PodGroup.

Immutability bites in practice. I tried to bump the priority on a running pod and got the standard pod-update rejection:

```text
The Pod "shard-0-7fdccdb78b-6rl9c" is invalid: spec: Forbidden: pod updates may not change fields other than `spec.containers[*].image`,`spec.initContainers[*].image`,`spec.activeDeadlineSeconds`,`spec.tolerations` (only additions to existing tolerations),...
```

So responders go into the pod template, or into a mutating webhook at admission. You cannot attach one to a pod that is already in trouble.

The requester side is short. Name and UID both, so a recreated pod with the same name is never hit by mistake:

```yaml
apiVersion: lifecycle.k8s.io/v1alpha1
kind: EvictionRequest
metadata:
  name: maintenance-shard-0
spec:
  target:
    pod:
      name: shard-0-7fdccdb78b-6rl9c
      uid: afb4511f-5978-4751-a7f6-3b381fd0a999
  requester: maintenance.example.com/node-drain
  intent: Eviction
```

Setting `intent: Withdrawn` (or deleting the object) takes the request back. When every requester has withdrawn, the eviction is cancelled and an active responder is expected to stop.

## What happened when I ran it

There is no kind image for 1.38 yet, so I built one from the release tarballs (`kind build node-image --type release v1.38.0`) and started a two-node cluster with the gate on and the alpha group enabled:

```yaml
featureGates:
  EvictionRequestAPI: true
runtimeConfig:
  "lifecycle.k8s.io/v1alpha1": "true"
```

The workload was the Deployment above, one replica, plus a PDB with `minAvailable: 1`. That PDB is the textbook "blocks every drain" case, and `kubectl drain` duly sat on it until its timeout. Then I created the `EvictionRequest` and watched the controller pick it up:

```text
$ kubectl get evictions
NAME                             TARGET                     TARGET TYPE   STATUS        ACTIVE RESPONDER                        RESPONDER STATUS   RESPONDER EXPECTED FINISH   REQUESTERS                           AGE
pod-1-shard-0-7fdccdb78b-6rl9c   shard-0-7fdccdb78b-6rl9c   Pod           Progressing   db-operator.example.com/migrate (1/2)   Started (5s ago)   <unknown>                   maintenance.example.com/node-drain   5s
```

The `(1/2)` is the detail worth noticing. I declared one responder and the controller appended the second on its own, the built-in evictor at priority 100:

```yaml
targetResponders:
- name: db-operator.example.com/migrate
  priority: 10000
  state: Active
- name: imperative-eviction.k8s.io/evictor
  priority: 100
  state: Inactive
```

Then I played the operator: a heartbeat with a progress message, and then a `completionTime` with "shard moved", both written to the Eviction's status subresource. The controller marked my responder `Completed` and handed over to the evictor. The evictor called the eviction API and walked straight into the PDB:

```text
message: '"shard-0-7fdccdb78b-6rl9c" pod deletion via the /eviction subresource
  failed (attempts=3): Cannot evict pod as it would violate the pod''s disruption
  budget.'
```

<div class="viz-label">the run, step by step</div>
<div class="timeline">
<div class="tl-step"><span class="tl-text"><code>EvictionRequest</code> created. The controller creates an <b>Eviction</b> and activates my responder.</span></div>
<div class="tl-step"><span class="tl-text">My responder sends a <b>heartbeat</b>, then reports <b>completion</b>: the shard has moved.</span></div>
<div class="tl-step tl-warn"><span class="tl-text">The built-in <b>evictor</b> becomes active and calls the ordinary eviction API.</span></div>
<div class="tl-step tl-crash"><span class="tl-text">The single-replica PDB says <b>no</b>. The evictor retries with backoff. The pod stays.</span></div>
<div class="tl-step"><span class="tl-text">I delete the pod by hand, standing in for the operator. Both objects flip to <b>TargetEvicted (PodTerminal)</b>.</span></div>
</div>

That is the behaviour the release notes do not spell out. Finishing your part does not evict the pod. If the responder is the thing that owns the application, and it knows the data has moved, it has to delete the pod itself. The KEP says exactly that: a responder with better insight into availability than the PDB may skip the eviction call and delete directly. The evictor is a fallback that respects the PDB, and a single-replica PDB will still say no to it.

> A PDB tells the cluster how many. It never told anyone when.

## Who actually sends these requests in 1.38

| Evictor | Creates `EvictionRequest` today? | Source |
|---|---|---|
| `kubectl drain` (1.38) | No, still calls `pods/<name>/eviction` | `k8s.io/kubectl/pkg/drain` at `v1.38.0` has no reference to it |
| Karpenter | No | issue #3597 "Integrate with the upstream EvictionRequest API", open, backlog until the API graduates |
| Your own controller | Yes, if the gate is on | the API above |

The KEP lists in-tree adoption by Deployments, autoscaling and descheduling as explicit non-goals for this stage. So in 1.38 the protocol exists, the controller enforces it, and nothing in the default toolchain speaks it. Enabling the gate in production today buys you nothing unless you also write the requester.

There is one more trade-off to know before betting on it. A responder that stops sending heartbeats keeps control for 20 minutes before the controller marks it `Interrupted` and moves on. That is the point of the design: no stuck operator can hold a node hostage forever. It is also up to 20 minutes per silent responder that your drain did not have before.

## What to do before it reaches beta

Do not turn it on. Do the inventory, because that is the part that takes time later.

<ul class="checklist">
<li>List every path that evicts pods in your clusters: node group upgrades, Karpenter consolidation, drift and expiry, cluster-autoscaler, descheduler, your own scripts.</li>
<li>Find PDBs that allow zero disruptions right now. Each one is a drain that will hang.</li>
<li>Find pods with <code>karpenter.sh/do-not-disrupt</code> and containers with a <code>preStop</code> hook.</li>
<li>For each hit, write one sentence: what is this actually waiting for? That sentence is the responder you will eventually write.</li>
</ul>

Queries for the second and third items:

```bash
# PDBs that block every eviction right now
kubectl get pdb -A -o json | jq -r '.items[]
  | select(.status.disruptionsAllowed == 0)
  | "\(.metadata.namespace)/\(.metadata.name)"'

# Pods that opted out of Karpenter disruption
kubectl get pods -A -o json | jq -r '.items[]
  | select(.metadata.annotations["karpenter.sh/do-not-disrupt"] == "true")
  | "\(.metadata.namespace)/\(.metadata.name)"'

# Pods with a preStop hook in any container
kubectl get pods -A -o json | jq -r '.items[]
  | select(any(.spec.containers[]; .lifecycle.preStop != null))
  | "\(.metadata.namespace)/\(.metadata.name)"'
```

If you want to try the API itself, a kind cluster built from the release tarballs is enough. The most useful thing you can do with an alpha is break it while the design is still open for feedback.

---

What is your `preStop` sleep actually waiting for? I would like to hear the strangest answer. Find me on [LinkedIn](https://www.linkedin.com/in/dovnaralex).
