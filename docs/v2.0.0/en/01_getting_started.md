# Chapter 1 — Getting Started, Navigation & Tabs

Welcome to **Domepage**. This first chapter introduces the interface layout, multi-tab navigation, document and folder management, quick search capabilities, and personal account customization.

---

## 1. Interface Overview

Domepage's interface is designed to maximize reading and writing comfort while keeping your entire documentation space one click away.

The screen is organized into **4 complementary zones**:

1. **TopBar:** Global navigation, quick creation, full-text search, AI Copilot, notifications, and user menu.
2. **Left Explorer (Sidebar):** Pinned favorites, hierarchical workspace and file tree, and cross-cutting navigation by labels (Tags).
3. **Central Tabbed Workspace:** Multi-document tab bar, editing toolbar, and WYSIWYG or Raw authoring area.
4. **Right Inspector Panel:** Page outline, document tags, backlinks, inline comments, collaboration status, and version history.

> [!TIP]
> **Flexible workspace:**\
> Freely resize the left and right side panels by dragging their borders (*Splitters*), or collapse them to enjoy 100% of the screen width.

---

## 2. The TopBar

The TopBar gathers global actions accessible from any page:

- **Domepage Logo:** Returns to the home view and refreshes the current context.
- **Quick Create (**`+`**):** Instantly creates a new document, folder, or numbered ticket (when ticket types are configured).
- **Global Search Bar:** Runs instant full-text search (FTS5 index) across all documents you are authorized to access.
- **Favorite Current Page (Star):** Adds or removes the active document from your personal favorites in one click.
- **Watch Current Page (*Watcher*):** Subscribes or unsubscribes to the active document so you receive notifications when it is updated.
- **AI Copilot:** Opens the intelligent assistant to query your knowledge base (see [Chapter 7](07_ai_integrations_and_extensibility.md)).
- **Notification Center (Bell):** Displays the unread counter and list of your `@user` mentions as well as updates on pages you watch.
- **User Menu (Avatar):** Provides access to workspace management, the administration console (for administrators), interface settings, *My Account*, and sign-out.

---

## 3. Multi-Tab Navigation (TabBar)

Domepage includes a full tab bar above the editor so you can view and edit multiple documents simultaneously without losing context.

### Managing tabs

- **Opening:** Open a document in a new tab from the tree's contextual menu (`...`) or while navigating between pages.
- **Tab contextual menu (right-click):**
  - **Pin / Unpin tab:** Keeps your reference documents at the start of the bar and protects them from accidental closure.
  - **Close tab**, **Close other tabs**, or **Close all tabs**.
- **Horizontal scrolling:** When many tabs are open, left/right scroll buttons appear automatically.

---

## 4. Managing Documents & Folders

### Creating a document or folder

1. Click the create action in the TopBar or from a folder's contextual menu.
2. Enter the desired title, choose the target parent folder, and optionally select a pre-filled template.

### Physical filename and renaming

- The main heading inside the page content (`# My Title`) is used for display and search indexing without automatically renaming the file on disk.
- Renaming a file is done from the **Right Inspector Panel** (or the document header): spaces are automatically normalized to underscores (e.g. `My Title` becomes `My_Title.md`).
- If a file with the same name already exists in the folder, Domepage automatically appends a numeric suffix (`-1`, `-2`, etc.) and notifies you; if other pages link to this document, an inbound-link impact warning is shown before confirmation.

### Contextual actions (`...`)

Hovering over a file or folder in the left explorer reveals the `...` menu with:

- **Open in a new tab**
- **Add / Remove from Favorites**
- **Move** to another folder
- **Export** (`.md` document or `.zip` archive for a workspace)
- **Delete** (after explicit confirmation; non-empty folders are protected)

### Explorer auto-centering

When opening a document (via search, an internal link, or the `Ctrl+K` palette), the explorer automatically expands down to the relevant folder and highlights the active page.

---

## 5. Labels (Tags)

Labels complement hierarchical folder organization by connecting cross-cutting documents (e.g. `#architecture`, `#product`, `#onboarding`).

### Managing a document's labels

1. Open the **Right Inspector Panel**.
2. In the **Tags** section, type the tag name (autocomplete suggests tags already used in your knowledge base).
3. Confirm with `Enter` or the add button. To remove a tag, click its `×` icon.

Domepage automatically synchronizes the Markdown file's YAML frontmatter and updates the search index.

### Browsing by labels

In the left explorer, switch to the **Labels** tab to view all tags along with their page counts, then instantly filter matching documents regardless of their folder.

---

## 6. The Universal Command Palette (`Ctrl+K` / `Cmd+K`)

The Command Palette centralizes keyboard-driven navigation and business actions:

- **Recent documents & Full-text search (FTS5):** Type a few words to instantly locate a page by title or content.
- **Quick actions:** Toggle light/dark theme, create a new page, show/hide the sidebar, add the current page to favorites, or open management screens (Templates, Workflows, Workspaces, Administration).
- **Contextual business actions:**
  - **Create a ticket:** Pick a configured ticket type and enter its title directly from the palette.
  - **Change current document status:** If the page is linked to a Mermaid workflow, trigger an allowed state transition without leaving the keyboard.

![Universal Command Palette (Ctrl+K)](images/01_command_palette.png)

---

## 7. Personal Favorites

Pin your most-used documents and folders using the **Favorite** icon in the TopBar (for the current page) or via the `...` contextual menu (**Add to Favorites**). Your favorites list appears at the top of the left explorer and remains strictly personal to your account.

---

## 8. My Account, Personal Security & Preferences

### Interface preferences

From the user menu (top right) and the **Settings** dialog:

- **Language:** Choose among **Français**, **English**, **Deutsch**, and **Español**. The interface updates immediately without reloading.
- **Visual theme:** Switch between **Light Theme** and **Dark Theme** to match your work environment.
- **Navigation preferences:** Check **Always open internal links in a new tab** so every document you open launches in a new tab without replacing the active one.

### My Account & Security

The **My Account** page centralizes your identity and technical access credentials:

- **Collaborative profile:** Update your display name (shown in live cursors, mentions, and comments) and work email address.
- **Password:** Change your password at any time after verifying your current password.
- **Personal Access Tokens (PAT):** Generate, copy, and revoke personal tokens (`dmp_pat_*`) to authenticate your scripts, API integrations, or MCP clients without exposing your password.

> [!IMPORTANT]
> **PAT security:**\
> A personal access token is displayed only once upon creation. Store it in a secure secrets manager and revoke it immediately when it is no longer needed.

---

## Navigation Shortcuts Summary

| Shortcut | Action |
| --- | --- |
| `Ctrl + K` / `Cmd + K` | Open the Universal Command Palette |
| `Alt + W` | Close the active tab |
| `Alt + ←` / `Alt + →` | Navigate to the previous / next tab |
| `Esc` | Close any palette, modal, or contextual menu |

---

> [!NOTE]
> **Next step:**\
> Head to [Chapter 2 — Editing, Rich Blocks & Productivity](02_editing_and_formatting.md) to master authoring, the Slash menu (`/`), live tables, diagrams, and time-based components.