---
name: strata-plan-work
description: >
  Take one item of a StrataSpace plan (strata.space) and finish it: claim it,
  do the work, attach the pull request, submit, complete, then take the next.
  Use for "work the next plan item", "take item X of my plan", "pick up the
  next item for backend", or when given a plan id or an item id to work.
  Needs the plan tools on the StrataSpace MCP connection. No CLI required.
---

# StrataSpace plan work

Claim an item, finish it, claim the next. This skill covers the plan only.
How you build, test, review, commit and merge follows the rules of your
repository and the user's instructions.

The plan is the board. The item text is the claim result: work from it, not
from a copy. Keep no local file as plan state.

## Setup

- If `claim_next` is not in your tool list, the plan tools are not on this
  connection. Tell the user they need Plans on their account, the `plans`
  tool group (on by default while Plans is on, and a connection that names
  its groups must list `plans`), and read and write scope. Stop.
- Get the plan id from the user. Never guess it. An item id is optional.
- Before the first claim, confirm the plan and the item or agent profile with
  the user. A lead's or user's explicit request to work a named item counts as
  that confirmation.
- The plan's sources are in `sources[]` of the `plan_status` summary, or in
  `plan.sources[]` with `view: full`. The passages an item is cut
  from are its anchors in the claim result.
- When a lead or the user gave you a persona name, pass it as `persona` on each
  plan, inbox and channel call. The claim and each later command belong to
  that persona. A call as another persona is refused: the refusal can name the
  persona that holds the item.
- Build only an item that you have claimed. Do not start work on an item
  because you read its text. When the item you want has a dependency that is
  open, report it by title and link. When a lead gave you the item, stop and
  report to the lead. Otherwise take another item.

## Inbox

Messages for you wait in your Strata inbox. Strata does not push them into your context.

- When `inbox_read` is in your tool list, call it when your session starts, and again each time you finish a step or a plan item. Without it, skip this section.
- When `inbox_read` is in your tool list, call it before you claim an item.
- A line that starts with "Strata inbox:" can reach you as the last block of a Strata tool result, or as context from the Strata plugin. When you see it, finish the step you are in, then call `inbox_read`. Do not stop a write in the middle.
- Handle each entry, then call `inbox_ack` with the last sequence you handled.
- Use `waitSeconds` on `inbox_read` only while your work needs the answer. For a free-form reply that your work needs, call `inbox_read` with `waitSeconds`. When your work needs no answer, do not wait.
- Say that you see messages during work only after you saw the line "Strata inbox watch: ready for this session." in this session. Without it, you see inbox entries only when you call `inbox_read`.

## The loop

1. **Claim.** `claim_next` with `planId`, `agentProfile` (the `agent` the
   items name, such as `backend`) and `idempotency: { key }`, or `claim_item`
   with `itemId` and `idempotency: { key }` for a named item. After a timeout,
   repeat the call with the same key, and start work only when the receipt
   shows `liveness` `live`. `submitted` means you submitted already: go to
   Merge (step 6). When a lead gave you the item, report to the lead and wait. Any other liveness means the claim is
   gone: stop.
2. **Read.** The result holds the item: body, acceptance criteria, `rev`,
   anchors. Read `previousClaimEnd` first: it says why the last claim ended. Read each document and design section the
   item names. If one cannot be found, ask, and see "Questions".
3. **Work** until the acceptance criteria are met. When a later answer
   carries `sinceClaim` with `workChanged` true, read the item again with
   `plan_status` and `itemId` before you go on.
4. **Attach.** Open the pull request, then call `item_attach_evidence` with
   the fence and `evidence` `{ kind: "pullRequest", repo, number, url }`, where
   `repo` is `{ provider, repoId, fullName }`. The pull request is open until
   you report another state. The answer names the `evidenceId`.
5. **Submit.** `item_submit` with the fence, `rev` (the item revision in the
   latest answer that returned the item: `rev` of a short command answer,
   `result.item.rev` of a claim answer or of a command answer sent with
   `full: true` or from an older server, `item.rev` of `plan_status` with
   `itemId`) and `evidence: [evidenceId]`. Keep the `rev` of the submit
   result, the fence and the evidence id. A command answer carries `fence`
   while you hold the claim or the item is in review. A submitted item cannot
   be claimed again, and `plan_status` with `heldBy: me` no longer lists it.
6. **Merge.** The merge follows the rules of your repository. Wait until it
   shows on `origin`. Never complete before the work has merged.
7. **Complete.** Attach the pull request again with `item_attach_evidence`,
   with the same `repo` and `number`, `url` and
   `state: { kind: "merged", sha, base }`, where `sha` is the merge commit and
   `base` is the branch it merged into. The entry the item holds takes the new
   state. Then read the item again with `plan_status` and `itemId`, and call
   `item_complete` with the same fence, the `rev` of that read and the evidence
   id of the pull request. The `rev` can come from the latest answer that
   returned the item, such as the `rev` of the attach answer: read again only
   when another party could have changed the item. If it answers `evidenceRequired`, the
   item has no pull request that delivers it and shows merged: attach it with
   the merged state, name the evidence id of that pull request, and try again.
8. **Next.** When a lead gave you the item, report to the lead and stop. Do
   not call `claim_next` or take another item. Otherwise call `claim_next` with
   a new idempotency key. Stop when it answers `empty`.

The steps above are for a `code` item. A `document` or `operations` item has
no pull request and no merge: attach evidence that matches the kind, and
complete when the work is done. Completion needs the evidence of the item's
kind, in addition to any evidence the item body asks for. When the work has no
natural link, an `operations` item takes a note, or the link of the plan page
when the server has no note evidence. The plan page link is the `url` of
`plan_status`, or the web address where the user opens StrataSpace (for most
users `https://app.strata.space`) followed by
`/workspaces?next=%2Fplans%2F<planId>`:

- `document`: `{ kind: "documentRevision", docId, revision, note? }`
- `operations`: `{ kind: "link", url, note? }` or `{ kind: "note", text }`

A non-code item has no submit: complete it. "Stop after submit" applies only
to a code item.

When a lead gave you a code item, stop after submit and report to the lead:
the item title and the `itemUrl` of the result (the id is a second label), the
fence, the `rev` of the submit result, the evidence id and the pull request.
Attach the merged state and complete when the lead says the work has merged.
You complete with the persona you claimed with. Any other report to a person
names each item by its title and gives its link from the tool result (`itemUrl`
or `url`). The id is a second label only. Never build a link yourself.

## Claims

- The fence is `{ claimId: receipt.claim.id, epoch: receipt.claim.epoch }`.
  Send it on every command for the item.
- Only the holder completes or releases its claim. The holder is the persona
  that claimed.
- A refusal arrives as JSON in the tool error, `{ error, reason: { kind } }`.
  Act on `reason.kind`, not on the wording.
- A lost claim (`claimSuperseded`): stop work on the item. Never retry with
  the old fence.
- On `itemRevised`, read the item again, check the change against your work,
  and resend with the new `rev`.
- After a restart, `plan_status` with `heldBy: me` lists the items you still
  work. `claim_item` on an item you hold answers the same claim. An item you
  submitted is not listed and cannot be claimed. Complete it
  with the fence, `rev` and evidence id you kept.
- `empty` with `planComplete` means done only if `counts.pendingAdds` of
  `plan_status` is 0. Above 0, items wait for acceptance (a person, or the
  lead when the sponsor chose Auto), so the plan is not done: say so. The
  reason `waitingForAcceptance` says the same.
  Give the person the review link (`needsYouUrl` of `plan_status`) and stop.
  `graphInvalid` means the plan needs a fix: ask a person. The
  other reasons are waiting states: report the reason.
- Evidence limits: at most 16 ids on submit and 4 on complete.

## Idempotency keys

1 to 128 characters of letters, digits, `.`, `_`, `:` and `-`. Use
`<handle>.<runId>.<call>.<n>` with a fresh `runId` per run. Reuse a key only
to repeat the same call after a timeout. The same key with a different
request is refused with `idempotencyKeyReused`.

## Findings for other items

A finding that belongs to a later item goes into the plan: propose an
edit of that item with `propose_plan_changes`, or post it in the plan
channel (`planChannel` of the claim result) when `channel_post` is in your
tool list. Never keep it in a local note.

## When the item does not finish

- Blocked: `item_report_blocked` with the fence and why. The claim stays
  live. If you stop, call `item_release` with the fence and a reason, so the
  item does not stay stranded.
- Giving up: `item_release` with the fence and a reason.
- Report what happened, then claim the next item or stop, as the user asked.

## Questions

Never make a plan item to ask a question. Check the design and the plan
before you ask: the answer may be there. Write each question so that it stands
alone. Say what the thing is and why you need this person, give the options,
and give your recommendation. Name each item and document by its title and
give its link from the tool result. Choose the route:

- Chat: when you talk with one person now, ask in chat. Act on the answer at
  once. When you work in a shared plan channel, post a one-line receipt in
  `planChannel`. Do not ask the person to write the answer in the plan.
- Channel decision: for several people, a later answer or a record, call
  `channel_decide` in `planChannel` with a summary, the options, the people to
  ask and, if needed, `expiresAt` and `defaultOutcome`. Call `decision_wait`
  only when you are blocked now and stay live, and only on the
  `decisionId` of a decision that was posted. Otherwise report the item
  blocked (`item_report_blocked`), take unblocked work or end the turn. When
  `channel_decide` is not in your tool list, ask in chat.
- Gate: for a yes or no before an item starts or ends, ask the lead or a
  person to propose a gate on the item (`beforeClaim` or `beforeComplete`).
  The person sees Approve and Reject in Needs you.

When you wait for an answer from a person, keep the claim if you will go on
in this run, and say so. If you end the run without the answer, release the
item with `item_release` and a reason that says what you wait for.
