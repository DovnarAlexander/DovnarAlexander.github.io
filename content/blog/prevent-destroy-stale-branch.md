---
title: "prevent_destroy was on the state bucket. A stale branch planned to delete it anyway"
date: 2026-12-28
slug: prevent-destroy-stale-branch
excerpt: "A pull request cut before the backend import planned to destroy a state bucket and KMS key marked prevent_destroy. A local OpenTofu reproduction shows why, plus four CI and cloud guards against it."
tags: [OpenTofu, Terraform, IaC, PlatformEngineering, DevOps]
---

# prevent_destroy was on the state bucket. A stale branch planned to delete it anyway

On 18 December DNSimple published the story of their move from HCP Terraform to OpenTofu, more than 3,000 managed resources across all their infrastructure repositories. The migration itself is a good read, but this post is about one paragraph near the end. After everything was moved, a pull request planned to destroy the state bucket, its KMS key and the runner's identity. All three had `prevent_destroy`. OpenTofu planned the destroy anyway, and it was right to.

Nothing was broken. The branch was older than the protection. I reproduced it locally with OpenTofu 1.13.9 in a few minutes, and the output below is from that run.

<details class="deck-details">
<summary><span class="deck-chevron">▸</span>The 60-second version: flip through the deck<span class="deck-hint">9 slides · swipe →</span></summary>
<div class="deck" data-deck>
<div class="deck-track">
<section class="deck-slide"><span class="ds-kicker">OpenTofu · incident</span><h3 class="ds-title">prevent_destroy was on. The plan still said destroy.</h3><p class="ds-body">A stale branch, a shared state, and a guard that lives in config.</p></section>
<section class="deck-slide ds-err"><span class="ds-kicker">What happened</span><h3 class="ds-title">The branch was older than the guard</h3><p class="ds-body">Main started managing the backend. An older branch never saw those blocks, so its plan read them as removed.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">main vs branch</span><h3 class="ds-title">Same state, two configs</h3><p class="ds-body">On main the bucket has <code>prevent_destroy = true</code>. In the branch the resource block does not exist.</p></section>
<section class="deck-slide ds-err"><span class="ds-kicker">Real output</span><h3 class="ds-title">2 to destroy</h3><p class="ds-body"><code>because terraform_data.state_bucket is not in configuration</code>. No error, no warning.</p></section>
<section class="deck-slide ds-cyan"><span class="ds-kicker">The model</span><h3 class="ds-title">Branch vs state, not branch vs main</h3><p class="ds-body">Plan diffs the config it can see against what state holds. Main is not part of the equation.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">The approved PR</span><h3 class="ds-title">Saved plan: stale. New plan: 2 to destroy.</h3><p class="ds-body">OpenTofu rejects an old plan file. A pipeline that plans again at apply time gets the destroy.</p></section>
<section class="deck-slide ds-cyan"><span class="ds-kicker">Four guards</span><h3 class="ds-title">Rebase, gate, deny, split</h3><p class="ds-body">Fresh plan before apply, CI fails on unexpected deletes, cloud-side deny, backend in its own state.</p></section>
<section class="deck-slide ds-ok"><span class="ds-tag">takeaway</span><h3 class="ds-title">A guard in config can't see a branch without the config</h3><p class="ds-body">prevent_destroy protects a resource from your code, not from code that never heard of it.</p></section>
<section class="deck-slide"><span class="ds-kicker">Your turn</span><h3 class="ds-title">What does your apply run?</h3><p class="ds-body">The plan someone approved, or a fresh plan from a rebased branch?</p></section>
</div>
</div>
</details>

## What happened at DNSimple

Their write-up covers much more than this; I'll stick to the part that matters here. To get started they created the backend by hand: the S3 state bucket, the KMS key that encrypts state, and the identity their runner uses. Once their AWS repository had moved, they imported all three into it and added `prevent_destroy`. That change went in through a normal pull request, into the same state every other PR in that repository plans against.

Then two other pull requests got in the way.

<div class="viz-label">two PRs, one shared state</div>
<div class="timeline">
<div class="tl-step"><span class="tl-text">A feature branch is cut from <b>main</b>. The backend resources are not managed yet.</span></div>
<div class="tl-step tl-warn"><span class="tl-text">The <b>backend PR</b> merges. The bucket, key and runner identity enter state, each with <b>prevent_destroy</b>.</span></div>
<div class="tl-step tl-crash"><span class="tl-text">The old branch is planned. Its config has no blocks for them, so the plan <b>destroys all three</b>.</span></div>
<div class="tl-step tl-crash"><span class="tl-text">A second PR was <b>approved earlier</b>, on a plan taken before the import. Planned again, it would destroy them too.</span></div>
</div>

Their rule now: after a migration, rebase every open pull request onto `main`, plan it again, and treat any destroy you did not expect as a reason to stop. They also check that the apply on `main` matches the reviewed plan. The post does not report anything actually being destroyed.

## Why prevent_destroy stayed silent

`prevent_destroy` is a lifecycle argument on a resource block. OpenTofu checks it when a plan would destroy an object that has a block with that flag. The Terraform documentation is blunt about the limit: the argument must be present in the configuration, and the rule "doesn't prevent Terraform from destroying a resource if you remove its configuration."

From the old branch's point of view the configuration was removed. It never existed there. Here is the setup I used, with `terraform_data` standing in for the bucket and the key so nothing touches a cloud account. Three working directories share one local state file.

```hcl
# main/main.tf: after the backend PR merged
resource "terraform_data" "app" {
  input = "app-v1"
}

resource "terraform_data" "state_bucket" {
  input = "tofu-state-prod"
  lifecycle {
    prevent_destroy = true
  }
}

resource "terraform_data" "state_kms_key" {
  input = "alias/tofu-state"
  lifecycle {
    prevent_destroy = true
  }
}
```

```hcl
# stale-branch/main.tf: cut before the backend PR
# The only change in this PR:
resource "terraform_data" "app" {
  input = "app-v2"
}
```

On `main` the guard works exactly as advertised. Ask for a destroy and the plan refuses:

```text
$ tofu plan -destroy

Error: Resource instance cannot be destroyed

  on main.tf line 19:
  19: resource "terraform_data" "state_kms_key" {

Resource instance terraform_data.state_kms_key has prevent_destroy set, but
the plan calls for it to be destroyed.
```

Now the branch, with the same state underneath:

```text
$ tofu plan -out=tfplan

  # terraform_data.app will be updated in-place
  ~ resource "terraform_data" "app" {
      ~ input  = "app-v1" -> "app-v2"
    }

  # terraform_data.state_bucket will be destroyed
  # (because terraform_data.state_bucket is not in configuration)
  - resource "terraform_data" "state_bucket" {

  # terraform_data.state_kms_key will be destroyed
  # (because terraform_data.state_kms_key is not in configuration)
  - resource "terraform_data" "state_kms_key" {

Plan: 0 to add, 1 to change, 2 to destroy.
```

No error and no warning. Exit code 0. I applied that plan file in the sandbox to be sure: `Apply complete! Resources: 0 added, 1 changed, 2 destroyed.` The same one-line change, rebased onto `main` first, plans as `Plan: 0 to add, 1 to change, 0 to destroy.`

## The model: plan compares your branch to state

The intuition most of us carry from code review is that a PR is a diff against `main`. The reviewer sees what the branch changes relative to the target, and anything the branch did not touch is out of scope. Plan does not work that way.

<div class="viz-label">what we assume vs what plan does</div>
<div class="card-grid">
<div class="viz-card accent-warn"><span class="vc-name">What review suggests</span><span class="vc-note">The branch changes one resource. Everything else on <em>main</em> is not this PR's business.</span><span class="vc-tag">git diff</span></div>
<div class="viz-card accent-err"><span class="vc-name">What plan actually does</span><span class="vc-note">Every object in <em>state</em> without a block in this branch's config is planned for destroy. Main is not consulted.</span><span class="vc-tag">config vs state</span></div>
</div>

State moves forward every time anything is applied. A branch does not. The longer a branch lives, the more objects exist in state that its config has never heard of, and each of them shows up in its plan as a deletion.

> A guard that lives in config cannot protect a resource from a branch that never had the config.

Most of the time this is noise you catch by eye: a resource someone added last week, a plan that says "1 to destroy", a reviewer who asks why. It turns dangerous when the new resources are the ones the reviewer does not think about, and the backend is exactly that. Nobody reading an app change expects a line about the state bucket.

## The approved plan is a second trap

The second DNSimple PR is the one I find more interesting. It had been approved, and its plan looked fine, because the plan was taken before the backend resources were in state. I reproduced that order of events too: plan and save the PR, then apply the backend change on `main`, then try to use the approved plan.

```text
# approved earlier
$ tofu plan -out=approved.tfplan
Plan: 0 to add, 1 to change, 0 to destroy.

# backend PR applied on main, then:
$ tofu apply approved.tfplan

Error: Saved plan is stale

The given plan file can no longer be applied because the state was changed by
another operation after the plan was created.

$ tofu plan
  # terraform_data.state_bucket will be destroyed
  # (because terraform_data.state_bucket is not in configuration)
  # terraform_data.state_kms_key will be destroyed
  # (because terraform_data.state_kms_key is not in configuration)
Plan: 0 to add, 1 to change, 2 to destroy.
```

OpenTofu does the right thing with the saved file: state changed, so the plan is refused. The danger is the pipeline around it. If your CI plans again at apply time, which many setups do because plan files expire or are not passed between jobs, the approval belongs to a plan that no longer exists. The reviewer approved "1 to change". The apply would run "2 to destroy".

## Four guards, cheapest first

None of these is new. What the incident shows is that you need more than one, because each covers a gap the others leave.

| Guard | What it catches | Where it lives |
|---|---|---|
| Rebase and plan again before apply | the stale branch itself | CI, before the apply job |
| Fail on unexpected deletes in the JSON plan | any destroy nobody asked for | CI, after plan |
| Deny deletion on the cloud side | everything that slips past the first two | bucket policy, SCP, key policy |
| Backend in its own state | app PRs never see backend resources at all | repo layout |

**Rebase check.** The cheapest guard is refusing to apply from a branch that is behind `main`. This exits 1 on a stale branch:

```bash
if ! git merge-base --is-ancestor origin/main HEAD; then
  echo "branch is behind origin/main: rebase and plan again"
  exit 1
fi
```

**Delete gate.** Plan output is for humans. The JSON plan is for CI. Any action list containing `delete` (a replacement is `delete` plus `create`) stops the job until a person says it is expected:

```bash
tofu show -json tfplan \
  | jq -r '.resource_changes[]
      | select(.change.actions | index("delete"))
      | .address' > deletes.txt
if [ -s deletes.txt ]; then
  echo "plan deletes:"; cat deletes.txt; exit 1
fi
```

Against the stale branch above it prints both addresses and exits 1. In a real pipeline you would add an allowlist or a label that a reviewer sets on purpose, so planned removals can still go through.

**Cloud-side deny.** `prevent_destroy` only exists inside the tool. A deny in the cloud holds no matter which branch, which tool or which human calls the API. For AWS that is a bucket policy statement denying `s3:DeleteBucket` to everyone except a break-glass role, plus an SCP or key policy that denies `kms:ScheduleKeyDeletion` for the state key.

```json
{
  "Sid": "DenyStateBucketDelete",
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:DeleteBucket",
  "Resource": "arn:aws:s3:::<state-bucket>",
  "Condition": {
    "ArnNotEquals": {
      "aws:PrincipalArn": "arn:aws:iam::<account-id>:role/<break-glass>"
    }
  }
}
```

**Separate state for the backend.** The structural fix: the resources that hold state live in their own root module with their own state, applied rarely and by few people. Application PRs then cannot plan a destroy for them, because those objects are not in the state they plan against.

## What AWS would and would not have stopped

Worth being precise here, because "it would have deleted the bucket" is not quite the whole picture. With the AWS provider, deleting a non-empty S3 bucket fails unless `force_destroy` is set, and a versioned state bucket is never empty. So the bucket itself may well have survived the apply.

The KMS key and the runner's identity have no such brake. A KMS key is not deleted at once: it goes into a waiting period of 7 to 30 days. But a key pending deletion cannot be used for encryption or decryption, and in DNSimple's setup the same key encrypts the state before it leaves the runner. The runner losing its identity in the same apply means the thing that would plan the fix cannot authenticate. You can cancel the key deletion and recreate the role by hand, but that is an evening nobody wants.

## The short version

`prevent_destroy` is a good guard. In the `destroy = false` post I called it the loud one, and it is, as long as the block exists in the branch you plan. Plan compares the branch to state, and state keeps moving while branches stand still. Make CI rebase and plan again before apply, fail on deletes nobody expected, put a deny in the cloud for the few resources you cannot lose, and keep the backend out of the state your app PRs touch.

Does your pipeline apply the plan someone approved, or a fresh one from a rebased branch? I would like to hear how others handle it, especially with plan files that expire between jobs.

Source: [DNSimple, "Migrating from HCP Terraform to OpenTofu: What We Learned"](https://blog.dnsimple.com/2026/12/hcp-terraform-to-opentofu-migration/), 18 December 2026.
