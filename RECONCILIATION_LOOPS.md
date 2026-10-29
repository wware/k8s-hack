# Reconciliation Loops: The Pattern and Its Exemplars

Almost every modern infrastructure tool, from configuration management to
container orchestration to autoscaling, is built around one idea:

> **Declare what should be true. Observe what actually is true. Act to close
> the gap. Repeat.**

This document describes that pattern, the properties that make one
implementation of it cleaner than another, and how six well-known tools
measure up as examples of it.

---

## 1. Why the Pattern Exists: Failure at Scale

Reconciliation loops weren't invented because they were elegant. They were
invented because, past a certain scale, nothing else works.

Consider one server, or a small rack. A hard disk fails every few months.
Someone notices, files a ticket, swaps the drive, restores from backup and
moves on. Each failure is an *event*: unusual, individually diagnosed and
individually fixed. A human is the right tool for that, and an elaborate
automation framework would be overkill.

Now consider a building full of servers. Disk drives fail at a rate of a
few percent per year, so a fleet of a million drives sees **roughly a
hundred failures a day**, scattered at random across thousands of machines.
Add power supplies, memory, network cards, switches and whole racks losing
power, and failure stops being an event. It becomes a **constant
background rate**, as predictable in aggregate as it is unpredictable in
detail. Google's Jeff Dean, describing a typical first year for a new
cluster, listed roughly a thousand individual machine failures and
thousands of hard drive failures, plus rack-level and network-level outages
on top.

At that scale, the old model breaks in a specific way:

- **Humans can't keep up.** No team can individually diagnose and repair a
  hundred failures a day, every day, without falling behind.
- **Individual failures stop mattering.** Which disk died is less important
  than the fact that *some* disk is always dying.
- **Plans assume failure.** The question is no longer "how do we prevent
  failures" but "how do we keep running while they happen."

The answer that emerged was to stop treating failures as things to respond
to and start treating the *system's intended state* as the thing to
maintain. Don't write a procedure for "disk failed on server 4,817." Declare
"this service runs on N healthy machines," and build machinery that keeps
noticing when that isn't true and fixes it, whatever the cause. Broken
hardware is taken out of rotation and dealt with when someone gets to it, on
the humans' schedule rather than the failure's. This is the shift from
"pets" (individually named, individually nursed servers) to "cattle"
(interchangeable units, replaced rather than repaired).

Google's internal cluster manager, **Borg** (from the mid-2000s), was built
on this idea, and **Kubernetes** (released in 2014) was its open-source
successor, carrying over the same lessons. The idea wasn't entirely new,
though: **CFEngine** (1993) had already framed configuration management as
continuous *convergence* toward a declared state, precisely because
managing many machines by hand doesn't work.

In the diagram in the next section, all of this is the arrow labeled
**external changes → Reality**. It's the reason the loop exists. If
Reality only ever changed when the reconciler acted on it, a one-time apply
would be enough and none of this machinery would be needed. Once the
pattern existed, people found it handled other kinds of drift just as well:
a human's mistaken `kubectl` command, a crashed process or an unauthorized
change all look the same to it. But hardware failure at data-center scale
is what made it necessary.

---

## 2. The Loop

```
loop forever:
    desired = read the declared state
    actual  = observe the real world
    if desired != actual:
        act to close the gap
```

The loop doesn't care *why* reality drifted. A deliberate change, a crash,
a hardware failure and a human typing the wrong command all look the same:
`actual` no longer matches `desired`, so the loop acts. That's what
separates a reconciliation loop from a script. A script handles the failures
its author anticipated. A loop handles any failure, because it only
ever asks one question: *does reality match the declaration?*

### The flow, drawn out

```
           Git
            │  (pulled)
            ▼
     Desired State
            │
            ▼
        Compare ◄──────────── Cache
            │                   ▲
   (only if │ different)        │  observe (watch / poll / refresh)
            ▼                   │
         Action ──────────► Reality ◄──── external changes
                                          (humans, crashes, failures)

   Trap version: Action ──► Cache   (cache records what was done, not what's true)
```

Each part of the diagram corresponds to one design question:

| Element | Question it answers |
|---|---|
| **Git → Desired State** | Is desired state *pulled* by the reconciler, or *pushed* in from outside? |
| **Desired State** | Is it written in a readable, declarative, reviewable language? |
| **Compare → Action** (conditional) | Is the action *idempotent*, i.e. does nothing happen when there's no difference? |
| **Reality → Cache** | Does the reconciler see reality, or only a record of its own past actions? |
| **External changes → Reality** | The reason the loop exists (see Section 1). Without drift, a one-time apply would be enough. |

---

## 3. Properties of a Clean Loop

### Pull
The reconciler fetches desired state itself, on its own schedule. Nothing
outside the target has to trigger it, and nothing outside has to hold
credentials for the target, only for the source of truth (usually git).
Pull usually goes along with **continuous** operation: if the reconciler
decides when to look, it can keep looking.

### Idempotent
Applying desired state to a system that already matches it does nothing.
This is what makes it safe to run the loop forever, on a timer, with no human
deciding whether "now" is a good time.

### Readable desired state
The declaration is the system's documentation, its audit trail and its
review surface. It should be declarative (describing an end state, not
steps), diffable, and kept in version control. A playbook full of shell
commands technically declares something, but it's a script.

### Honest observation
The comparison is only as good as the view of reality it uses. Every
reconciler works from *some* representation of reality, so the important
question is **how that representation is kept current**:

| Cache maintenance | Effect | Verdict |
|---|---|---|
| **No cache.** Reality is inspected directly on every pass. | Always correct, sometimes expensive | ✅ Honest |
| **Event-driven updates + periodic full resync** | Close to live; out-of-band changes arrive as events | ✅ Honest |
| **Refreshed from reality before acting** | Correct at decision time; costs API calls per run | ✅ Honest, if never skipped |
| **Updated only by the reconciler's own writes** | **Blind to anything it didn't do itself** | ⚠️ The trap |

The last row is the important one. A cache updated only by the reconciler's
own actions is a log of intentions, not a picture of reality. It will say
"no change needed" while the thing it manages lies in pieces.

---

## 4. Where Desired State Comes From

The rest of the loop (Compare → Action → Reality → Cache) is the same for
every tool. What varies most is where the *desired state* comes from:

| Kind | Changes when | Examples |
|---|---|---|
| **Static** | Never (only by redeploying the config itself) | systemd `Restart=always`, Kubernetes static pods, a fixed-size ASG, a thermostat |
| **Declared** | A person commits a change | Kubernetes manifests, ArgoCD, Pulumi programs, Ansible playbooks |
| **Computed** | Continuously, from observed metrics | KEDA, the HPA, ASG target tracking |

**Static** desired state reduces the loop to pure self-healing: the only
thing that ever triggers Action is an external change to Reality.

**Computed** desired state adds an arrow from Reality back into Desired State,
which makes the loop a true feedback controller:

```
     Policy (static)
            │
            ▼
     Desired State ◄──── metric ──── Reality
            │
            ▼
        Compare ...
```

The policy ("5 messages per worker") is declared; the desired replica count
is derived from it on every pass. That extra arrow brings in the classic
control-system problems: lag, oscillation, thresholds and cooldowns.

---

## 5. The Exemplars

### 5.1 Ansible

**What it is:** Agentless configuration management. A control node connects
to hosts over SSH and runs a playbook, a YAML list of tasks, each backed by
a module that knows how to inspect and change one kind of thing.

| | |
|---|---|
| **Desired state** | Declared: YAML playbooks and roles |
| **Cadence** | One-shot, per run (cron is the usual way to repeat it) |
| **Push / pull** | Push by default; `ansible-pull` runs on each host and pulls the repo |
| **Idempotent** | Per module: declarative modules are, `shell`/`command` aren't |
| **Observation** | Reality, directly: each task inspects the live host |

**Strengths as an exemplar**

- **Honest observation.** No state file and no cache: every run checks the
  actual machine, so hand-made drift is noticed and corrected (for anything
  the playbook covers).
- **Makes idempotence visible.** Every task reports `ok` or `changed`, and a
  second run on a converged host shows `changed=0`, which demonstrates the
  property directly.
- **Historically important.** Ansible, along with Puppet and Chef, made
  "describe the machine, let the tool make it true" mainstream.
- **`--check --diff`** previews the gap without closing it.

**Weaknesses as an exemplar**

- **Not a loop on its own.** Without cron or `ansible-pull` on a timer, it's
  a one-time apply, and drift returns between runs.
- **Push by default.** The control node needs SSH access to everything it
  manages, which is a large credential surface.
- **Idempotence is the author's responsibility.** A `shell:` task runs every
  time unless guarded with `creates:` or `changed_when:`. Badly written
  playbooks are just remote scripts.
- **No pruning.** Remove a package from the playbook and it stays installed.
  Ansible manages what you mention, not the whole system.
- **Ordered tasks.** A playbook is a sequence of steps. The steps
  are declarative individually, but the overall shape is closer to a recipe
  than to a description of an end state.

---

### 5.2 Pulumi

**What it is:** Infrastructure as code written in general-purpose languages
(Python, TypeScript, Go, …). The program declares a graph of resources;
the engine diffs that graph against its recorded state and calls provider
APIs to close the gap.

| | |
|---|---|
| **Desired state** | Declared: a program in a real language |
| **Cadence** | One-shot, per `pulumi up` |
| **Push / pull** | Push: the CLI on a laptop or CI runner calls cloud APIs |
| **Idempotent** | Yes, built into the engine's graph diff |
| **Observation** | A state file (cache), updated by its own applies unless refreshed |

**Strengths as an exemplar**

- **Idempotence is guaranteed by the engine.** It isn't left to the author:
  if the program and state agree, `pulumi up` does nothing.
- **Prunes.** Delete a resource from the program and it's deleted from the
  world. Desired state describes the *whole* system, not just additions.
- **Expressive, typed desired state.** Loops, functions and type checking
  catch whole categories of mistakes (misspelled fields, wrong types)
  before anything is applied.
- **`pulumi preview`** shows the exact diff that will be applied.

**Weaknesses as an exemplar**

- **The cache trap, by default.** `pulumi up` compares against its *state
  file*, not against reality. A resource hand-edited in the cloud console
  goes unnoticed unless you run `pulumi refresh` or `pulumi up --refresh`.
  This is the "updated only by its own writes" row in Section 3.
- **Not continuous.** Each run is triggered by a person or a CI job. (The
  separate Pulumi Kubernetes Operator can run stacks continuously from git,
  but that's an add-on, not the core tool.)
- **Push credentials.** Whatever runs `pulumi up` holds broad cloud
  credentials.
- **A real language can be non-deterministic.** `datetime.now()`, unseeded
  random values or unpinned image tags make every run look like a change,
  quietly breaking idempotence.
- **A second piece of infrastructure.** The state backend has to be
  reachable and authenticated before anything can happen.

---

### 5.3 Kubernetes

**What it is:** A container orchestrator built as a set of reconciliation
loops. Desired state lives as API objects (Deployments, Services,
StatefulSets…) stored in etcd; controllers continuously drive the cluster
toward them.

| | |
|---|---|
| **Desired state** | Declared: API objects, usually written as YAML manifests |
| **Cadence** | Continuous |
| **Push / pull** | Mixed: desired state usually arrives by push (`kubectl apply`); the internal loops all pull from the API server |
| **Idempotent** | Yes, built into every controller |
| **Observation** | Watch-driven caches (informers) with periodic resync; the kubelet reports actual container state |

**Strengths as an exemplar**

- **The model the other tools copy.** Continuous, idempotent and honest about
  observation. Delete a pod and a replacement appears within seconds,
  without anyone asking.
- **Level-triggered, not edge-triggered.** Controllers react to *the current
  difference*, not to individual events, so a missed event doesn't matter:
  the next resync sees the gap anyway.
- **Well-maintained caches.** Watch streams plus periodic full resync keep
  each controller's view close to live.
- **Clear spec/status split.** Every object has `spec` (desired) and `status`
  (observed) side by side, the loop's two inputs on one record.
- **Composable.** The pattern is extensible: Operators and custom resources
  let anyone add new loops for new kinds of desired state.
- **Static desired state, too.** Static pods (`/etc/kubernetes/manifests`)
  show the pure self-healing case; that's how the control plane itself
  is kept running.

**Weaknesses as an exemplar**

- **The source of truth is etcd, not git.** Anyone with API access can change
  desired state directly (`kubectl scale`, `kubectl edit`), and Kubernetes
  enforces the new value faithfully. On its own, there's no review and no history.
  ArgoCD exists to close exactly this gap.
- **Push at the entrance.** Getting desired state *in* is normally an
  imperative `kubectl apply` from outside, with credentials to match.
- **Verbose desired state.** YAML manifests are readable one at a time, but
  a modest app becomes hundreds of lines across many files.
- **High cost of entry.** etcd health, upgrades and the control plane itself
  are a lot of machinery to run just to get a loop.
- **Kubernetes-only.** Everything it reconciles has to be expressible as a
  Kubernetes object.

---

### 5.4 ArgoCD

**What it is:** A GitOps controller running inside a Kubernetes cluster. It
pulls manifests from a git repository, compares them with the live cluster,
and (optionally) applies the difference.

| | |
|---|---|
| **Desired state** | Declared: manifests (plain YAML, Kustomize or Helm) in git |
| **Cadence** | Continuous: polls git about every 3 minutes, or immediately on a webhook |
| **Push / pull** | **Pull**, the canonical example |
| **Idempotent** | Yes, and syncing an in-sync app does nothing |
| **Observation** | Cached live cluster state kept current by Kubernetes watches; cached git manifests refreshed on poll |

**Strengths as an exemplar**

- **The cleanest example of the full pattern.** Pull, continuous,
  idempotent, readable desired state in git, honest observation. It meets
  every criterion in Section 3.
- **Git becomes the real source of truth.** A manual `kubectl scale` is
  reverted within seconds (`selfHeal: true`). The cluster trusts the repo,
  not whoever has a terminal.
- **Separates detection from correction.** With `selfHeal: false`, drift is
  still detected and shown (`OutOfSync`, down to the exact resource)
  but correction waits for a human. That's a useful option for
  compliance-sensitive systems.
- **Better credential direction.** People need git access, not cluster
  access. Rollback is `git revert`.
- **Same loop, one level up.** It shows the pattern stacking: ArgoCD
  reconciles git → API objects; Kubernetes reconciles objects → running pods.

**Weaknesses as an exemplar**

- **Depends on Kubernetes.** It works so well because Kubernetes provides
  live, watchable observation. Without a cluster underneath, it doesn't
  apply at all.
- **Its own configuration can drift.** The Application objects that
  configure ArgoCD are themselves state that can be edited live and fall out
  of step with their git copies, unless ArgoCD is set up to manage itself
  ("app of apps").
- **Overlapping loops can fight.** If an HPA changes `replicas` and git
  declares a fixed number, ArgoCD and the HPA keep undoing each other until
  the field is excluded with `ignoreDifferences`. Two loops with different
  desired states for the same field never settle.
- **Git write access is deploy access.** With auto-sync on, anyone who can
  merge to the watched branch can change production. Branch protection
  becomes a security control.
- **Poll latency.** Without webhooks, a commit can take minutes to land, and
  cached manifests sometimes need a manual "hard refresh."

---

### 5.5 KEDA

**What it is:** Kubernetes Event-Driven Autoscaling. It reads an external
signal (queue depth, stream lag, …) and turns it into a replica count,
handling 0↔1 scaling itself and feeding a standard HPA for 1↔N.

| | |
|---|---|
| **Desired state** | **Computed**: a static policy (`ScaledObject`) turned into a replica count from live metrics |
| **Cadence** | Continuous: polls the source every `pollingInterval` (default 30s) |
| **Push / pull** | Pulls *observations*; the policy itself arrives through Kubernetes |
| **Idempotent** | Yes: if the computed count matches, nothing changes |
| **Observation** | The metric source, polled directly |

**Strengths as an exemplar**

- **The clearest example of computed desired state.** It shows the
  Reality → Desired State feedback arrow in practice: twenty messages at
  five per worker *is* four workers.
- **Honest observation of the right signal.** It reads queue depth from the
  source, not CPU as a proxy. And it reports `<unknown>` rather than a fake
  zero when there's nothing to measure.
- **Scale to zero.** Because the signal (the queue) exists even when no
  workers do, the loop can start from nothing, which a CPU-based autoscaler
  can't.
- **Builds on existing loops.** KEDA doesn't replace the HPA; it gives it a
  better input. That's a good example of loops composing.

**Weaknesses as an exemplar**

- **Desired state is a rule, not an end state.** There's nothing to review
  in git that says "4 replicas," only a policy. Auditing *why* the system
  looked the way it did at 2 a.m. means reconstructing past metrics.
- **Brings in control-theory problems.** Thresholds, polling intervals and
  `cooldownPeriod` all need tuning; get them wrong and it flaps or
  responds too slowly.
- **Only manages one thing.** It reconciles replica *count*, not what the
  workload runs. The rest of the desired state belongs to other loops.
- **Depends on the metric source.** If the queue or metrics endpoint is
  unreachable, the loop is effectively blind.
- **Kubernetes-only**, like ArgoCD.

---

### 5.6 AWS Auto Scaling Groups

**What it is:** AWS's managed loop for EC2 fleets. It keeps a group at its
desired capacity, replaces unhealthy instances, and can adjust capacity from
CloudWatch metrics through scaling policies.

| | |
|---|---|
| **Desired state** | Static (min / max / desired capacity) or **computed** (target tracking, e.g. SQS messages per instance) |
| **Cadence** | Continuous: health checks plus a metric/alarm cycle of about 1–3 minutes |
| **Push / pull** | The policy is pushed in (console, API, Terraform); the loop runs inside AWS |
| **Idempotent** | Yes: at desired capacity with healthy instances, nothing happens |
| **Observation** | EC2/ELB health checks plus CloudWatch metrics, which lag reality by a minute or more |

**Strengths as an exemplar**

- **Shows both static and computed desired state.** A fixed-size group is
  pure self-healing; a target-tracking policy is a feedback controller. The
  same service demonstrates both.
- **Fully managed loop.** No controller to run, upgrade or keep healthy;
  the provider runs it.
- **Self-healing at the machine level.** A failed instance is terminated
  and replaced, which is the server-scale version of Kubernetes replacing
  a pod.
- **Mature and widely used.** It's the reference implementation of
  "keep N machines running" for much of the industry.

**Weaknesses as an exemplar**

- **Configuration changes don't reconcile existing instances.** Update the
  launch template (new AMI, new instance type) and *running instances are
  left alone*; only new launches use it, unless you explicitly start an
  instance refresh. A Kubernetes Deployment, by contrast, rolls its pods
  when the template changes. This is the clearest gap in the ASG as an
  example of the pattern.
- **Slow action.** "Act" means booting an EC2 instance, which takes minutes.
  That's fine for batch work and wrong for anything that has to react
  in real time.
- **Delayed observation.** CloudWatch metrics are aggregated and
  delayed, so the loop is always reacting to the recent past.
- **Desired state isn't in git by default.** Capacity and policies are often
  set through the console or API, and `desired capacity` can be overwritten
  by hand or by the scaling policy itself. Version control depends on
  wrapping it in Terraform or similar.
- **AWS-only.**

---

## 6. Scorecard

| | Pull | Continuous | Idempotent | Readable desired state | Honest observation |
|---|---|---|---|---|---|
| **Ansible** | ⚠️ push by default (`ansible-pull` exists) | ❌ one-shot | ⚠️ per module | ✅ YAML, task-ordered | ✅ inspects reality |
| **Pulumi** | ❌ push | ❌ one-shot | ✅ engine-level | ✅ typed real language | ⚠️ state file unless refreshed |
| **Kubernetes** | ⚠️ internal loops pull; input pushed | ✅ | ✅ | ⚠️ verbose YAML, in etcd not git | ✅ watches + resync |
| **ArgoCD** | ✅ from git | ✅ | ✅ | ✅ manifests in git | ✅ via Kubernetes watches |
| **KEDA** | ⚠️ pulls metrics; policy via k8s | ✅ | ✅ | ⚠️ a rule, not an end state | ✅ polls the source directly |
| **AWS ASG** | ❌ policy pushed in | ✅ | ✅ | ⚠️ often not in git | ⚠️ lagging metrics; ignores template changes on running instances |

**Takeaways**

- **ArgoCD on Kubernetes** is the most complete example of the pattern, and
  it's complete partly *because* Kubernetes supplies honest, continuous
  observation underneath it.
- **Ansible and Pulumi** provide the *act* step (idempotent convergence)
  but not the *loop*. Something else has to supply the cadence, and with
  Pulumi, the refresh.
- **KEDA and the ASG** are continuous loops of a different kind: their
  desired state is computed, which makes them feedback controllers more than
  declaration enforcers.
- **The question to ask of any reconciler** is: *when it says "no change
  needed," how does it know?* If the answer is "it remembered what it did
  last time," that's the trap.
