<p align="center">
  <img src="https://img.shields.io/badge/Claude%20Code-Skill-5A4FCF?style=for-the-badge" alt="Claude Code Skill badge">
  <img src="https://img.shields.io/badge/No%20API%20Key%20Needed-success?style=for-the-badge" alt="No API key needed badge">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License badge">
</p>

# Search Console Quick Wins

A [Claude Code](https://claude.com/claude-code) skill that turns your
site's real Google Search Console data into concrete, prioritized SEO
fixes. Not generic advice, actual "this page, this exact search
phrase, this is the fix" findings, backed by your own traffic data.

## What you get

Point it at a Search Console property and it will:

- **Find pages Google already shows for real searches that nobody
  clicks.** A page with hundreds of impressions and zero clicks is
  one of the strongest, most concrete SEO signals there is, and it's
  usually hiding in plain sight in the Pages report.
- **Score every finding against a real click-through-rate benchmark**
  for its ranking position, instead of eyeballing a spreadsheet, so you
  work on the handful of gaps that actually matter first.
- **Tell you the exact phrase to add**, verbatim, as a heading or FAQ
  answer. Not "improve your content," but the literal words people
  are typing that your page doesn't yet answer directly.
- **Spot whole missing topics.** Clusters of related searches with
  real demand that no page on your site addresses at all, turned
  into specific, briefed-out new content ideas.
- **Optionally implement the fixes itself**, matching your site's
  existing conventions, if you ask it to. Otherwise it just hands you
  a clean written report.

This came out of using exactly this process on a real small-business
site: one blog post turned out to have 504 impressions and 0 clicks in
16 months because it ranked around position 50 despite clearly being
relevant. A homepage was ranking well for a local search but getting
0% CTR because its meta description didn't mention a city the business
actually served. Both were cheap, specific, high-confidence fixes once
the data made them visible. This skill is that workflow, written down
so it's repeatable on any site.

## Is this for me?

**Yes, if you already use Claude Code day to day, even if you're not a
developer.** There's no coding involved in installing or running this:
no API key to generate, no Google Cloud project to set up, no config
file to edit. The whole install is copy-pasting two terminal commands,
and using it afterward is just asking Claude Code a plain-English
question.

The one real requirement is the [Claude in Chrome](https://chromewebstore.google.com)
browser extension (install it like any other Chrome extension) and
being signed into a Google account in that Chrome that has access to
the Search Console property you want to look at. If you can already
open search.google.com/search-console yourself and see your site's
data, you meet the bar.

## Why no API key, OAuth, or Google Cloud setup

Most Search Console tooling requires registering a Google Cloud
project, enabling the Search Console API, and setting up OAuth or a
service account, real friction for anyone who isn't already
comfortable with that. This skill skips all of it: it drives the real
Search Console website directly, through the Claude in Chrome
browser extension, using whatever Google account you're already
signed into. If you can open Search Console in your own browser today,
you already meet the requirement.

The honest tradeoff: because it needs a real, logged-in browser
session, it only runs interactively, with you present. It isn't a
scheduled or headless monitoring tool. If you want that, the official
Search Console API is the right tool for the job, not this.

## Requirements

1. **Claude Code**, installed and working.
2. **The Claude in Chrome browser extension**, installed and enabled.
3. **A Google account signed into that Chrome profile** with at least
   Restricted access to the Search Console property for the site you
   want to audit.
4. *(Optional)* **The site's source checked out locally**, only needed
   if you want the skill to implement fixes itself rather than just
   produce a report.

## Installing it (step by step, from the terminal)

Claude Code skills are just a folder that Claude Code watches. Here is
the full install, start to finish:

**1. Clone this repository.**

```bash
git clone https://github.com/heighterses/search-console-quick-wins.git
```

**2. Copy the skill into your personal skills folder**, so it's
available in every project:

```bash
mkdir -p ~/.claude/skills
cp -R search-console-quick-wins ~/.claude/skills/
```

Prefer it scoped to a single project instead? Copy it into that
project's `.claude/skills/` folder instead of `~/.claude/skills/`.

**3. Open (or return to) a Claude Code session.** Claude Code watches
the skills folder while it's running, so you usually don't need to
restart anything. If the skill doesn't show up right away, run:

```
/reload-skills
```

**4. Confirm it installed.** Inside a Claude Code session, run:

```
/skills
```

and look for `search-console-quick-wins` in the list. You can also run
`/skill-doctor` for more detail on any installed skill.

That's the entire install. No build step, no dependencies to download,
no key to paste anywhere.

## Using it

Once it's installed, just ask, in plain language, inside a Claude Code
session that has Claude in Chrome available:

> "Can you look at Search Console for example.com and find any quick
> SEO wins?"

> "Why isn't this blog post getting any clicks even though it shows up
> in Search Console?"

> "What blog posts should we write next based on what people are
> actually searching for?"

The skill figures out the property, widens the date range, reads the
Pages and Queries reports, scores what it finds, and writes a report.
If you want it to go further and actually edit pages or draft new blog
posts, say so explicitly. It defaults to a read-only report and will
ask before touching any code or making any commit.

## Privacy

This reads your site's real analytics through your own authenticated
Google session. It doesn't send that data anywhere beyond the current
conversation and whatever report file you ask it to write. If you're
filing a bug report about this skill, please don't paste real traffic
numbers or your domain alongside sensitive business context into a
public issue. Describe the problem in general terms instead.

## Contributing

Issues and pull requests are welcome. If you run this on your own site
and it misbehaves or misreads the Search Console UI (Google changes
that UI from time to time), a short description of what it got wrong
is more useful than a screenshot with real traffic data in it.

## License

MIT. See [LICENSE](LICENSE).
