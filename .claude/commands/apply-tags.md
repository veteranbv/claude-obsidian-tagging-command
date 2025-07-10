# /apply-tags

Automatically tag a note **and/or** accept tags supplied by the user.

---

## Usage

```bash
# 1 – fully automatic
/apply-tags

# 2 – auto‑tag + explicit extras
/apply-tags status/draft priority/p2

# 3 – run on a specific file
@2025-07-09-Scott-Henry-Exec-Coach /apply-tags domain/work type/meeting
````

---

## Task Claude MUST Perform

1. **Target note**
   • If invoked with `@NoteName`, load that file.
   • Else use the *last file modified* this session.

2. **Load `/TAGS.md`** and build the allow‑list, including
   • every bullet in the catalogue
   • dynamic patterns `#person/<slug>` and `#year/<yyyy>`.

3. **Collect candidate tags**
   *3‑a User‑supplied* – read the space‑separated list in `$ARGUMENTS`.
   *3‑b AI‑suggested* – scan the note’s title, headings, and body:
   ‑ identify frequent nouns / named entities
   ‑ map matches to the allow‑list
   ‑ pick up to **5** highest‑relevance tags.

4. **Merge**
   • Combine user + AI tags.
   • Lower‑case, kebab‑case.
   • Deduplicate, alphabetise.
   • Enforce **max 10 tags**; if over limit, drop lowest‑relevance AI tags until ≤10.

5. **Validate**
   • Any tag not in the allow‑list → prompt the user to update `TAGS.md` or re‑enter.

6. **Write**
   • Ensure YAML front‑matter exists (`--- tags: [] ---`).
   • Replace the `tags:` array with the merged list.
   • Do **not** touch body content.

7. **Confirm**
   Output:

   ```bash
   ✅ tags applied: domain/work type/meeting status/draft priority/p2
   🛈 skipped: topic/unknown (not in TAGS.md)
   ```

<!-- This command edits only the target note -->
