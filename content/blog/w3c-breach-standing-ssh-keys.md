---
title: "W3C was breached through its HTML validator. Standing SSH keys decided how far it went"
date: 2026-12-28
slug: w3c-breach-standing-ssh-keys
excerpt: "W3C's breach started with a bug in its public HTML validator, but SSH keys and passwords left on its servers carried the attacker through the network for 32 hours."
tags: [DevOps, Security, PlatformEngineering, ZeroTrust, InfoSec]
---

# W3C was breached through its HTML validator. Standing SSH keys decided how far it went

On 21 December W3C published a report on an intrusion into its internal infrastructure. The way in was a vulnerability in the Nu HTML Checker, the public service behind W3C's HTML validator. The way around, for the next 32 hours, was a set of SSH keys and system passwords the attacker found on the machines they reached.

The obvious takeaway sits in the first half: a critical bug in a public service, so patch faster. I think the second half is the part worth copying into your own threat model. Bugs in internet-facing services are a matter of when. Credentials that sit on disk and never expire are a choice, and that choice sets the size of the incident.

<details class="deck-details">
<summary><span class="deck-chevron">▸</span>The 60-second version: flip through the deck<span class="deck-hint">9 slides · swipe →</span></summary>
<div class="deck" data-deck>
<div class="deck-track">
<section class="deck-slide ds-err"><span class="ds-kicker">W3C incident · 19–20 Dec 2026</span><h3 class="ds-title">The bug let them in. The keys kept them there for 32 hours.</h3><p class="ds-body">Standing credentials in 9 slides.</p></section>
<section class="deck-slide ds-err"><span class="ds-kicker">The chain</span><h3 class="ds-title">How one validator became the whole house</h3><p class="ds-body">Nu HTML Checker → SSH keys and passwords on disk → config and backup credentials → read access to servers, config management and source code.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">The numbers</span><h3 class="ds-title">32 h · 16:40 UTC · 1 day</h3><p class="ds-body">Lateral movement, last attacker activity on 20 Dec, time from detection to a public report. Fix: 26.12.22 on 22 Dec.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">Standing vs. short-lived</span><h3 class="ds-title">A key that waits vs. a key that expires</h3><p class="ds-body">A private key in <code>~/.ssh</code> works for whoever reads it. A certificate signed with <code>-V +8h</code> is dead by evening.</p></section>
<section class="deck-slide ds-cyan"><span class="ds-kicker">Hop by hop</span><h3 class="ds-title">What each hop needed</h3><p class="ds-body">A route inward, a key on disk, broad config and backup credentials, a token nobody watched. W3C had the last control already.</p></section>
<section class="deck-slide ds-cyan"><span class="ds-kicker">Isolation</span><h3 class="ds-title">Parses strangers' input? No way inside.</h3><p class="ds-body">Default-deny egress to private ranges and <code>169.254.0.0/16</code> for anything that fetches URLs on request.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">Two budgets</span><h3 class="ds-title">Bugs: never zero. Standing keys: can be zero.</h3><p class="ds-body">Spend your effort on the budget you can close.</p></section>
<section class="deck-slide ds-ok"><span class="ds-tag">takeaway</span><h3 class="ds-title">How far they get</h3><p class="ds-body">A bug lets them in. Your standing keys decide how far they get.</p></section>
<section class="deck-slide"><span class="ds-kicker">Your turn</span><h3 class="ds-title">How many private keys sit on your servers right now?</h3><p class="ds-body">Count them before someone else does.</p></section>
</div>
</div>
</details>

## What W3C reported

Everything in this section comes from W3C's own post and its 26 December update. I am not adding detail they did not publish.

<div class="viz-label">the incident, step by step</div>
<div class="timeline">
<div class="tl-step tl-warn"><span class="tl-text"><b>19 December.</b> The attacker uses a vulnerability in the Nu HTML Checker to run commands on the servers hosting it.</span></div>
<div class="tl-step tl-crash"><span class="tl-text"><b>The next 32 hours.</b> They move to other internal systems with SSH keys and system passwords found along the way, including credentials the configuration and backup systems rely on.</span></div>
<div class="tl-step tl-crash"><span class="tl-text"><b>The reach.</b> Read access to many servers, the configuration management system and the source code repositories.</span></div>
<div class="tl-step tl-warn"><span class="tl-text"><b>20 December.</b> An alert about an access token W3C had not created leads to the discovery. Services shut down, keys and tokens revoked, addresses blocked. Last attacker activity: <b>16:40 UTC</b>.</span></div>
<div class="tl-step"><span class="tl-text"><b>21 December.</b> Public report. All W3C account passwords reset as a precaution.</span></div>
<div class="tl-step"><span class="tl-text"><b>22 December.</b> The validator project publishes the advisory and the fixed release, <b>26.12.22</b>.</span></div>
<div class="tl-step tl-warn"><span class="tl-text"><b>26 December.</b> A secondary intrusion "of smaller scope and impact". More public tools taken offline, back in early January.</span></div>
</div>

W3C treats everything the attacker could read as exposed. The list is long: the directory with hashed account passwords, member and participant records, a number of staff and board mailboxes, internal documents and support tickets, source code and configuration, and the credentials servers use to talk to each other. The attacker searched the stolen mail for payment, banking and cryptocurrency terms. W3C says it has no evidence so far of misuse, of mail sent from its systems, or of changes to specifications.

The report also names the cause in one sentence, and I could not phrase it better: the attack spread "because a single compromised public service could reach too much of our internal network, and because some long-standing credentials gave broad access."

## The way in: a validator that compiled whatever you sent it

The advisory, GHSA-h42g-x9f9-rgvr, is worth reading even if you never run the checker. The service accepted `schema` and `preset` parameters with arbitrary URLs, `data:` URLs included, then fetched and compiled whatever schema they named. A Schematron schema was compiled to XSLT and run by the bundled Saxon 9.1, which had reflexive Java extension functions enabled. XPath in the schema could call any Java method, `java.lang.Runtime.exec()` included. No authentication needed.

That is a textbook case of a service whose whole job is to process strangers' input. If you run the checker yourself, as a web service, from the `vnu-jar` npm package or the Docker image, the fixed release is 26.12.22. The standalone CLI is not affected by itself, because its `--schema` option takes schemas from the person running it.

The advisory ends with a line about architecture rather than Java: "The checker fetches arbitrary URLs by design, so it shouldn't be able to reach internal services at all."

## The thesis: two budgets, only one of them closable

Every team that exposes services to the internet carries a bug budget it cannot close. It comes from dependencies and parsers, and from library features nobody remembers turning on. W3C did not write Saxon's extension functions, and a validator that fetches schemas by URL was a deliberate feature, not an accident. Somebody, somewhere, finds the next one.

The other budget is the number of credentials an attacker can pick up once they are on a box. That one can go to zero, and nothing about it depends on luck.

> A bug lets them in. Your standing keys decide how far they get.

The validator gave the attacker one server. Keys on disk turned that into many servers, configuration management and source code. Patching faster shortens the window for the first step. It does nothing for the second.

## Why configuration management and backup are the crown jewels

Look at which credentials the report calls out by name. It does not single out a laptop key or a database password. It names the credentials the configuration and backup systems rely on.

<div class="viz-label">what these systems can touch by design</div>
<div class="card-grid">
<div class="viz-card accent-err"><span class="vc-name">Configuration management</span><span class="vc-note">Logs in to every managed host, often as root or with passwordless sudo. Its repository describes the whole estate.</span><span class="vc-tag">writes everywhere</span></div>
<div class="viz-card accent-err"><span class="vc-name">Backup</span><span class="vc-note">Reads every disk and database it protects. A backup credential is a read credential for the company.</span><span class="vc-tag">reads everywhere</span></div>
<div class="viz-card accent-warn"><span class="vc-name">CI runners</span><span class="vc-note">Hold deploy keys and cloud credentials for every environment they ship to. Same shape, same problem.</span><span class="vc-tag">deploys everywhere</span></div>
</div>

These are the most privileged systems most companies run, and they rarely get their own line in a threat model. They tend to be filed under internal tooling. Their keys live for years because rotating them means touching every host, and nobody wants to be the person who broke the backups.

## What I would change, in order

None of this is new. In the engineering standards we keep at work, "no public bastion, no shared SSH key" and "no static cloud keys where workload identity exists" are non-negotiables. The W3C report is a good reminder of why they are worth the friction.

### 1. Find the keys you already have

Before anything else, count. This finds private keys on a host, whatever the file is called:

```bash
# Files that look like private keys, in the usual places
sudo grep -rlI \
  -e 'BEGIN OPENSSH PRIVATE KEY' \
  -e 'BEGIN RSA PRIVATE KEY' \
  -e 'BEGIN EC PRIVATE KEY' \
  /root /home /etc /opt /srv /var/lib 2>/dev/null

# And who can log in with what
sudo find / -xdev -name authorized_keys -exec wc -l {} + 2>/dev/null
```

Run it on the boxes that host your configuration management, your backup server and your CI runners first. Those are the keys W3C's attacker used.

### 2. Replace standing keys with identity

A private key in a home directory is a credential that works for anyone who can read the file, from any machine, until someone remembers to remove it. The alternative is access tied to who you are and when you asked. An identity-aware access layer (Tailscale SSH, Teleport, AWS Systems Manager Session Manager and the like) gives you that with SSO and an audit trail. If you want the minimal version, OpenSSH certificates do the same job without a vendor:

```bash
# Sign a user's public key for 8 hours (the CA key belongs behind your SSO, not on a laptop)
ssh-keygen -s user_ca -I alice@example.com -n alice -V +8h id_ed25519.pub
# -> id_ed25519-cert.pub, valid for 8 hours, then useless
```

```ini
# /etc/ssh/sshd_config on every host
TrustedUserCAKeys /etc/ssh/user_ca.pub
# Once everyone is on certificates, stop reading authorized_keys files
AuthorizedKeysFile none
```

A stolen certificate still works until it expires. That is the point: the window is hours, not the lifetime of the server.

### 3. Give automation short-lived credentials too

Humans are the easy part. The keys that hurt W3C belonged to systems. Configuration management and backup agents should get credentials the same way workloads do: issued at run time, scoped to the job, expiring on their own.

| Credential | Lives | Found on disk means |
|---|---|---|
| Private SSH key in `~/.ssh` | until someone deletes it | access until someone notices |
| Long-lived cloud access key | until rotated, often years | the same, from anywhere |
| SSH certificate from a CA | hours | access until it expires |
| Workload identity / OIDC token | minutes to hours | access for one job, then nothing |

If a backup job needs to read a database, it should ask for that permission when it starts, not carry a password that also opens everything else.

### 4. Cut the network path for anything that parses untrusted input

The advisory's last line is the whole rule. A service that fetches URLs, renders documents, converts files or compiles schemas on request should not be able to open a connection to your private ranges or to the cloud metadata endpoint. On Kubernetes that is a default-deny egress policy for its namespace:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: untrusted-input-egress
  namespace: validator
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    # Public internet only: no private ranges, no metadata endpoint
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 10.0.0.0/8
              - 172.16.0.0/12
              - 192.168.0.0/16
              - 169.254.0.0/16
    # DNS through the cluster resolver
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
```

Two caveats. The policy only works if your CNI enforces NetworkPolicy, and the ranges above assume your cluster and VPC live in RFC 1918 space; adjust them if yours do not. On plain VMs the same idea is a separate subnet with egress rules that deny the internal ranges.

### 5. Alert on every new token

This is the control that actually caught the W3C attacker: an alert about an access token nobody had created. It is cheap, and the signal is excellent, because legitimate token creation is rare and usually done by a known pipeline. On AWS, an EventBridge rule on IAM credential creation is a start:

```json
{
  "source": ["aws.iam"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["iam.amazonaws.com"],
    "eventName": ["CreateAccessKey", "CreateLoginProfile", "CreateServiceSpecificCredential"]
  }
}
```

IAM events arrive through CloudTrail in us-east-1, so the rule lives there. The same idea applies to your Git host's audit log, your secrets manager and your identity provider: every new token pages someone unless it came from an allowlisted creator.

## Being fair to W3C

It would be easy to turn this into a dunk. That would be wrong, and it would miss what they got right.

<div class="viz-label">what the report shows they did well</div>
<div class="card-grid">
<div class="viz-card accent-ok"><span class="vc-name">Detection on a token</span><span class="vc-note">The alert that fired was the one I recommend above. Plenty of teams do not have it.</span><span class="vc-tag">worked</span></div>
<div class="viz-card accent-ok"><span class="vc-name">A public report in a day</span><span class="vc-note">Entry point, advisory ID, affected data and the cause, in plain words, the day after detection.</span><span class="vc-tag">rare</span></div>
<div class="viz-card accent-ok"><span class="vc-name">An honest update</span><span class="vc-note">The 26 December note admits a second intrusion instead of quietly closing the page.</span><span class="vc-tag">trust</span></div>
</div>

Their own plan reads like the list above: isolate services that process content from the internet, harden backup and configuration management, move secrets into a dedicated secrets manager, strengthen administrator access, and catch unusual activity "within minutes, not hours". They will publish a fuller report when the investigation ends. I will read it.

## A Monday-morning checklist

<ul class="checklist">
<li>Count private keys on the hosts that run configuration management, backup and CI</li>
<li>List every credential those three systems hold, and how long each one lives</li>
<li>Move human SSH access to certificates or an identity-aware proxy</li>
<li>Put every service that parses strangers' input behind egress rules that deny internal ranges and 169.254.0.0/16</li>
<li>Page on token and access key creation from anyone outside an allowlist</li>
<li>If you run the Nu HTML Checker as a service, upgrade to 26.12.22</li>
</ul>

---

How many private keys sit on your servers right now, and which system would you be most afraid to lose them from? Tell me on [LinkedIn](https://www.linkedin.com/in/dovnaralex).
