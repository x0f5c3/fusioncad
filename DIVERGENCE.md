# FusionCAD divergence from FreeCAD

This repository is a fork of [`FreeCAD/FreeCAD`](https://github.com/FreeCAD/FreeCAD). This note captures, at a high level, how far the fork currently diverges from upstream and how difficult it should be to keep the FusionCAD-specific functionality while staying current with upstream FreeCAD.

## Snapshot used for this assessment

- Date: 2026-03-08
- Upstream repository: `FreeCAD/FreeCAD`
- Upstream branch compared: `main`
- Fork branch compared: `origin/main`
- Common ancestor: `e3857b11a131a4c165851f4ceaafca94ff39badf`
- Common ancestor date: 2026-02-20

## Quantitative divergence

At the time of this snapshot, `origin/main` is:

- **2 commits ahead** of upstream FreeCAD
- **246 commits behind** upstream FreeCAD

Those two fork commits are:

1. `b70db7ee04` — `Add Fusion360-style UI and PartDesign features`
2. `c652f72450` — `Update README image paths and alt text`

The functional divergence is concentrated in a single large feature commit. Relative to the merge-base with upstream, that commit series changes:

- **150 files**
- **12,734 insertions**
- **249 deletions**

## Where the fork diverges

Most of the functional divergence is in a few high-value areas:

### 1. PartDesign unified modeling and direct editing

This is the largest and most important fork-specific area.

- `src/Mod/PartDesign` changed in **68 files**
- New unified operations:
  - `FeatureUnifiedExtrude*`
  - `FeatureUnifiedRevolve*`
  - `FeatureUnifiedSweep*`
  - `FeatureUnifiedLoft*`
- New direct face-editing operations:
  - `FeatureOffsetFace*`
  - `FeatureDeleteFace*`
  - `FeatureReplaceFace*`
  - `FeatureMoveFace*`
  - `FeatureSplitFace*`
- Matching task panels, view providers, and command wiring were added in `src/Mod/PartDesign/Gui`

This is the core new functionality that would need to be preserved in any future upstream sync.

### 2. Fusion-style GUI shell and interaction model

The general GUI layer also diverges substantially.

- `src/Gui` changed in **57 files**
- Added FusionCAD-specific UI components such as:
  - `FusionUIManager`
  - `FusionTimeline`
  - `FusionNavigationBar`
  - `FusionMarkingMenu`
  - `CommandSearchDialog`
  - `FusionNavigationStyle`

These changes overlap with active upstream GUI code, which increases merge risk.

### 3. Sketcher integration

The fork also modifies Sketcher behavior to support the new workflow.

- `src/Mod/Sketcher` changed in **9 files**
- Relevant files include:
  - `SketchObject.cpp`
  - `EditModeCoinManager*`
  - `SnapManager*`
  - `ViewProviderSketch*`

This matters because Sketcher is tightly coupled to the PartDesign user flow in FusionCAD.

## What this means in practice

The fork is **not broadly scattered across the whole codebase**, but it does touch some of the **highest-churn upstream areas**:

- `src/Gui`
- `src/Mod/PartDesign`
- `src/Mod/Sketcher`

That combination means:

- The total amount of fork-specific code is still relatively manageable.
- The cost of staying current is driven more by **merge friction in core UI and modeling code** than by raw line count.

## Estimated effort to keep the new functionality while catching up

### One-time catch-up to current upstream

Because the fork is already **246 upstream commits behind**, catching up now is likely a **medium-to-large integration task**, not a trivial fast-forward.

Reasonable estimate:

- **Best case:** a few focused days if conflicts are mostly mechanical
- **Likely case:** **1-2 engineer weeks**
- **Worst case:** longer if upstream changed the same PartDesign, Sketcher, and GUI paths in incompatible ways

The likely work items are:

1. Rebase or merge the large FusionCAD feature commit onto a newer FreeCAD base
2. Re-resolve conflicts in `src/Gui`, `src/Mod/PartDesign`, and `src/Mod/Sketcher`
3. Re-test unified modeling commands and face-editing features end-to-end
4. Re-validate any custom shortcuts, navigation, and selection behavior

### Specific assessment: moving to FreeCAD 1.1

If the target is not current upstream `main`, but the FreeCAD 1.1 line specifically, the job gets **harder**, not easier.

Snapshot used for this comparison:

- Date: 2026-04-08
- Upstream release branch: `releases/FreeCAD-1-1`
- Upstream release tag: `1.1.0`
- Common ancestor with `origin/main`: `af2d42a4aa4ad7401f2c426401539a99f80e3e84`
- Common ancestor date: 2025-11-05

Relative to FreeCAD 1.1, `origin/main` is:

- **1,178 commits ahead** of `releases/FreeCAD-1-1`
- **622 commits behind** `releases/FreeCAD-1-1`
- **1,178 commits ahead** of tag `1.1.0`
- **568 commits behind** tag `1.1.0`

This is important because it means FusionCAD is no longer just a small feature delta on top of the 1.1 release line. It already includes a large amount of post-1.1 development history from the FreeCAD development branch.

From the common base to the current heads:

- `origin/main` changed **3,487 files**
- `releases/FreeCAD-1-1` changed **1,755 files**
- **1,631 files** were changed on both sides

That overlap includes many files in the most conflict-prone areas:

- `src/Mod/PartDesign` — **69 overlapping files**
- `src/Mod/Sketcher` — **96 overlapping files**
- many overlapping files throughout `src/Gui`

In practice, that means "catch up to FreeCAD 1.1" is not a normal forward sync. It is much closer to:

1. taking a fork that already follows newer FreeCAD development work,
2. moving it onto an older stable branch,
3. and then reapplying the FusionCAD-specific UX and PartDesign changes without losing dependencies on newer upstream code.

Reasonable estimate for a FreeCAD 1.1 target:

- **Best case:** 1-2 engineer weeks if the scope is reduced to a narrow subset of FusionCAD features
- **Likely case:** **3-6 engineer weeks**
- **Worst case:** longer, if key FusionCAD behavior depends on APIs or GUI/Sketcher internals that only exist on newer FreeCAD development commits

So if the goal is strictly **"run on FreeCAD 1.1"**, this should be treated as a **backport project**, not a routine merge.

### Ongoing maintenance after the catch-up

If the fork continues to drift for long periods, the same problem will repeat. After the initial catch-up, keeping up with upstream should be much cheaper if merges happen regularly.

Reasonable estimate after the code is rebased cleanly:

- **Low ongoing cost** if syncing weekly or biweekly
- **Moderate ongoing cost** if syncing monthly
- **High recurring cost** if syncing only after many months of upstream movement

In other words, the fork looks maintainable, but only if upstream integration becomes a routine activity instead of an occasional large event.

## Risk assessment

### Lower-risk parts to preserve

- New standalone PartDesign feature classes
- New task panels and view providers
- Branding assets and documentation

These are relatively self-contained.

### Higher-risk parts to preserve

- Changes inside existing FreeCAD GUI entry points
- Command dispatch in `src/Mod/PartDesign/Gui/Command.cpp`
- Sketcher interaction and preview behavior
- Navigation and selection behavior in shared GUI code

These areas are more likely to conflict with future upstream development.

## Recommended strategy

To retain the new functionality while staying close to FreeCAD upstream:

1. **Keep the FusionCAD delta small and explicit**
   - Preserve the new functionality as isolated classes and command registrations where possible.
   - Avoid spreading Fusion-specific behavior across more shared upstream files than necessary.

2. **Treat PartDesign features as the protected core**
   - The unified extrude/revolve/sweep/loft and face-editing tools are the main value of the fork.
   - Those features should be preserved first if any refactoring is needed during rebases.

3. **Minimize invasive GUI customizations**
   - The more FusionCAD behavior lives in shared `src/Gui` plumbing, the more expensive every upstream sync becomes.
   - If practical, keep custom GUI behavior behind isolated classes or opt-in integration points.

4. **Sync with upstream frequently**
   - Smaller, more frequent merges will reduce conflict cost far more than any one-time cleanup.

5. **If targeting FreeCAD 1.1, start from 1.1 and replay the FusionCAD delta**
   - A direct merge from the current FusionCAD branch down onto `releases/FreeCAD-1-1` would pull in too much unrelated development history.
   - A safer plan is to branch from FreeCAD 1.1 and then port the FusionCAD-specific feature set deliberately, validating dependencies as each piece is reintroduced.

## Bottom line

FusionCAD does **not** currently look like a deeply independent long-lived fork with thousands of custom commits. Instead, it looks like:

- a **small number of fork commits**
- carrying a **meaningful but still bounded feature delta**
- concentrated in **high-conflict upstream areas**

So the answer is:

- **The fork diverges from FreeCAD in important ways, but not yet in an unmanageable way.**
- **Retaining the new functionality while staying current with FreeCAD should be feasible.**
- **The main cost is integration discipline, not re-implementing the features from scratch.**

## Reproducing the numbers

The snapshot above was derived with local Git comparisons against `FreeCAD/FreeCAD`:

```bash
git fetch origin main:refs/remotes/origin/main
git remote add upstream https://github.com/FreeCAD/FreeCAD.git
git fetch upstream main
BASE=$(git merge-base origin/main upstream/main)
git rev-list --left-right --count origin/main...upstream/main
git diff --shortstat "$BASE"..origin/main
git diff --name-only "$BASE"..origin/main

git fetch upstream releases/FreeCAD-1-1:refs/remotes/upstream/releases/FreeCAD-1-1
BASE_11=$(git merge-base origin/main upstream/releases/FreeCAD-1-1)
git rev-list --left-right --count origin/main...upstream/releases/FreeCAD-1-1
git rev-list --left-right --count origin/main...1.1.0
```
