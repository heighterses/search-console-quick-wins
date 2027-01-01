# Search Console Quick Wins

A [Claude Code](https://claude.com/claude-code) skill that turns your
site's real Google Search Console data into concrete, prioritized SEO
fixes — not generic advice, actual "this page, this exact search
phrase, this is the fix" findings, backed by your own traffic data.

## What you get

Point it at a Search Console property and it will:

- **Find pages Google already shows for real searches that nobody
  clicks** — a page with hundreds of impressions and zero clicks is
  one of the strongest, most concrete SEO signals there is, and it's
  usually hiding in plain sight in the Pages report.
- **Score every finding against a real click-through-rate benchmark**
  for its ranking position, instead of eyeballing a spreadsheet, so you
  work on the handful of gaps that actually matter first.
- **Tell you the exact phrase to add**, verbatim, as a heading or FAQ
  answer — not "improve your content," but the literal words people
  are typing that your page doesn't yet answer directly.
- **Spot whole missing topics** — clusters of related searches with
  real demand that no page on your site addresses at all — and turn
  them into specific, briefed-out new content ideas.
- **Optionally implement the fixes itself**, matching your site's
  existing conventions, if you ask it to — otherwise it just hands you
  a clean written report.

This came out of using exactly this process on a real small-business
site: one blog post turned out to have 504 impressions and 0 clicks in
16 months because it ranked around position 50 despite clearly being
relevant; a homepage was ranking well for a local search but getting
0% CTR because its meta description didn't mention a city the business
actually served. Both were cheap, specific, high-confidence fixes once
the data made them visible — this skill is that workflow, written down
so it's repeatable on any site.

## Why no API key, OAuth, or Google Cloud setup

Most Search Console tooling requires registering a Google Cloud
project, enabling the Search Console API, and setting up OAuth or a
service account — real friction for anyone who isn't already
comfortable with that. This skill skips all of it: it drives the real
Search Console website directly, through the [Claude in Chrome
browser extension](https://www.anthropic.com), using whatever Google
account you're already signed into. If you can open Search Console in
your own browser today, you already meet the requirement.

The honest tradeoff: because it needs a real, logged-in browser
session, it only runs interactively, with you present. It isn't a
scheduled or headless monitoring tool — if you want that, the official
Search Console API is the right tool for the job, not this.

## Requirements

1. **Claude Code**, with the **Claude in Chrome** extension installed
   and enabled.
2. **A Google account signed into that Chrome profile** with at least
   Restricted access to the Search Console property for the site you
   want to audit.
3. *(Optional)* **The site's source checked out locally**, only needed
   if you want the skill to implement fixes itself rather than just
   produce a report.

## Installing it

Claude Code skills are just a folder. Copy this one into either:

- `~/.claude/skills/search-console-quick-wins/` to make it available
  in every project, or
- `<your-project>/.claude/skills/search-console-quick-wins/` to scope
  it to one project.

```bash
git clone https://github.com/<you>/search-console-quick-wins.git
cp -r search-console-quick-wins ~/.claude/skills/
```

(Replace the clone URL once this is published somewhere — see
[Publishing](#publishing-this-yourself) below if you're picking this
up as a local copy.)

## Using it

Just ask, in plain language, inside a Claude Code session that has
Claude in Chrome available:

> "Can you look at Search Console for example.com and find any quick
> SEO wins?"

> "Why isn't this blog post getting any clicks even though it shows up
> in Search Console?"

> "What blog posts should we write next based on what people are
> actually searching for?"

The skill figures out the property, widens the date range, reads the
Pages and Queries reports, scores what it finds, and writes a report.
If you want it to go further and actually edit pages or draft new blog
posts, say so explicitly — it defaults to a read-only report and will
ask before touching any code or making any commit.

## Privacy

This reads your site's real analytics through your own authenticated
Google session. It doesn't send that data anywhere beyond the current
conversation and whatever report file you ask it to write. If you're
filing a bug report about this skill, please don't paste real traffic
numbers or your domain alongside sensitive business context into a
public issue — describe the problem in general terms instead.

## Publishing this yourself

This was generated as a local, standalone project, ready for its own
git history and a public repo if you want to share it. It isn't
published anywhere yet — if you'd like to put it on GitHub, `git init`
has already been run here; create a repo and push when you're ready.

## License

MIT — see [LICENSE](LICENSE).
