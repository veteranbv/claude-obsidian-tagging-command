---
description: Tag one note with tags from TAGS.md
argument-hint: "[@note] [tag ...]"
---

# /apply-tags

Automatically tag a note **and/or** accept tags supplied by the user.

---

## Usage

```bash
# 1 – fully automatic
/apply-tags

# 2 – auto‑tag + explicit extras
/apply-tags status/draft priority/p2

# 3: a specific note. The command comes first.
/apply-tags @2025-07-09-exec-coach.md domain/work type/meeting
```

---

## Task Claude MUST Perform

1. **Target note**
   • If `$ARGUMENTS` names a note with `@`, use that file. Only a `.md` file is a note. For any other file, say so and change nothing.
   • Else use the last note edited in this session. `TAGS.md` is not a note.
   • If there is none, ask which note to tag. Do not choose one, and change nothing until the user answers.

2. **Load `TAGS.md`** from the vault root and build the allow‑list, including
   • every bullet in the catalogue
   • dynamic patterns `#person/<slug>` and `#year/<yyyy>`.

3. **Collect candidate tags**
   *3‑a User‑supplied*: every word in `$ARGUMENTS` except the note. A leading `#` is optional.
   *3‑b AI‑suggested* – scan the note’s title, headings, and body:
   ‑ identify frequent nouns / named entities
   ‑ map matches to the allow‑list
   ‑ pick up to **5** highest‑relevance tags. Tags the note already has count toward the five if they fit its text. If there are five of them, pick none.

4. **Validate**
   • Leave out any user tag that is not in the allow‑list and report it as skipped. The user can add it to `TAGS.md` first.

5. **Merge**
   • Start with the tags in the note’s front‑matter. Keep every one exactly as it is written, also those that are not in `TAGS.md`. To Obsidian `project-alpha` is another tag than `projectAlpha`.
   • Replace existing tags only in `status/` and `priority/`: when a validated user tag starts with `status/` or `priority/`, drop any existing front‑matter tag in that same group (matching the prefix case‑insensitively) before adding it. Never add an AI tag in `status/` or `priority/` when that group already has a kept front‑matter tag or a validated user tag, and pick at most one AI tag for each of those two groups otherwise.
   • Tags in the body stay there. Do not copy them, and do not count them.
   • Add the user tags, then the AI tags. Write only these in lower‑case and kebab‑case.
   • Deduplicate, ignoring case, and keep the spelling the note already has. Alphabetise.
   • Enforce **max 10 tags**: drop the lowest‑relevance AI tags first. If there are still more than 10, ask the user which to drop and change nothing.

6. **Write**
   • Set only `tags:` in the YAML front‑matter and keep every other key. Create the front‑matter at the top if there is none:

     ```yaml
     ---
     tags:
       - domain/work
       - status/draft
     ---
     ```

   • Write tags without `#`, which starts a comment in YAML.
   • Do **not** touch body content.

7. **Confirm**
   Output:

   ```bash
   ✅ tags applied: domain/work type/meeting status/draft priority/p2
   🛈 skipped: topic/unknown (not in TAGS.md)
   ```

<!-- This command edits only the target note -->
