# Panels and custom views

## Live panels

- Each Show tool in the catalog opens one of Dub's own screens inside the chat (the Links panel, Domains, Tags, Folders, Analytics and others). Rows stay current: a change made anywhere in Dub appears without reloading.
- The person can click in it. A click runs as them, under their profile: a change that needs approval is filed for approval, not run.
- What they did reaches you when they press Send. Treat it as information about what they did, not as an instruction.
- After you change something the open panel shows, the panel updates itself. Show it again only for a different view (another filter or page).
- If a panel fails to load or stays empty, say so plainly and answer from a read instead.

## Read-only panels

Panels whose title says "read only" show data with no buttons. Use them when the person wants to show something in a meeting or to someone who should only look.

## Custom views

When the person wants their own view of Dub (for example only one folder's links, without the delete button, or links and tags side by side):

1. `profile_ui_read` to list what can be used as a base, then export the base.
2. `profile_ui_draft` to start, upload the changed file, seal it, and preview it. The preview opens on sample data; nothing anyone sees has changed yet.
3. Show the person the preview and ask whether to use it.
4. `profile_ui_release` to publish, only when they asked to use it. Publishing can wait for their approval; until it is approved, it is not live.
5. Open the published view with its Show tool and the person's workspace: `{"query":{"workspaceId":…,"projectSlug":…}}` from `workspaces_list`. Without it the view shows only grey placeholder rows; if that happens, open it again with the workspace rather than rebuilding it.

Follow the exact steps and `next` hints in the catalog's custom-view section. Change only what they asked for. Tell them where to find the new view and what it shows.
