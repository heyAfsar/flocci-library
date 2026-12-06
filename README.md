# Flocci Library

**Give your team knowledge it can build on.**

![Cover](cover.png)

**Live App:** [https://library.flocci.in](https://library.flocci.in) | **Documentation Site:** [https://heyafsar.github.io/flocci-library/](https://heyafsar.github.io/flocci-library/) | **Flocci Ecosystem:** [https://flocci.in](https://flocci.in) | **Plans (Free to Start):** [https://account.flocci.in/plans](https://account.flocci.in/plans)

> **Built as a fast, governed alternative to Notion and Confluence.** Write in a 16-block rich editor, organize Spaces and nested page trees, connect docs with live `@` backlinks, protect concurrent edits with version-guarded auto-save, and turn specs directly into delivery plans.

---

## Showcase

![Showcase](hero.png)

---

## A Day Inside Flocci Library

### Before: Sluggish Wikis, Broken Links, and Specs That Never Reach the Sprint

Company knowledge usually dies in one of two places. Either it gets buried in chat threads, or it rots inside a slow, bloated Confluence space or a chaotic Notion tree where nobody knows which page is current, who is allowed to read it, or whether the engineering board ever saw the final spec.

Two teammates edit the same RFC and one silently overwrites the other. Someone renames a runbook and twenty links across the wiki go stale. A product lead writes a thorough spec, then spends an hour manually copying every requirement into Jira tickets with zero traceability back to the document.

### After: Governed Knowledge Directly Tied to Execution

You open [https://library.flocci.in](https://library.flocci.in) and step into a clean, fast workspace organized by **Spaces** and nested page trees:

- **9:30 AM - Drafting an RFC in the 16-Block Editor:** You open your Engineering Space and start a new architecture spec using slash commands. Headings, callouts, code blocks, tables, checklists, and inline formatting respond instantly. While a teammate reviews and edits another section, optimistic version-guarded auto-save (`If-Match`) protects both of you from silent overwrites.
- **10:15 AM - Connecting Context With Live `@` Page References:** Halfway through the spec, you type `@` to reference the **Payment Idempotency Standard** and **Auth Session Spec**. Library inserts live, hydrated reference chips right at your cursor and automatically updates the **Backlinks** panel on both target pages. When someone renames a referenced page next week, every chip across your entire wiki updates automatically from the live title.
- **11:00 AM - Promoting Rough Notes Into Governed Docs:** Earlier in the week, you jotted down architecture trade-offs in **Flocci Notes**. With one click, you promote that note into a structured Library page inside the right Space, keeping a clean link back to its working-memory origin.
- **1:30 PM - Safe Cross-Space Reorganization:** Your team spins out a dedicated **Platform Security** Space. You move a 12-page subtree out of General Engineering into Platform Security. Library cascades the new Space ownership across every child page atomically and checks permissions at the destination so a subtree never straddles permission boundaries.
- **2:30 PM - Turning the Spec Into a Delivery Plan:** The RFC is approved. Instead of copying bullet points into a separate issue tracker, you trigger **Plan delivery** directly from the Library spec. Flocci generates a structured delivery proposal of epics, tasks, and acceptance criteria in **Flocci Projects**, each carrying exact block-level references back to the spec so engineers always know why a task exists.
- **4:00 PM - External Review Without Permission Leaks:** You generate a read-only public share view for an external auditor on a specific subtree, while keeping your internal spaces strictly locked down at the database layer.

---

## Exhaustive Customer-Facing Functional Guide

### 1. The 16-Block Rich Editor and Version-Guarded Auto-Save

Author technical specs, product requirements, runbooks, and company handbooks without fighting the editor.

- **16 Structured Block Types:** Write with headings, paragraphs, bulleted and numbered lists, interactive checklists, callouts, code blocks, tables, quotes, dividers, and inline rich formatting via slash commands.
- **Optimistic Concurrency (`If-Match`):** Every auto-save carries the page version so concurrent edits never silently clobber a teammate's work. If another person saved a newer revision, Library surfaces a clear conflict notice rather than overwriting data.
- **Markdown Import and Export:** Bring existing documentation in cleanly or export governed pages to Markdown whenever needed.
- **Inline Comments and Activity:** Discuss specific sections through page comments with real-time notifications when teammates reply.

### 2. Spaces, Nested Page Trees, and Safe Subtree Moves

Keep documentation structured as your organization grows from five people to five hundred.

- **Spaces and Hierarchical Trees:** Group documentation into dedicated Spaces (such as Engineering, Product, Operations, or People) with unlimited nested page trees.
- **Cross-Space Subtree Moves:** Relocate any page and its entire descendant tree into another Space or parent page via the sidebar or page-header menu. Cycle guards prevent moving a page into its own descendant, and atomic subtree cascades ensure permissions never split across spaces.
- **Trash and Restore:** Deleted pages and spaces can be restored cleanly by authorized admins and owners.

### 3. Live `@` Page References and Auto-Synced Backlinks

Turn isolated documents into a connected knowledge graph.

- **Inline `@` Page Picker:** Type `@` anywhere in the editor to search accessible pages and insert a live reference chip at the caret.
- **Automatic Backlink Reconciliation:** Saving a page automatically reconciles inline references into live backlinks in the target page's **Links** panel. Deleting a chip removes the content-derived link, while manual links you added deliberately are never overwritten by body edits.
- **Live Title Hydration:** Reference chips always display the current title of the target page. Rename a page once and every reference across Library reflects the new name immediately.

### 4. Instant Full-Text Search and Page-Level Governance

- **Full-Text Search:** Search across titles and body content in milliseconds, strictly filtered by your current access permissions and excluding trashed pages.
- **Granular Access Control:** Control who can view, comment, or edit at the Space and page level, backed by database-enforced tenant isolation and organization roles.
- **Read-Only External Sharing:** Share specific pages or subtrees externally through clean read-only views without granting workspace membership.

### 5. Direct Doc-to-Delivery and Objective Flows

- **Doc-to-Delivery Proposals:** Generate epics, tasks, and acceptance criteria in **Flocci Projects** straight from a Library spec, preserving block-level traceability and flagging stale blocks if the spec changes later.
- **Explicit Objective Approval:** Mark approved objectives on Library pages so downstream Flocci tools can reference the latest approved brief without duplicating text.

---

## Flocci Library in the Flocci Ecosystem

### Sibling Products

Flocci Library is the governed knowledge layer of the **Flocci Work Apps** suite:

- **Flocci Projects (`https://projects.flocci.in`):** Turn Library specs into structured epics, tasks, and acceptance criteria with block-level traceability back to the source document.
- **Flocci Workspaces (`https://workspaces.flocci.in`):** Pin Library pages alongside Kanban boards, Databases, Calendar, and Meetings on a 12-column live canvas, and launch "Plan delivery" straight from a workspace page row.
- **Flocci Notes (`https://notes.flocci.in`):** Capture fast working memory, meeting jottings, and checklists, then promote mature notes directly into governed Library pages.
- **Flocci Calendar (`https://calendar.flocci.in`):** Link meeting agendas and declared objectives from Library directly to scheduled calendar events.
- **Flocci Timesheets (`https://timesheets.flocci.in`):** Track time against the projects and initiatives documented in Library.
- **Flocci Infinity (`https://infinity.flocci.in`):** Pair written specs in Library with spatial architecture diagrams and workshops on an infinite canvas.

### Flocci Graph and Flocci Graph Search

Every page creation, update, Space change, and cross-link in Flocci Library emits governed activity into **Flocci Graph**, building shared operational memory without duplicating private document bodies.

Through **Flocci Graph Search (`https://search.flocci.in`)**, teams can search across Library, Projects, Notes, Calendar, and Workspaces from one search bar. Switch between **Personal**, a specific **Organization**, or **All spaces**, and inspect results in **Native** views, compact **Panel** embeds, or full **App** views.

### Flocci Intelligence

**Flocci Intelligence** assists inside Flocci Library with drafting, enhancing documentation, and breaking written specs into structured delivery plans for review. Usage is metered transparently through your shared Flocci credits wallet.

### Unified Flocci Account and Plans

One **Flocci Account** signs you in across Library and the entire Flocci suite via single sign-on.

- **Free to Start:** Every account starts with a **1,000-credit founder gift** plus **500 free monthly credits** for Flocci Intelligence and premium capabilities.
- **Manage Plans and Credits:** View plans and credit balances anytime at [https://account.flocci.in/plans](https://account.flocci.in/plans).

---

## Competitor Comparison: Library vs Notion and Confluence

| Capability | Flocci Library | Notion | Confluence |
|---|---|---|---|
| **Editor Speed and Structure** | Fast 16-block editor with slash commands | Flexible blocks, heavy at scale | Sluggish legacy page editor |
| **Concurrent Edit Safety** | Optimistic `If-Match` version guards | Last-write-wins surprises | Manual page locking / merge conflicts |
| **Live `@` Backlinks** | Auto-synced backlinks + live title hydration | Manual backlinks, slow updates | Static page links |
| **Cross-Space Subtree Moves** | Atomic subtree cascade with permission checks | Manual page-by-page dragging | Complex space admin tools |
| **Doc-to-Delivery Traceability** | Native spec-to-Projects epic/task generation | Disconnected third-party syncs | Heavy Jira macro embeds |
| **Tenant Isolation** | Database-enforced row-level security | Workspace permissions | Space permissions |
| **Free to Start With AI Credits** | 1,000 founder gift + 500 free monthly credits | Paid AI add-on | Paid Atlassian Intelligence tiers |

---

## Get Started

- **Launch Flocci Library:** [https://library.flocci.in](https://library.flocci.in)
- **Read the Live Showcase Page:** [https://heyafsar.github.io/flocci-library/](https://heyafsar.github.io/flocci-library/)
- **Explore the Flocci Ecosystem:** [https://flocci.in](https://flocci.in)
- **View Plans and Free Credits:** [https://account.flocci.in/plans](https://account.flocci.in/plans)
