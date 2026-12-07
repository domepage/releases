# Chapter 4 — Link Network, Backlinks & Knowledge Graph

A knowledge base delivers its full value when documents are interconnected. This chapter explains how to create **portable internal links**, detect **broken links and ghost notes**, leverage **bidirectional backlinks**, and navigate the **Knowledge Graph** (local and global).

---

## 1. Internal Links & Universal Relative Paths

In Domepage, every link between documents relies on open standards to guarantee complete portability:

### Inserting a link

1. Select the text to link and click the link icon in the toolbar.
2. In the unified modal, choose:
   - **Web Link:** Enter an external URL (`https://...`).
   - **Internal Document:** Search for and select a page from your workspace directly.

### Guaranteed portability

Rather than using opaque proprietary IDs, Domepage stores every internal link as a **standard relative Markdown path** (e.g. `[System Architecture](../architecture/system.md)`):

- Your links work out of the box in Domepage as well as in GitHub, GitLab, VS Code, or Obsidian.
- Your folders can be archived, cloned, or migrated without breaking navigation.

---

## 2. Broken Link Detection & Ghost Notes

To maintain documentation quality over time:

- **Broken link highlighting:** If a link points to a missing or deleted file, the editor visually highlights it so you can fix it quickly.
- **Ghost Notes:** In the knowledge graph, a link pointing to a page that does not yet exist appears as a **ghost node**. A single click on that node lets you create the missing page immediately.

---

## 3. Bidirectional Discovery: Backlinks

Backlinks instantly show **which pages across your organization reference the active document**:

1. Open the **Right Inspector Panel** on any page.
2. The **Backlinks** section displays the exact count of referencing documents.
3. Expand the list to inspect each source page and jump to it in one click.

Backlinks are continuously recalculated from Markdown content and page properties, strictly respecting your access rights (RBAC).

![Bidirectional Backlinks in the Right Inspector](images/04_backlinks.png)

---

## 4. The Knowledge Graph (Local & Global)

Domepage includes an interactive graph visualization engine to explore the structure of your knowledge from two complementary perspectives:

### Local Graph (Centered Mind Map)

- Accessible directly from the **Backlinks** section of the Inspector panel.
- Places the **active document** at the center and fans out its inbound and outbound links around it.
- **Adjustable depth & progressive expansion:** Adjust the display depth or click the expand (`+`) button on any satellite node to unfold or collapse its own sub-links.

### Global Graph

- Switch to **Global Graph** mode for a bird's-eye view of all accessible documents to spot documentation hubs, thematic clusters, or isolated pages.

### Controls and interactions

- **Node search & filtering:** Type a keyword into the graph search bar to locate and isolate a document.
- **Free Pan & Zoom:** Drag the canvas to pan and adjust zoom with the mouse wheel or the `+` / `-` and **Recenter** buttons.
- **Legend & degree metrics:** Hover over a node to view its inbound and outbound link counts.
- **Ghost note toggle:** Show or hide unresolved links in one click.
- **Quick open:** Click any node to open the document directly in the editor, or press `Esc` to exit the graph view.

![Interactive Knowledge Graph (Mind Map)](images/04_knowledge_graph.png)

---

## Best Practices Summary

| Goal | Recommended Practice |
| --- | --- |
| **Link two records or specifications** | Use the internal link insertion modal (relative paths) |
| **Assess impact before an edit** | Check **Backlinks** in the Right Inspector |
| **Identify missing pages** | Enable **Ghost Notes** in the Graph and click to create |
| **Map an entire domain** | Open the **Global Graph** and filter by keywords |

---

> [!NOTE]
> **Next step:**\
> Continue to [Chapter 5 — Real-Time Collaboration, Discussions & Git Time Machine](05_collaboration_and_history.md) to explore CRDT co-authoring, subscriptions, comments, and visual Git history.