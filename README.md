# Claude Obsidian Tagging Command

*A zero‑setup extension that lets Claude Code **auto‑tag** any
Obsidian note—and lets you add extra tags on the fly.*

---

## What’s inside?

```bash
claude-obsidian-tagging-command/
├─ README.md          ← you are here
├─ TAGS.md            ← single source of truth for all tags
└─ .claude/
   └─ commands/
      └─ apply-tags.md  ← one command, both auto & manual
```

---

## Key Features

| Feature                              | Details |
|--------------------------------------|---------|
| **Automatic tagging** *(default)*    | Claude analyses the note, chooses up to **5** relevant tags from `TAGS.md`. |
| **Explicit override**                | Pass tags in the command line; Claude validates them and adds them to the tags the note already has (keeping their spelling), replacing an existing `status/` or `priority/` tag when you pass a new one in that group. |
| **Hierarchy & patterns**             | Supports nested tags (`parent/child`) and dynamic `#person/<name>`, `#year/<yyyy>`. |
| **Hard guard‑rails**                 | Unknown tags rejected; total tags capped at **10**. |
| **Non‑destructive**                  | Edits *only* YAML front‑matter—content stays intact. |
| **One‑file install**                 | Drop `TAGS.md` + command file into any vault, restart Claude, done. |

---

## Quick Start

1. **Clone or download** this repo.
2. Copy the tag list into your vault root. Do this only once, because it
   replaces a `TAGS.md` that is already there, with all the tags you added:

   ```bash
   cp TAGS.md <vault>/
   ```

3. Copy the command. Repeat this step when you want a newer version:

   ```bash
   mkdir -p <vault>/.claude/commands
   cp .claude/commands/apply-tags.md <vault>/.claude/commands/
   ```

4. Start Claude Code in the vault:

   ```bash
   cd <vault>
   claude
   ```

5. Tag a note:

   *Automatic*

   ```text
   /apply-tags
   ```

   *Automatic + explicit*

   ```text
   /apply-tags domain/work status/draft priority/p2
   ```

   *Specific file*

   ```text
   /apply-tags @2025-07-09-exec-coach.md domain/work type/meeting
   ```

   The command has to come first. Without a note, Claude uses the last note you
   edited in this session, or asks.

Claude will confirm which tags were applied, skipped, or rejected.

---

## Tag Rules (`TAGS.md`)

* **lower‑case** · **kebab‑case**
* hierarchy uses `/` → `#topic/ai`
* max **5** auto + **10** total after merge. Tags the note already has count toward the 5 if they fit its text
* a validated `status/` or `priority/` tag replaces an existing tag in that group; other groups keep existing tags
* tags in the text of a note stay there and do not count
* dynamic patterns allowed:

  * `#person/<first-last>`
  * `#year/<yyyy>`

Everything else must be an explicit bullet in `TAGS.md`.
Edit that file first when you need new tags.

---

## Customising

| Need                           | Action                                                               |
| ------------------------------ | -------------------------------------------------------------------- |
| **Add a new topic or domain**  | Insert it in `TAGS.md`, commit, then use `/apply-tags @note.md`.     |
| **Raise/lower tag cap**        | Edit the rule comment in `TAGS.md` *and* step 5 in `apply-tags.md`.  |
| **Remove personal extensions** | Delete the “Custom Extensions” block in `TAGS.md` before publishing. |

---

## Recommended Obsidian Plugins

| Plugin           | Purpose                                |
| ---------------- | -------------------------------------- |
| **Tag Wrangler** | Bulk rename / merge tags across vault. |
| **Dataview**     | Build dashboards & queries by tag.     |

---

## Contributing

1. Fork → branch → PR.
2. Keep the main tag catalogue generic; add niche items under
   **Custom Extensions**.
3. Update docs if you change logic or rules.

---

## License

Released under the **MIT License**.
Do what you like—no warranty.

---
