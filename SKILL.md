---
name: search-console-quick-wins
description: Audits a website's real Google Search Console data to find concrete, evidence-backed SEO "quick win" opportunities - pages Google already shows for real searches but that get too few clicks for their ranking position, plus whole topics with clear search demand the site never wrote content for. Drives the Search Console web UI directly through the Claude in Chrome browser extension using the user's own signed-in Google account, so it needs no API key, OAuth setup, or Google Cloud project - just Chrome already logged into Search Console for the site. Use this whenever the user asks about SEO, organic traffic, "why isn't this page getting clicks," Search Console, impressions vs. clicks, content gaps, what blog posts to write next, or wants any kind of SEO audit or content opportunity analysis - even if they don't say "Search Console" by name, and even if they only vaguely gesture at wanting "more SEO" or "more traffic." Also use it when the user wants to turn real analytics data into specific page edits or new blog post topics, since this skill covers finding the opportunity AND (optionally, on request) implementing the fix.
---

# Search Console Quick Wins

Most SEO advice is generic ("add more content," "improve your meta
tags") because it isn't grounded in what a specific site's own search
traffic is actually doing. This skill fixes that: it reads the site's
real Google Search Console data, finds the handful of pages and topics
where the gap between "Google already shows this to people searching"
and "people actually click it" is large and explainable, and turns each
one into either a concrete edit or a concrete new-content brief.

The reasoning behind the whole approach: Search Console tells you,
query by query and page by page, exactly what people typed, how often
they saw your site, what position you ranked at, and whether they
clicked. That is a vastly more reliable signal for "what should we
write or fix next" than guessing from keyword-volume tools or generic
best-practice checklists, because it's your actual site's actual
demand, already confirmed to exist.

## What you need before starting

Tell the user up front what this requires, since it's different from
most SEO tooling:

1. **The Claude in Chrome browser extension**, installed and enabled.
   This skill works by clicking around the real Search Console website
   in the user's own Chrome, the same way a person would - it does
   **not** use the Search Console API, so there's no OAuth client, no
   Google Cloud project, no API key to set up. That's the whole point:
   zero setup beyond having the extension and being logged in.
2. **A Google account, already signed into Chrome, with access to the
   target property in Search Console** (Owner, Full, or Restricted -
   Restricted is enough, since this skill only reads performance data).
   If you're not sure it's signed in or has access, that's the first
   thing to check, not something to assume.
3. **Optional: the site's source code checked out locally**, only
   needed if the user wants you to go beyond a findings report and
   actually edit pages or write new posts. Without it, you still
   produce a complete, useful report - you just can't make the edits
   yourself.

If the Claude in Chrome tools aren't loaded yet, load the core set in
one batched call before doing anything else:
`ToolSearch("select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__find,mcp__claude-in-chrome__get_page_text,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp")`.

## The one real limitation, stated honestly

Because this drives a real, logged-in browser session, it only works
**interactively**, with a human's Chrome available right now. It can't
run unattended, on a schedule, or in CI the way an API-based tool
could. If the user wants hands-off, scheduled SEO monitoring, say so
plainly and suggest the official Search Console API as the right tool
for that job instead - don't pretend this does something it doesn't.

## Step 1 - Pick the property and confirm access

Navigate to `https://search.google.com/search-console`. If the account
has more than one property, or you're not sure which one the user
means, click the property switcher (top left) and show them the list
rather than guessing - a wrong property produces a confidently wrong
report. If the target domain isn't listed at all, that's a hard stop:
tell the user the signed-in Google account doesn't have access to that
property in Search Console, and that they need to either sign into the
right account or get added as a user on the property before this can
proceed.

## Step 2 - Widen the date range

Open **Performance → Search results**, then the date-range picker, and
select the longest available window (Search Console typically offers
up to 16 months). A short window (the default is usually 3 months)
hides real but lower-frequency query patterns - several of the best
findings in past runs only became visible once the window covered a
year or more.

## Step 3 - Find pages where Google shows it but nobody clicks

Switch to the **Pages** tab of the same report, sorted by impressions
descending. Before reading the table, check the **Average CTR** and
**Average position** boxes above the chart (next to Total clicks/Total
impressions) - they're unchecked by default, and without them the
table only shows clicks and impressions, not the CTR or position
numbers you need for step 5. This is easy to miss and costs real time
rediscovering it if you skip it.

Look for pages with meaningfully high impressions relative to the rest
of the site, but zero or near-zero clicks. This single view is usually
the fastest way to the best findings: a page with hundreds of
impressions and 0 clicks is Google actively telling you "I think this
page is relevant," which is a much stronger signal than anything you
could infer from the page's content alone.

Don't stop at the top of the list once you've confirmed the data loaded.
Scan at least the top 20-30 rows, since a smaller site's single best
opportunity is sometimes the 8th or 12th row, not the 1st.

A practical note on reading the numbers: this report is a single-page
app, and `get_page_text` can occasionally return a stale snapshot from
before your last click or filter change rather than what's currently
on screen - it's usually right, but when a number looks off, or right
after you've just changed a filter, date range, or tab, take a
screenshot and read the real figures off that instead of trusting text
extraction blindly. Treat the screenshot as the source of truth for any
number that ends up in the report.

## Step 4 - Drill into the queries behind each flagged page

Click a flagged page's row to filter the report down to just that
page, then switch to the **Queries** tab. This shows exactly which
search phrases are driving that page's impressions - usually a mix of
close variants of the same underlying question ("knee pain when
sitting," "knee pain while sitting," "why does my knee hurt when I
sit," and so on). Note the phrasing people actually use; you'll need it
word-for-word in step 6, not paraphrased.

The click itself is sometimes less reliable than it looks: clicking a
row can shift the layout, reset scroll position, or land you somewhere
slightly different than intended, especially right after a filter was
just applied or cleared. Take a screenshot after clicking to confirm
you're actually looking at the filtered Queries tab for the page you
meant, rather than chaining several blind clicks in a row.

**Check whether the same query shows up as a top driver on more than
one page** before concluding anything about either page. A query (most
often the brand name itself) can legitimately drive impressions on
several different pages at once - the homepage, plus an About or
Contact page Google is showing as a secondary result underneath it.
When that happens, the secondary page's CTR for that query is
naturally close to zero (searchers already clicked the homepage above
it and don't need the second link too), and that is not a real snippet
problem worth fixing - it's completely normal sitelink-style behavior.
Compare the same query's stats across each page it appears on (filter
by query instead of by page, or check each page's Queries tab for that
query) before flagging a page as a CTR failure. This is one of the most
valuable distinctions to get right, since mistaking brand-query
dilution for five separate broken pages wastes a lot of effort chasing
fixes that were never needed.

## Step 5 - Score what you find, don't just eyeball it

Read `references/ctr-benchmarks.md` for the full benchmark table and
the reasoning behind it. In short: look up the expected CTR for a
page/query's average position, compare it to the actual CTR, and
multiply the gap by impressions to get a rough "opportunity size" in
extra clicks. Rank every candidate finding by this number before
deciding what's worth writing up - it keeps you from spending the
user's time on a technically-real but tiny gap while missing a bigger
one further down an unsorted list.

That reference file also explains the two different failure modes
(snippet/CTR problem at a decent position vs. ranking-depth problem
when the position is very deep) - get this distinction right for each
finding, because it changes what the fix should be.

## Step 6 - Turn each real finding into a specific fix

For every finding that clears a meaningful opportunity-size bar (use
judgment - on a small site even 10-20 estimated extra clicks a month
can be the single biggest lever available; on a large site you'd raise
the bar):

- **If you have repo access**, open the actual page template/content
  and check: does any heading, FAQ entry, or the meta description
  literally contain the phrase people are searching? If not, that's
  usually the entire fix - add a heading or short FAQ entry using the
  literal phrase as close to verbatim as reads naturally, answer it
  directly in the first sentence or two, the same way a featured
  snippet would want to quote it. For a snippet/CTR-type finding
  specifically (good position, low CTR), also check whether the meta
  description actually matches what that searcher wants to see (a
  location, a price, a specific feature) - a mismatched snippet is an
  extremely common, extremely cheap fix.
- **If you don't have repo access**, write the specific recommendation
  anyway (which page, which exact phrase to add as a heading, what the
  new meta description should say) so the user or their developer can
  apply it without having to re-derive your reasoning.
- **Always look for a missing internal link** while you're in the
  content: does this page link to (and get linked from) the other
  pages on the site that cover the same topic commercially? A blog
  post about a symptom and the service page that treats it are a
  classic pair that should link to each other and often don't.

## Step 7 - Separately, look for whole missing topics

While you're reading the Queries data, watch for **clusters** of
related phrasings that don't map to any existing page at all, not even
a poorly-ranking one - these won't show up as a "flagged page" in step
3 because there's no page to flag. A cluster is worth a new-content
recommendation when you can see real repeated demand (several distinct
but closely related phrasings, ideally with decent combined
impressions) around a sub-topic the site's existing content doesn't
address.

When recommending new content:

- Base the topic and title on the literal phrasing from the data, not
  a generic rewrite of it.
- Recommend genuinely substantial content (roughly 800-1,200 words is
  a reasonable range for most informational topics - thin content
  rarely ranks, but padding for its own sake doesn't help either),
  organized with the literal question as an early heading, answered
  directly in the opening sentences, the same pattern as step 6.
- Recommend cross-linking the new piece to the relevant commercial/
  service page and to any sibling pieces on closely related sub-topics.
- If you're asked to write the post yourself (implement mode), match
  the site's existing voice, front-matter format, and image conventions
  exactly - read two or three existing posts/pages first rather than
  guessing the format. If the site sources its own stock imagery, and
  you select an external stock photo for a new post, verify the image
  URL actually resolves to a real image before using it (a broken
  image is worse than no image) and check the source's license permits
  commercial reuse.

## Step 8 - Implement mode (only with explicit opt-in)

Default to **report-only**. Only make edits to the site's codebase if
the user explicitly asks you to implement the fixes, not just because
you found them. When you do implement:

- Match existing conventions exactly (template structure, front
  matter, heading style, voice) rather than introducing a new pattern.
- Verify every change before calling it done: render the changed
  page(s) (a local dev server, a test client, or whatever the project's
  own testing convention is - check for one, e.g. a CONTRIBUTING file
  or test folder, rather than assuming), and check that every new
  internal link actually resolves.
- Summarize exactly what changed, then **ask explicitly before
  committing or pushing** - this skill should never commit or push on
  its own initiative, the same as any other code change a user hasn't
  separately pre-authorized.

## Step 9 - Write the report

Produce the findings as a Markdown report regardless of whether you're
also implementing fixes - it's the primary deliverable, and it's what
makes a second run later comparable to this one. Save it to
`.seo-reports/<domain>-<yyyy-mm-dd>.md` in the site's own repo if one
is available (create the folder if it doesn't exist), or just present
it in the conversation if there's no repo to save it into.

Use this structure:

```markdown
# Search Console quick-wins report - <domain> - <date>

## Summary
<1-3 sentences: what's the overall traffic picture, how many findings,
roughly how much opportunity is on the table>

## Snippet/CTR fixes (good position, underperforming CTR)
| Page | Query (verbatim) | Impressions | Position | Actual CTR | Benchmark CTR | Est. opportunity | Suggested fix | Status |
|---|---|---|---|---|---|---|---|---|

## Ranking-depth gaps (relevant but ranking too deep to get clicked)
| Page | Query (verbatim) | Impressions | Position | Suggested fix | Status |
|---|---|---|---|---|---|

## New content opportunities (demand with no page at all)
| Topic | Representative queries | Combined impressions | Suggested title/angle | Status |
|---|---|---|---|---|

## Notes
<anything that needs a judgment call flagged for the user - ambiguous
intent, a finding that might be brand confusion or seasonal noise
rather than a real gap, pages you didn't have time to check deeply>
```

`Status` starts as `Not yet implemented` (report-only run) or
`Implemented - pending commit` / `Implemented - pushed` as applicable.
If a previous dated report exists for the same domain, open it and note
in the Summary which past findings improved, which didn't move, and
which are new this run - that comparison is often more valuable to the
user than the current snapshot alone. If there's no repo available to
check for a previous report (or this is simply the first run), say so
plainly in the Summary rather than silently skipping the comparison -
the user should know this is a baseline, not be left wondering why it
wasn't mentioned.

## Safety and privacy

This reads a real business's real, sometimes sensitive, analytics data
through a human's own authenticated session. Some things that follow
from that:

- Never transmit this data anywhere outside the conversation and the
  report file you're asked to write - no external service, no third
  party, nothing baked into this skill's own files for future runs to
  "remember."
- If the user asks for help debugging this skill itself (a bug report,
  an issue on wherever it's hosted), remind them not to paste real
  query data, real traffic numbers, or their domain alongside sensitive
  business context into a public place - describe the bug in general
  terms instead.
- This skill only ever reads Search Console (clicking through read-only
  reporting screens). It never needs to, and should never attempt to,
  change anything inside Search Console itself (property settings,
  user access, removals) - if a step seems to require that, stop and
  ask the user, since that's outside this skill's purpose.
