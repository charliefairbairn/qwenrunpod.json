# What the Tesco research skill does

One skill, `tesco-retail-research`, rebuilds or refreshes this whole collection. Any AI agent that can search the web and use Zegazone can run it.

## How to run it
- **Weekly**: "Run the Tesco retail research skill for the last 7 days."
- **Monthly**: "Run the Tesco retail research skill for the last 30 days."
- **Ad hoc**: give dates or a topic, for example "Run it for 1 to 15 January" or "Run only the mergers and acquisitions part".

The first run builds the layout. Every later run first moves the current report, unchanged, into a dated folder inside **Archive**, then builds a fresh report in its place. Nothing is deleted.

## What the agent needs
Required:
- **Zegazone connector**, signed in as the collection's owner.
- **A web search tool** that can limit a search to one domain.
- **Plain HTTPS requests** (for example curl), with network access to `publish.x.com`, `publish.twitter.com` and Zegazone's upload host.
- **An image renderer** for square covers and thumbnails.

Optional:
- **Composio with a connected YouTube account**, for better YouTube search. Web search is the fallback.
- **Sub-agents**, to run the searches in parallel.
- **A page-fetch tool**, to read articles in full.
- **Git access**, to commit the Markdown files.
- **A scheduler**, for unattended weekly or monthly runs.

Not needed: any X or Twitter account, API key or connector.

## What it produces
- **Tesco's Research** with a main summary note.
- Nine source sub-collections: Tesco, Sainsbury's, Asda, Aldi, Lidl, Morrisons, M&S and Ocado, Waitrose, Co-op and Iceland, and Market-wide.
- **Mergers and Acquisitions**: summary plus sources.
- **Laws and Regulation**: summary plus sources.
- Square covers and thumbnails throughout.

## How it gets the information
1. **Seven parallel web sweeps**: five by retailer group, one for mergers and acquisitions, one for laws and regulation. Each returns sourced items with a URL, outlet, date and factual summary.
2. **X (Twitter)** without a login: find posts by web search limited to x.com, read each through X's public embed service, and date it from its post id.
3. **YouTube** by web search, used as sentiment only.
4. Sources are de-duplicated and filed one item each in the matching sub-collection.
5. Three Markdown summaries are written from the filed sources, each ending with what was not found or not verified.

## Why one skill, not several
The mergers and regulation searches use the same method as the retailer searches and differ only in their brief, so they are steps inside the one skill. They can still be run alone as an ad hoc run.

## Limits to know
- Many news sites cannot be opened by a cloud agent, so summaries often rest on search results.
- X is sampled, not searched in full.
- Scheduling is not part of the skill: set up a weekly or monthly task that asks an agent to run it.

A copy of the skill is also in the repository at `skills/tesco-retail-research/SKILL.md`.
