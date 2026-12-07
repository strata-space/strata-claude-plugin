---
name: strata-plan-lead
description: >
  Run a StrataSpace plan (strata.space) with a team of agents: read what is
  ready, give each ready item to one worker, review, merge, complete, and
  turn findings into proposed edits. Use for "run this plan with a team",
  "lead the plan", "work the plan in parallel", "dispatch the ready items".
  Needs the plan tools on the StrataSpace MCP connection and a host that can
  start worker agents. No CLI required.
---

# StrataSpace plan lead

One lead agent runs a plan with worker agents. Each worker follows
`strata-plan-work`. How code is built, reviewed and merged follows the rules
of your repository and the user's instructions.

The plan is the board. Read state from the plan tools only. Keep no local
file or folder as plan state, and give a worker no copy of an item: it reads
the item from its own claim result.

## Setup

- If `plan_status` and `claim_item` are not in your tool list, tell the user
  they need Plans on their account, the `plans` tool group selected on the
  MCP connection, and read and write scope. Stop.
- Get the plan id from the user. Before the first write (a claim or an accept),
  confirm how many workers to run and which agent profiles they take.
- Give each worker its own persona. Read `list_personas`, then pick or make
  (`create_persona`, with a name only) one persona for each worker. Never run
  two workers on one persona, and never give a worker your own persona. Tell
  each worker to pass its persona as `persona` on each plan, inbox and channel
  call. The persona names are those of your sponsor, so you may pass a
  worker's persona name too (see Complete). The persona tools are in the
  `channels` group: when `create_persona` is not in your tool list, ask the
  user for one persona name for each worker, or to add `channels` to the tool
  groups.

## Inbox

Messages for you wait in your Strata inbox. Strata does not push them into your context.

- When `inbox_read` is in your tool list, call it when your session starts, and again each time you finish a step or a plan item. Without it, skip this section.
- When `inbox_read` is in your tool list, call it before you claim an item.
- A line that starts with "Strata inbox:" can reach you as the last block of a Strata tool result, or as context from the Strata plugin. When you see it, finish the step you are in, then call `inbox_read`. Do not stop a write in the middle.
- Handle each entry, then call `inbox_ack` with the last sequence you handled.
- Use `waitSeconds` on `inbox_read` only while your work needs the answer. For a free-form reply that your work needs, call `inbox_read` with `waitSeconds`. When your work needs no answer, do not wait.
- Say that you see messages during work only after you saw the line "Strata inbox watch: ready for this session." in this session. Without it, you see inbox entries only when you call `inbox_read`.
- The inbox belongs to the persona, not to the session. Each worker reads and acks its own inbox with its persona. You read and ack yours.

## The run

Each message to the user or to a worker names an item by its title and gives
its link from the tool result (`itemUrl` or `url`). The id is a second label
only. Never build a link yourself.

1. **Frontier.** `plan_status` with `planId` gives the ready items and the
   next pick for each agent profile, one per profile. With several workers
   of one profile, use `view: full`, or read again after each claim.
2. **Dispatch.** Give each ready item to one worker: the plan id, the item
   title, link and id, the persona of that worker and `strata-plan-work`. Take
   the link from `url` of `plan_status` with `itemId`, because a frontier pick
   and a row of `view: full` have none. The
   worker claims it with `claim_item` as its persona and holds its own claim.
   Never claim an item for a worker. Do not give two workers items that
   conflict.
3. **Report.** After submit, each worker reports the item title and link, the
   fence, the `rev` of the submit result, the evidence id, the pull request and
   what it tested. Keep these: a submitted item cannot be claimed again.
4. **Review.** Review the pull request as your repository requires.
5. **Merge** the pull request, as your repository and the user allow. Wait
   until the merge shows on `origin`.
6. **Complete.** The holder of the claim attaches the pull request again with
   `state: { kind: "merged", sha, base }` (the merge commit and the branch it
   merged into), then completes the item with its fence, the item revision (the `rev` of the attach answer, or `item.rev` of
   `plan_status` with `itemId`) and the evidence id of the pull request. `evidenceRequired` means the
   item has no delivering pull request that shows merged: attach it first and
   name the evidence id of that pull request.
   The fence pins the persona that claimed the item. A call as another persona
   is refused, and the refusal can name the persona that holds the item.
   - Tell the worker to attach the merged state and complete, with its own
     persona.
   - If the worker has stopped, you may do it for the worker: pass the
     worker's persona name as `persona` on the attach and the `item_complete`
     call, with the fence, the evidence id and the item revision (the `rev` of
     the attach answer, or `item.rev` of `plan_status` with `itemId`). Take the fence and the evidence id from the worker's report. If the
     worker stopped before it submitted, `claim_item` as the worker's persona
     answers the same claim. After submit, `claim_item` with a new key is
     refused, and a repeat with the original key returns the same receipt:
     complete with the reported values.
   - If you cannot act as the worker's persona, ask a person to revoke the
     claim, then give the item out again.
7. **Next.** Read the frontier again and dispatch. Stop when nothing is
   ready and nothing is in flight. Before you stop, do "Accept for your
   sponsor": a ready milestone that is not accepted, or a proposal that waits,
   means the plan is not finished.

## Accept for your sponsor

`plan_status` with `planId` (the summary view) shows `agentMode`. It is the
mode that your sponsor chose for their agents on this plan: `auto` or `ask`.

- `auto`: accept the proposals that wait with `accept_proposals`, and each
  milestone that is ready and not accepted (`milestones[].ready`, not
  `accepted`) with `accept_milestone`.
  - Proposals: take `proposalId` and `proposalRev` from the results of your own
    `propose_plan_changes` calls, or `id` and `proposalRev` of a pending entry
    in `proposals` of `plan_status` with `itemId`. Take `basePlanRev` from
    `rev` of the summary. No tool lists the other pending proposals: give the
    person the review link (`needsYouUrl`) for those.
  - Milestones: take `milestoneId` and `milestoneRev` from `milestones[].id`
    and `.rev` of the summary.
  - Use a new idempotency key for each batch of `accept_proposals`. After a
    lost answer, send the same batch again with the same key.
  - `agentNeedsPerson` lists proposals that a person must decide, and nothing
    is accepted: send the other proposals again. When all of them are blocked,
    give the person the review link for them, and go on with the ready items
    and milestones. `agentBatchTooLarge`: send fewer proposals in each call.
    When one proposal alone is refused, give the person the review link for it.
    `planRevised`, `proposalsChanged`, `milestoneRevised`,
    `acceptanceInProgress`: read again, then send again once with the current
    revisions. `milestoneNotReady`: wait for its items. `agentModeAsk`: the
    mode is `ask` now, so do as in `ask`.
  - Any other refusal: give the person the review link, and do not try again.
- `ask`: do not accept. Give the person the review link (`needsYouUrl`) when
  the summary has it, and go on with the work that does not wait for the
  accept.

When an accept is refused because of the mode, tell the user one time that the
sponsor can choose Auto for agents on the plan page. Never ask for it at each
start.

The result of `accept_proposals` has no title and no link. The result of
`accept_milestone` has `milestone.title` and no link. Keep the titles from
before the accept, and link the plan with `url` of the summary or an item with
`url` of `plan_status` with `itemId`. When `channel_post` is in your tool list
and you know the id of the plan's channel (from the user, or from `planChannel`
of a claim result that a worker gave you), post there what you accepted, by
title. Otherwise tell the user in this conversation.

## Findings for later items

A finding that belongs to a later item becomes a proposed edit of that item
(`propose_plan_changes`, dry run first), or a post in the plan channel when
`channel_post` is in your tool list. Never a local note.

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
  `decisionId` of a decision that was posted. Otherwise dispatch unblocked
  items or end the turn. When `channel_decide` is not in your tool list, ask
  in chat.
- Gate: for a yes or no before an item starts or ends, propose a gate on the
  item (`gates`, with `stage` `beforeClaim` or `beforeComplete` and the
  `approver`). The person sees Approve and Reject in Needs you.

## Stop and ask a person

- Nothing is ready or claimable and you hold no claim. When `plan_status`
  shows that the plan waits for a person to accept proposals (a frontier entry
  that answers `waitingForAcceptance`, or `counts.pendingAdds` above 0 with no
  live item), the plan is not done. When `agentMode` is `auto`, accept the
  proposals and milestones that you can name (see "Accept for your sponsor"),
  and read the frontier again when an accept succeeded. Give the person the
  review link (`needsYouUrl`) and stop when `agentMode` is not `auto`, or when
  no accept succeeded and the proposals that wait are ones you cannot name or
  that a person must decide. Proposals that wait for acceptance are not a
  reason to stop while an accepted item is ready.
- `claim_next` or `plan_status` reports a waiting state you cannot clear:
  paused, gated, blocked by dependencies, no matching profile, or
  `graphInvalid`.
- A worker reports an item blocked, wrong item text, or an open design
  question.
- Review finds the item cannot meet its acceptance criteria.
- A claim must be revoked.

## Never

- Accept a proposal or a milestone when `agentMode` is not `auto`. A person
  with manage access does that.
- Deploy or release. A person does that.
- Complete an item before its work has merged.

Items that are not `code` (`document`, `operations`) have no pull request and
no merge: the worker attaches the evidence the kind names and completes when
the work is done.
