# Confluence publishing

This is the only write procedure for architecture pages. It applies to every create and update, including a direct request, retry and **each child page**. Default to local drafting. Never publish during package generation or testing.

Creating or rendering a diagram, exporting a file or approving a design authorizes neither publication nor attachment upload. Page consent does not cover attachments. Keep files local unless a separate approved upload procedure and explicit consent for the exact file, revision and destination are in place.

## 1. Load before writing

Before every push, including retries, load [system-architect](../SKILL.md) and read this procedure again. If either is unavailable, stop. Confirm the authorized connection can perform the necessary searches, reads, version checks, additive labeling and verification. If a required capability is missing, report the affected operation as blocked. Never infer permission from the request to design, review or approve a document.

## 2. Resolve one destination

Identify the site, space or project, parent ID (or root), title and operation. Resolve the actual parent before previewing a child.

- **Create:** search the entire target space or project by title, not just the parent. Include active, archived where applicable, and trashed items. Follow all result pages for each status. Check candidate titles, not just the first result. If trash is inaccessible, results are incomplete or duplicate checks cannot be completed, **block creation**. An empty partial search is not clearance.
- **Any match:** show all matching IDs, links and statuses, even for one match. Stop creation and ask which page to update. Never duplicate or restore a page. A trashed or otherwise uneditable selection remains blocked. Selection is not write approval.
- **Update:** resolve the exact page ID. Read its latest version, full content, title, space, parent and **all** current labels, including paginated results. Preserve unrelated content and labels. If the target is ambiguous or unreadable, stop. For a title or location change also check for other matches at the destination.

## 3. Preview and wait

Show one preview per item:

| Operation | Site / space | Parent | Title | Page ID / base version | Complete proposed content or precise diff | Existing labels | Labels to add |
|---|---|---|---|---|---|---|---|
| {{create or update}} | {{destination}} | {{ID or root}} | {{exact title}} | {{ID and version, or new}} | {{show the full body or exact change below}} | {{current set}} | {{missing provenance and explicitly requested additions}} |

Show how `ai_assisted` will be ensured, including when it already exists. Wait for the user's **explicit yes to this exact preview**. Silence, a general instruction to publish, design approval, a different page's yes or a parent's yes is not consent. No blanket, implicit or future approval. If the operation, destination, title, page ID, version, content or labels change, discard consent, refresh the preview and obtain a new yes.

## 4. Recheck and write only this item

Immediately before writing, repeat the relevant checks. For a create, repeat the complete duplicate and trash search; for an update, re-read the latest page and labels, checking for stale versions and conflicting changes. Recheck new duplicates for a changed title or destination. On a mismatch or new match, stop and return to resolution and approval. Use the approved base version as a concurrency guard; never overwrite a conflict or blindly retry.

Write only the approved page and content. Keep its returned ID and version. Do not create children as a side effect. If the result is ambiguous, reconcile by reading the destination before any further action. Never repeat a create to recover a page or fix labels.

## 5. Apply labels in the same push

Ensure `ai_assisted` is present on **every** created or updated page, even if the user removed it after a prior push. It is the only label permitted without an explicit request. Add only missing `ai_assisted` and labels the user expressly requested and approved in the preview. Use additive operations on the saved ID. Never remove labels, including `ai_assisted`, or replace the full label set.

## 6. Read back and verify

Read the saved page and all labels. Confirm ID, link, destination, title, resulting version and approved content. Verify that the labels include the entire pre-write set, the requested additions and `ai_assisted`. A write response alone is not proof.

If the first read lacks `ai_assisted`, reload the skill and procedure, ensure the same saved revision is still current, add the missing provenance label to that ID as part of this approved push, then **read all labels again**. Recheck the entire expected set. This correction never authorizes another content write. A later separate recovery push needs a new exact preview and yes.

If the page was written but labeling failed, the page changed unexpectedly, a read failed or any required label remains missing, report a failed or partial push with the known ID, confirmed facts and exact outstanding action. Never report success without verified provenance. Never create another page to retry labeling.

## 7. Report per page

| Result | Operation | Confirmed ID or key | Link | Version | Verified labels | Reason / outstanding action |
|---|---|---|---|---|---|---|
| {{Successful, Blocked, Failed or Partial}} | {{create/update}} | {{known ID or unknown}} | {{confirmed URL}} | {{read-back version}} | {{observed set or unverified}} | {{specific next step}} |

Use `Successful` only after all checks pass. Use `Blocked` for unmet preconditions, `Failed` for an unsuccessful or unconfirmed operation and `Partial` for a known write with unfinished checks. Keep parent and child results separate.
