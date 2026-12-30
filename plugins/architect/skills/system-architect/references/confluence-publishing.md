# Confluence publishing

This is the only write procedure for architecture pages. It applies to every create and update, including a direct request, retry and **each child page**. Default to local drafting. Never publish during package generation or testing.

Creating or rendering a diagram, exporting a file or approving a design authorizes neither publication nor attachment upload. Diagram images are uploaded only through the [Diagram attachments](#diagram-attachments) procedure, with per-file consent in the same preview as the page. Never delete or overwrite a Confluence attachment or label; a changed image is uploaded as a new version of the same file, which keeps the earlier versions.

## 1. Load before writing

Before every push, including retries, load [system-architect](../SKILL.md) and read this procedure again. If either is unavailable, stop. Confirm the authorized connection can perform the necessary searches, reads, version checks, additive labeling and verification, and for diagram images the [attachment capabilities](#diagram-attachments). If a required capability is missing, report the affected operation as blocked. Never infer permission from the request to design, review or approve a document.

## 2. Resolve one destination

Identify the site, space or project, parent ID (or root), title and operation. Resolve the actual parent before previewing a child.

- **Create:** search the entire target space or project by title, not just the parent. Include active, archived where applicable, and trashed items. Follow all result pages for each status. Check candidate titles, not just the first result. If trash is inaccessible, results are incomplete or duplicate checks cannot be completed, **block creation**. An empty partial search is not clearance.
- **Any match:** show all matching IDs, links and statuses, even for one match. Stop creation and ask which page to update. Never duplicate or restore a page. A trashed or otherwise uneditable selection remains blocked. Selection is not write approval.
- **Update:** resolve the exact page ID. Read its latest version, full content, title, space, parent and **all** current labels and [attachments](#diagram-attachments), including paginated results. Preserve unrelated content, labels and attachments. If the target is ambiguous or unreadable, stop. For a title or location change also check for other matches at the destination.

## 3. Preview and wait

Show one preview per item:

| Operation | Site / space | Parent | Title | Page ID / base version | Complete proposed content or precise diff | Existing labels | Labels to add |
|---|---|---|---|---|---|---|---|
| {{create or update}} | {{destination}} | {{ID or root}} | {{exact title}} | {{ID and version, or new}} | {{show the full body or exact change below}} | {{current set}} | {{missing provenance, labels proposed under Ingka page conventions, and explicitly requested additions}} |

Add the [attachment table](#diagram-attachments) for every diagram image and state the [Ingka page conventions](#ingka-page-conventions) applied, including the method used to keep template macros. Show how `ai_assisted` will be ensured, including when it already exists. Wait for the user's **explicit yes to this exact preview**. Silence, a general instruction to publish, design approval, a different page's yes or a parent's yes is not consent. No blanket, implicit or future approval. If the operation, destination, title, page ID, version, content, labels or any listed attachment change, discard consent, refresh the preview and obtain a new yes.

## 4. Recheck and write only this item

Immediately before writing, repeat the relevant checks. For a create, repeat the complete duplicate and trash search; for an update, re-read the latest page, labels and [attachments](#diagram-attachments), checking for stale versions and conflicting changes. Recheck new duplicates for a changed title or destination. On a mismatch or new match, stop and return to resolution and approval. Use the approved base version as a concurrency guard; if the connector cannot pass it with the write, re-read the version immediately before writing and stop on any difference. Never overwrite a conflict or blindly retry.

Write only the approved page, content and attachments, in the [write order](#diagram-attachments) when the page has diagram images. Keep its returned ID and version. Do not create children as a side effect. If the result is ambiguous, reconcile by reading the destination before any further action. Never repeat a create to recover a page, an upload or labels.

## 5. Apply labels in the same push

Ensure `ai_assisted` is present on **every** created or updated page, even if the user removed it after a prior push. It is the only label added without explicit approval in the preview. Add only missing `ai_assisted` and the labels listed under "Labels to add" that the user approved in the preview: labels the user requested, and labels the agent proposed under [Ingka page conventions](#ingka-page-conventions), shown as proposed. Use additive operations on the saved ID. Never remove labels, including `ai_assisted`, or replace the full label set.

## 6. Read back and verify

Read the saved page and all labels. Confirm ID, link, destination, title, resulting version and approved content. Verify that the labels include the entire pre-write set, the approved additions and `ai_assisted`. Verify each embedded image as described in [Diagram attachments](#diagram-attachments). A write response alone is not proof.

If the first read lacks `ai_assisted`, reload the skill and procedure, ensure the same saved revision is still current, add the missing provenance label to that ID as part of this approved push, then **read all labels again**. Recheck the entire expected set. This correction never authorizes another content write. A later separate recovery push needs a new exact preview and yes.

If the page was written but labeling or an upload failed, the page changed unexpectedly, a read failed, a required label is missing or an image is missing or mismatched, report a failed or partial push with the known ID, confirmed facts and exact outstanding action. Never report success without verified provenance. Never create another page to retry labeling or an upload.

## 7. Report per page

| Result | Operation | Confirmed ID or key | Link | Version | Verified labels | Reason / outstanding action |
|---|---|---|---|---|---|---|
| {{Successful, Blocked, Failed or Partial}} | {{create/update}} | {{known ID or unknown}} | {{confirmed URL}} | {{read-back version}} | {{observed set or unverified}} | {{specific next step}} |

Add one [attachment row](#diagram-attachments) per diagram image. Use `Successful` only after all checks pass. Use `Blocked` for unmet preconditions, `Failed` for an unsuccessful or unconfirmed operation and `Partial` for a known write with unfinished checks. Keep parent and child results separate.

## Diagram attachments

This is the only procedure for uploading files. Use it for every rendered diagram on a page.

1. **Capability check.** Confirm the connection can list attachments, upload an attachment or a new version of one, read page images or attachments, and download an attachment to verify it. If any of these is missing, mark the diagram images **Blocked** in the preview. Never fall back to source-only silently.
2. **Prepare renders.** Take the catalogue revision of each `.mmd` source. It must have passed the four [lifecycle checks](mermaid-lifecycle.md#4-validate-the-exact-revision) or have a recorded exception. Render it to **PNG**, or to SVG only if both the renderer and Confluence support it, with the approved Mermaid MCP render operation. If that operation returns no file you can save, render the same source with the approved local renderer recorded in the [catalogue](../assets/diagram-catalogue-template.md), such as `mmdc`, and record which renderer was used. Never use a public renderer, chart library or share link. Give each file a stable name, for example `DGM-06-01.png`, and record the source revision, renderer, size and SHA-256 hash.
3. **Preview.** Add this table to the page preview. The user's yes covers only the page and the attachments listed. If any of them changes, discard the consent and show the preview again.

   | Diagram ID / rev | File and format | SHA-256 / size | Existing attachment (ID, version) or new | Embedded in section | Source block |
   |---|---|---|---|---|---|

4. **Body pattern.** Embed the image, then a caption with the legend, then the Mermaid source in a collapsed block. If the connector accepts storage format, use the pattern below, replacing the ID, title, revision, legend and source:

   ```xml
   <ac:image ac:alt="DGM-06-01 – <title> (rev N)"><ri:attachment ri:filename="DGM-06-01.png"/></ac:image>
   <p><em>Figure DGM-06-01 (rev N). Legend: …</em></p>
   <ac:structured-macro ac:name="expand">
     <ac:parameter ac:name="title">Mermaid source – DGM-06-01 rev N</ac:parameter>
     <ac:rich-text-body>
       <ac:structured-macro ac:name="code"><ac:parameter ac:name="language">text</ac:parameter>
         <ac:plain-text-body><![CDATA[ …exact canonical source… ]]></ac:plain-text-body>
       </ac:structured-macro>
     </ac:rich-text-body>
   </ac:structured-macro>
   ```

   If the connector uses another format, find its supported image syntax and record it. Don't guess.
5. **Write order, as one approved push.** *Create:* create the page, then upload the attachments, then verify. *Update:* re-read the page version, upload new attachment versions under the same file names, update the body against the approved base version, then verify. If an upload fails after the page was written, the result is **Partial**. Never create the page again.
6. **Verify.** For each embedded image, check that the attachment exists on the saved page ID at the uploaded version, that the hash or size matches, that the body references it and that it resolves. Any missing or mismatched image makes the result **Partial**.
7. **Report.** Add one row per attachment to the page report:

   | Diagram ID / rev | File | Attachment ID / version | Hash or size match | Embedded and resolves | Result |
   |---|---|---|---|---|---|

8. **Exception.** If a required diagram can't be rendered or uploaded, the page is Blocked by default. The user may approve a visible placeholder panel, "Diagram DGM-… pending render – Q-ID", in the preview. Record that exception in the catalogue.

## Ingka page conventions

- **Status macros.** Status values such as `[Approved]`, `[Early-stage]`, `[Published]` and `[Work in Progress]` are Confluence status macros on Ingka pages. Publish them as status macros, not plain text, when the connector supports it; otherwise record the limitation in the report.
- **Solution ADRs.** Put the Summary table inside a **Page Properties** macro, with the row names as row headers and no column-header row, so the ADR Dashboard's Page Properties Report can list it. Publish in the space of the solution scope's ADR Dashboard, because its report searches only that space. Propose the label `solution-scope-<scope>` under "Labels to add", marked as proposed by the agent, together with `architecture-decision-record` as carried by the Ingka template. They are added only after the user's explicit yes, alongside `ai_assisted`.
- **EA ADRs.** Publish in the forum's space, using the forum's template variant ([07](07-architecture-decisions.md#choose-the-format)). Keep the Field Explanation column. As on the template, the three tables sit inside one Page Properties macro and each explanation sits in a collapsed expand macro. Propose the forum's ADR label, if it uses one (observed: `om-adr` on OMM forum ADRs), under "Labels to add", marked as proposed; it is added only after the user's explicit yes.
- **Templates with macros** (drawio, status, dropdown, toc, Page Properties). Preserve the Ingka macros. If the connector can create a page from a template or copy a page, prefer that, then write the approved body in the same push. Check first what the operation carries: if it would add a label or [attachment](#diagram-attachments) that is not in the approved preview, such as a template's own `solution-scope-xxxxx` label, build the storage body from the template page read in storage format instead. Record which method was used.
- **LLD publishing status.** Map the agent's `Draft`, `Reviewed` or `Stale` to the Ingka LLD status `Work in Progress`. Use `Published` only for a `Reviewed` LLD whose design revision the user explicitly approved, and only after the user also approves publication of that exact preview; publishing consent alone never sets it.
