# /next

Write the guide for the next unwritten topic.

## Step 1 — Read CLAUDE.md

Read `CLAUDE.md` in full right now before doing anything else. The guide template, code standards, search strategy, and platform context are all there. Do not proceed without reading it.

## Step 2 — Find the Next Topic

1. Read `source/topics.md`
2. List all files in `guides/` recursively
3. From each filename, extract the leading 3-digit number (e.g. `023` → 23)
4. Find the lowest integer from 1 to 401 not in that set — that is the next topic number
5. Look up that number in `source/topics.md` to get the full title and which domain it belongs to
6. Use the domain-to-folder table in `CLAUDE.md` to get the exact folder name
7. Slugify the title: lowercase, replace spaces and punctuation with hyphens, strip backticks and special chars, max 50 chars
8. The output path is: `guides/[folder]/[NNN]-[slug].md`

If all 401 topics are done, print `All 401 topics complete.` and stop.

Print before starting:
```
Topic [N]: [full title]
Domain:    [domain name]
Output:    guides/[folder]/[NNN]-[slug].md
```

## Step 3 — Research

Determine the topic type (Angular API / NX tooling / Architecture / CSS-design / Testing) and run the matching search strategy from CLAUDE.md. Run all 4 searches. Do not skip any.

After each search, fetch the full page of the 2 most relevant results. Do not rely on search snippets alone.

For complex topics (Module Federation shared scope, signals internals, SSR hydration, zoneless migration, OIDC flows) run 2–3 additional searches.

## Step 4 — Write

Follow the GUIDE TEMPLATE from CLAUDE.md exactly. Apply all code standards. Apply the platform context (WideBot / Hulul / AQL, botId tenancy, Arabic RTL).

Run the quality checklist from CLAUDE.md before saving.

## Step 5 — Save

Create the domain folder if it does not exist. Write the file.

Then print:
```
Done: [N]. [title]
File: guides/[folder]/[filename]
```
