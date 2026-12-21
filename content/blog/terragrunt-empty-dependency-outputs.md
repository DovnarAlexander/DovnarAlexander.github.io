---
title: "Terragrunt 1.3 lets a try() fallback reach apply"
date: 2026-12-21
slug: terragrunt-empty-dependency-outputs
excerpt: "Terragrunt 1.3 turns a dependency that was never applied into an empty outputs object, so an output read through try(), lookup() or can() quietly takes its fallback on apply, and this is how to find those reads before you upgrade."
tags: [Terragrunt, Terraform, IaC, DevOps, PlatformEngineering]
---

# Terragrunt 1.3 lets a try() fallback reach apply

Some errors are annoying right up until they disappear, and then you find out what they were holding up. `detected no outputs` is one of them. For years it stopped any Terragrunt unit whose dependency had never been applied, no matter how carefully you had wrapped the output in `try()`.

Terragrunt 1.3.0-rc1, released on 15 December 2026, removes it for most configurations. The change is deliberate and mostly good. It also means that a `try()` fallback you wrote for some other reason can now end up in a real `apply`, and the release notes say so in a warning box that is easy to scroll past.

<details class="deck-details">
<summary><span class="deck-chevron">▸</span>The 60-second version: flip through the deck<span class="deck-hint">7 slides · swipe →</span></summary>
<div class="deck" data-deck>
<div class="deck-track">
<section class="deck-slide ds-cyan"><span class="ds-kicker">The change</span><h3 class="ds-title">No outputs is no longer an error</h3><p class="ds-body">In 1.3 a <code>dependency</code> on a unit that was never applied returns an empty object instead of failing with <code>detected no outputs</code>.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">The catch</span><h3 class="ds-title">try() now gets its fallback</h3><p class="ds-body"><code>try(dependency.vpc.outputs.vpc_id, "default")</code> evaluates to <code>"default"</code>, and <code>apply</code> runs with it.</p></section>
<section class="deck-slide"><span class="ds-kicker">The rule</span><h3 class="ds-title">Which try() is risky</h3><p class="ds-body">The dependency is the first argument and nothing else reads it directly. Direct references still fail, as before.</p></section>
<section class="deck-slide ds-err"><span class="ds-kicker">One real catalog</span><h3 class="ds-title">76 blocks, 25 lines, 3 exposed</h3><p class="ds-body">One of the three was written for clusters with Karpenter switched off. In 1.3 it also fires when Karpenter is not applied yet.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">Second trap</span><h3 class="ds-title">outputs without allowed_commands</h3><p class="ds-body">The new <code>outputs</code> block hands its mock values to every command, <code>apply</code> included, unless you restrict it.</p></section>
<section class="deck-slide ds-cyan"><span class="ds-kicker">Before you upgrade</span><h3 class="ds-title">Grep, restrict, don't trust the validator</h3><p class="ds-body"><code>hcl validate --outputs-mocked</code> skips references inside <code>try()</code>. The grep is on you.</p></section>
<section class="deck-slide ds-ok"><span class="ds-tag">takeaway</span><h3 class="ds-title">A fallback is a decision</h3><p class="ds-body">A <code>try()</code> fallback is a value you have agreed to deploy.</p></section>
</div>
</div>
</details>

## What changed in 1.3

The 1.3 release candidate closes fourteen experiments. One of them is `empty-dependency-outputs`. Before it, a `dependency` block pointed at a unit with no state, or with state but no outputs, failed the run unless `mock_outputs` applied to the current command. Now `dependency.<name>.outputs` is simply an empty object.

The reason is reasonable. You can use a `dependency` block purely for ordering, reading nothing from it, and combine it with an `expansion` block to order a unit after a computed set of other units:

```hcl
dependency "upstream" {
  expansion {
    for_each = toset(["../vpc", "../rds"])
  }

  config_path = each.value
}
```

That used to need a separate `dependencies` block. Fair enough. The sentence after it in the release notes is the one to read twice: a configuration that reads an output "only through `try`, `lookup`, or `can`, now runs where it failed with `detected no outputs` before, `apply` included." And the warning box:

```hcl
# While vpc is not applied, this evaluates to "default",
# and apply runs with that value.
vpc_id = try(dependency.vpc.outputs.vpc_id, "default")
```

<div class="viz-label">vpc has never been applied</div>
<div class="flow">
<div class="flow-step" style="--fs-accent: var(--color-cyan)"><span class="fs-probe">outputs = {}</span><span class="fs-role">the dependency returns an empty object instead of an error</span></div>
<div class="flow-arrow">→</div>
<div class="flow-step" style="--fs-accent: var(--color-warn)"><span class="fs-probe">try() falls back</span><span class="fs-role"><code>vpc_id</code> is missing, so the second argument wins</span></div>
<div class="flow-arrow">→</div>
<div class="flow-step" style="--fs-accent: var(--color-err)"><span class="fs-probe">apply runs</span><span class="fs-role">with <code>"default"</code> as a real input</span></div>
</div>

Before 1.3 the same line was harmless on `apply`. The dependency failed before `try()` ever got to choose, so the fallback only kicked in for narrower cases, like a disabled dependency or an output missing from state that otherwise existed. The error was doing safety work that nobody had assigned to it.

## Which try() is the risky one

Not every `try()` near a dependency is a problem. The direct reference still fails, so does a `try()` where the dependency is the *fallback* rather than the guarded value. It is the shape in the last row that changed:

| Expression | vpc never applied, 1.2 | vpc never applied, 1.3 |
|---|---|---|
| `dependency.vpc.outputs.vpc_id` | fails | fails |
| `try(values.vpc_id, dependency.vpc.outputs.vpc_id)` | fails | fails (both arguments error) |
| `try(dependency.vpc.outputs.vpc_id, "default")` | fails | `"default"` on apply |
| `lookup(dependency.vpc.outputs, "vpc_id", "default")` | fails | `"default"` on apply |

There is one more condition. If the same unit reads the same dependency directly somewhere else, that direct read still fails the run, and the `try()` lines next to it are protected by accident. A dependency is exposed when *every* read of it sits inside `try`, `lookup` or `can` as the guarded expression.

## What I found in a real catalog

Before writing this I ran the grep on the Terragrunt infrastructure catalog I work on day to day. It is pinned to Terragrunt 1.1.6, so nothing here has happened yet. That is the point of looking now.

```bash
grep -rnE --include='*.hcl' '(try|lookup|can)\(\s*dependency\.' . \
  | grep -v -e .terragrunt-cache -e .terragrunt-stack
```

<div class="viz-label">one catalog, before the upgrade</div>
<div class="card-grid">
<div class="viz-card accent-cyan"><span class="vc-name">76</span><span class="vc-note"><code>dependency</code> blocks across 320 HCL files.</span><span class="vc-tag">scope</span></div>
<div class="viz-card accent-warn"><span class="vc-name">25</span><span class="vc-note">Lines where a dependency read sits inside <code>try</code>, <code>lookup</code> or <code>can</code>.</span><span class="vc-tag">grep hits</span></div>
<div class="viz-card accent-err"><span class="vc-name">3</span><span class="vc-note">Dependencies (5 lines) read <em>only</em> through a fallback, with no direct read to protect them.</span><span class="vc-tag">exposed</span></div>
</div>

20 of the 25 hits were safe: the same unit also read that dependency directly somewhere, and the direct read still fails. The other shape from the table, with the dependency as the fallback (`try(values.vpc_id, dependency.vpc.outputs.vpc_id)`, an override pattern for standalone use), is common in this catalog too, but this regex does not even match it, and it fails anyway.

The remaining five lines read three dependencies with no direct read anywhere in the unit. Two of those lines look like this:

```hcl
namespace            = try(dependency.karpenter.outputs.namespace, "kube-system")
service_account_name = try(dependency.karpenter.outputs.service_account_name, "karpenter")
```

The `dependency "karpenter"` block above it has `enabled = try(values.karpenter_enabled, true)`, and a comment explaining that Karpenter is switched off on one cluster tier. So the fallback has a job: when Karpenter is disabled, use sensible defaults. In 1.3 the same expression also fires when Karpenter is enabled but has not been applied yet, for example when someone applies this one unit by hand, or a filtered run leaves the Karpenter unit out. Same line, second meaning, no diff.

Is `kube-system` the right answer in that second case? Sometimes. What changed is that `apply` no longer stops to ask.

## The second trap: the new outputs block

The same release graduates the `outputs` block, which lets a unit declare its own outputs and the mock values its dependents see before it is applied. For mocks it is a better home than copying `mock_outputs` into every dependent. It also has a default worth knowing:

```hcl
# vpc/terragrunt.hcl
outputs {
  mock_strategy {
    allowed_commands = ["validate", "plan"]
  }

  output "vpc_id" {
    mock_value = "vpc-mock-id"
  }
}
```

Without `allowed_commands`, the mock values go to every command, `apply` included. A dependent that reads `dependency.vpc.outputs.vpc_id` directly, the "safe" shape from the table above, would then get `"vpc-mock-id"` on apply instead of an error. The release notes put this in a second warning box. With `allowed_commands = ["validate", "plan"]`, an apply of the dependent fails until `vpc` has real outputs in state, which is what you want.

The catalog above does not use `outputs` blocks yet, but all 76 of its `dependency` blocks already set `mock_outputs_allowed_terraform_commands` without `apply` in the list. That habit protects direct reads. It does nothing for the `try()` lines, because those never ask for a mock: they get an empty object and pick the fallback.

## Why validation won't catch it

The obvious CI move is `terragrunt hcl validate --outputs-mocked`, which reports dependency output references that have no mock value. I would add it anyway, but not for this. Its documentation says plainly that the check skips references inside `try()` and `can()`, and that it does not read `allowed_commands` at all. The companion `--outputs` check skips `try()` and `can()` too, and does not see reads through `lookup()`.

So the one class of expression that changed behaviour in 1.3 is exactly the class both validators are designed to step around. That is not a bug in the validators. `try()` means "I have handled the missing case", and the tool believes you.

> A `try()` fallback is a value you have agreed to deploy.

## Before you upgrade

<ul class="checklist">
<li>Run the grep above and sort every hit into three piles: dependency is the fallback, dependency is also read directly, dependency is read only through a fallback.</li>
<li>For the third pile, ask one question per line: would I ship this fallback to production on purpose? If yes, leave it and add a comment saying so. If no, reference the output directly.</li>
<li>Where a direct reference breaks <code>plan</code> on a fresh environment, add <code>mock_outputs</code> or an <code>outputs</code> block restricted to <code>["validate", "plan"]</code>, never one that includes <code>apply</code>.</li>
<li>Give every new <code>outputs</code> block an explicit <code>allowed_commands</code>.</li>
<li>Add <code>hcl validate --outputs-mocked</code> to CI for what it does check, and keep the grep for what it does not.</li>
</ul>

## The feature is still right

None of this is an argument against the change. Ordering a unit after another without reading its outputs is a real need, and failing a run because a dependency has nothing to say was always a little absurd. Making the empty case an empty object is the honest model.

What it removes is a guard that was never designed as one. If your configuration was safe because the error fired first, it was safe by accident, and 1.3 is when the accident stops. I would much rather find that out with a grep in December than from an apply that used `"default"` for a VPC ID.

---

Run the grep on your own Terragrunt repo before 1.3 goes final. If you find a fallback you would not ship to production, I would like to hear what it was. Find me on [LinkedIn](https://www.linkedin.com/in/dovnaralex).
