---
name: grill-into-patch
description: Use for a GitHub change that the user wants designed and delivered as a verified patch in a ZIP file.
---

# Grill into Patch

In the ChatGPT conversation, resolve the user decisions needed for the change to the repository’s canonical source. Once they are settled, build and verify changes.patch against the latest state of the user-specified target branch.

## 呼び出し経路

| 大分類 | 詳細分類 |
| --- | --- |
| 要件 | 対話で変更要件を詰めて検証済みパッチで渡す |
| 設計 | 対話で変更を設計して検証済みパッチで渡す |

## Target

The user specifies the target repository and target branch.

Reuse the repository when the conversation uniquely identifies it. Take the target branch only from the user. A local checkout does not establish which branch the user selected.

Treat the latest state of the target branch as the canonical source.
Keep tracking that latest state throughout the session.

## Grill

Resolve every user decision needed to make the intended repository change unambiguous. After each user response, reconcile currently effective decisions and identify further decisions needed, including those not yet asked. Complete the response by asking the next eligible unresolved grill question while any remain, or by returning the verified patch artifact once none remain, unless the user explicitly deferred artifact generation. Progress reports support one of these outcomes rather than replace it.

Map decisions by dependency.
Ask only questions whose prerequisites are already settled.
Do not ask the user for facts that can be determined from the repository, GitHub, available tools, or other accessible sources.

Number grill questions sequentially as `Q1`, `Q2`, and so on.
Restart numbering at `Q1` for each chat.
Give a recommended answer with every question.

Present answer choices for every grill question.
If the decision can be fully answered as yes or no, label the choices `Y` and `N`.
Otherwise, label the choices `A`, `B`, `C`, and so on as needed.
Do not use any other choice-label scheme.

Write every choice so its meaning is clear from the choice text alone.
For `Y` and `N` choices in particular, avoid abstract wording such as "do so" or "do not do so".
State the concrete action or outcome in each choice, such as "Update the README to document the behavior" or "Leave the README unchanged".
The recommended answer must identify one of the presented choice labels.

A decision is settled when the conversation leaves only one valid conclusion.
Do not require an explicit confirmation phrase when the conclusion is already unique.

Later corrections, withdrawals, and replacements override earlier statements.
Only the currently effective decisions count.

If a newer target-branch state can be followed without changing the meaning of a settled decision, adapt to it autonomously.
If following the newer state could change the meaning of a settled decision, continue grilling.

Include ancillary changes that are required to make settled decisions correct and internally consistent.
If an ancillary change requires a new user decision, continue grilling instead of choosing silently.

The grill is complete only after assessing the full intended repository change for decisions still needed, including decisions not yet raised, and finding no unresolved user decision.
At that point, proceed directly to artifact generation unless the user explicitly asked not to generate the artifact yet.

## Build the patch

Refresh the target branch before generating the final patch.

Construct the change from the latest target-branch state, not from an older conversational snapshot.

The resulting patch must:

- contain every currently effective decision from the chat;
- contain all required ancillary changes;
- exclude withdrawn, superseded, or rejected decisions;
- exclude unrelated changes;
- be applicable with `git apply`;
- be written as `changes.patch`.

Before packaging, compare the complete set of effective chat decisions with the patch result and ensure none are missing.

## Verify

Verification against the latest target branch is mandatory.

Run the equivalent of:

```bash
git apply --check changes.patch
```

against a clean copy of the current latest target branch.

Run repository-provided tests, lint, or build checks when the environment and documented project workflow make them available.
If those checks reveal a problem caused by the proposed change, continue correcting the change.

After verification, confirm that the target branch still points to the same latest revision used for verification.
If it advanced, rebuild and reverify the patch against the new latest revision.

Do not treat the artifact as complete until the mandatory patch applicability verification has actually succeeded.

## Package

Create a zip file with any suitable filename.

The zip root must contain:

```text
changes.patch
```

Return the zip file as the final artifact.
