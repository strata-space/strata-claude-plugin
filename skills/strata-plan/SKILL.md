---
name: strata-plan
description: >
  Make a StrataSpace plan (strata.space), ad hoc from a description or from a
  StrataSpace document, and write its items as proposals for a person to
  accept. Use for "make a plan for X", "turn this doc into a plan", "break
  this design into plan items", "add items to my plan", "revise these
  proposals". Needs the plan tools on the StrataSpace MCP connection. No CLI
  required.
---

# StrataSpace plan

Make a plan and write its items. The agent proposes. A person with manage
access to the plan accepts. This skill never accepts a proposal.

The plan tools carry their own rules in their descriptions. Read them, and
follow this skill for the order of calls.

## Prerequisite check

If `create_plan` and `propose_plan_changes` are not in your tool list, stop
and tell the user what the plan tools need:

- Plans must be available on their StrataSpace account.
- The `plans` tool group is on by default while Plans is on. A connection
  that names its groups, with the `X-Strata-Tool-Groups` header or the
  `groups` parameter of the MCP URL, gets only the groups it names: the
  user adds `plans` to the list.
- The sign-in must grant write scope.

Do not edit the MCP config yourself.

## Ask first

Ask only what the user left out. A full request that names what to make (the
plan, its source or description, where it goes) is the yes: go on without
asking again. If you need to ask, ask for these, as the user did not say them:
the plan title (at most 200 characters), the folder for the plan (`folderId`,
and without it the plan goes in the user's personal folder), the repositories the
work lands in (at most 4, each with its connection and its repository) and
the kinds of agent that do the items (at most 16, such
as `backend`, at most 64 characters each). Do not set `supersedes`: an agent
cannot supersede a plan.

A plan with no repositories is allowed. Then every item sends `touches: []`,
because each touch names a `repoId`.

Each later write that saves proposals needs its own yes, unless the user's
request already covered it.

To add to an existing plan, get its id from the user, read it with
`plan_status`, and go to "Write the items". If `plan_status` shows that the
plan waits for a person to accept proposals (a frontier entry that answers
`waitingForAcceptance`, or `counts.pendingAdds` above 0 with no live item), the
plan is not done: give the person the review link (`needsYouUrl`) and stop,
unless the user asked you to add more items.

## Start: from a StrataSpace document

1. When the user gives a document id, read it with `read_document` at once.
   Use `find` only to locate a document the user described. Read the whole
   text: when the answer is an outline or a compressed result, read each
   section until you hold the full text. Never quote or propose from an
   outline.
2. Call `create_plan` with the document as `sourceDocId`, the answers above
   and `idempotency: { key }` with a fresh key. A retry with the same key and
   request returns the same plan.
3. Cite the source: put each passage an item comes from in that item's
   `excerpts`, with its text and heading path. Quote the document as it is
   now, and only text that every reader of the document can see. An excerpt
   with no `docId` cites the one source of the plan that is not purged. It
   answers `sourceUnavailable` when the plan has no such source, has two or
   more, or the source cannot be read: then name the `docId` on each excerpt.
   When the `propose_plan_changes` description says that an excerpt may name a
   document that is not a source of the plan, `docId` may name such a document
   if it belongs to the plan's company and you can read it. The accept adds it
   as a source. Without that text, cite only a source of the plan. A section
   name in the body is not a citation.

## Start: ad hoc

The user describes the work and names no document. Call `create_plan` with
no `sourceDocId`. The plan has no source, so items carry no excerpt, except a
passage of a document that the `propose_plan_changes` description lets you cite
(see above). Do not write a document only to have text to cite.

## Write the items

Each item has a `kind`, and the kind says how it is done:

- `code`: a change to code. It is done by a merged pull request.
- `document`: a change to a document. It completes with a document revision.
- `operations`: work outside code and documents. It completes with link
  evidence, or with a note when the work has no natural link.

Steps:

1. Draft milestones and every item. Each item has a body that says what to do
   and the traps, and acceptance criteria that a test or a command can check.
   For a non-code item, the criteria ask for the evidence its kind needs: an
   `operations` item asks for a link, or a note when the work has no natural
   link, and a `document` item asks for a
   document revision. Do not encode open questions as plan items (see
   "Questions").
2. Count the items and the milestones. More than 25 items or more than 10
   milestone drafts: use the draft route below, not these steps.
3. Call `propose_plan_changes` with `dryRun` true. A dry run saves nothing.
4. Fix each violation in the results and in `validation`.
5. Send the call with `dryRun` false. Read its result row by row: a row can
   be rejected in the live call even after a clean dry run, for example when
   the source changed. Fix each rejected row, send it again under a new
   `proposalKey`, and report what is saved and what is not.

Draft route: write the whole draft as one `strata-plan-draft` code block in
a StrataSpace document, and check it with `validate_plan_draft`.

1. Read `valid`, `rowProblems`, `rowConflicts` and `capacity` of the check.
   `valid` stays true with `rowConflicts`: a row whose proposal was saved
   before with other content is not saved again. Correct the saved proposal
   first: withdraw it if you made it, or ask a person to revise it. Then give
   the draft row a new `proposalKey`. When `revise_proposal` is in your tool
   list, you can also revise your own saved proposal with it.
2. Save with `import_plan_draft` and the `draftHash` of the check. Repeat the
   import with the same hash until `remaining` is 0.
3. After every import read `conflicts` and `stoppedBy`. `remaining` can be 0
   while `conflicts` holds rows that are not saved. If `stoppedBy` is set,
   stop and report it. Report every conflict.

A row may cite excerpts as in a propose call, and a row with no excerpt is
fine. Inside a draft, name another row of the draft by its `proposalKey`, and
an item already in the plan by its item id. The draft document only carries
the draft: it is not a source of the plan.

## Rules

- Each new edit needs a new `proposalKey`. A dry run saves no key, so the
  live call may reuse the keys of the dry run. Once a proposal is saved, its
  key with changed content is refused with `idempotencyKeyReused`, in a dry
  run too. Proposals are saved one by one: after a live call, give a new key
  to each saved proposal you change.
- A pending add cannot be changed by a new proposal (`staleProposal`). To
  change a pending proposal of your own, call `revise_proposal` when it is in
  your tool list, with the `proposalRev` you last read and the new content. It
  keeps the proposal id and key, and other proposals that name it stay valid.
  When `revise_proposal` is not in your tool list, withdraw the proposal with
  `withdraw_proposal` (`planId`, `proposalId` and the `proposalRev` you last
  read) and propose it again under a new key, with each item that names it.
- To add to the body or the acceptance criteria of an item in an edit, send
  `appendBody` or `addAcceptanceCriteria` in its patch when the
  `propose_plan_changes` description names them. They apply to the text as it
  stands when the edit is accepted. `body` and `acceptanceCriteria` replace the
  whole value.
- Name an add of the same call by its `proposalKey`.
- A dependency means "done first". When an item needs what another provides,
  name the capability in `provides` and `needs`.
- A conflict means two items cannot be worked at the same time. A shared
  folder, locale file or registry file is not a conflict. `touches` is a hint
  for conflict detection, not the bound of the work.
- An item cannot depend on an item it also conflicts with (`depAndConflict`).
- When a mock covers an item, name the mock and its frame at the top of the
  item body.
- Traps cover who may call the surface, which tenant each read and write
  belongs to, and what a retry does, not only conventions.
- `schedule: parked` keeps an item out of each claim until an edit sets
  `active`.

## Bounds

25 proposals and 10 milestone drafts per call. A draft holds at most 500
proposals, 50 milestone drafts and 1 MB, and one import saves at most 100.
A plan holds at most 500 live items. Per item: body 16 KiB, 20 acceptance
criteria of at most 500 characters, 16 `touches` of at most 256 characters,
8 excerpts, 32 dependencies, conflicts and needs together, 8 `provides` and
8 `needs`.

## Questions

Never make a plan item to ask a question. Check the design and the plan
before you ask: the answer may be there. Write each question so that it stands
alone. Say what the thing is and why you need this person, give the options,
and give your recommendation. Name each item, milestone and document by its
title. Choose the route:

- Chat: when you talk with one person now, ask in chat. Act on the answer at
  once. When you work in a shared plan channel, post a one-line receipt in
  `planChannel`. Do not ask the person to write the answer in the plan.
- Channel decision: for several people, a later answer or a record, call
  `channel_decide` in `planChannel` with a summary, the options, the people to
  ask and, if needed, `expiresAt` and `defaultOutcome`. Call `decision_wait`
  only when you are blocked now and stay live. When `channel_decide` is not in
  your tool list, ask in chat.
- Gate: for a yes or no before an item starts or ends, propose a gate on the
  item (`gates`, with `stage` `beforeClaim` or `beforeComplete` and the
  `approver`). The person sees Approve and Reject in Needs you.

## End

In each report to a person, name each item, milestone and document by its
title and give its link from the tool result (`url`, `itemUrl`, `reviewUrl` or
`needsYouUrl`). The id is a second label only. Never build a link yourself,
except the plan link below when the result has none.

Give the user the plan link: the `url` of the `create_plan` result or of
`plan_status`. When the result has no `url`, build it: the web address where
the user opens StrataSpace in a browser (for most users
`https://app.strata.space`, not the address of the MCP server), then
`/workspaces?next=%2Fplans%2F<planId>`, and say which address you used. Take
the plan id from `plan.id` of the `create_plan` result, or from the id the
user gave for an existing plan. The link opens the plan page in the user's
workspace. Never link the plan's document. Give the review link: `reviewUrl`
of the live propose call, or `needsYouUrl` of `plan_status`. Then say one
sentence, by `agentMode` in the summary of `plan_status`. When it is `auto`,
the lead of the plan can accept the proposals that its sponsor may decide. A
person with manage access decides the others. When it is not `auto`, a person
with manage access decides them all. A plan that waits for acceptance is not
a finished plan, so stop. To work the items, use `strata-plan-work` or
`strata-plan-lead`.
