# Sources and checks

Read during research. Everything named here changes: re-check each source at run time and skip anything archived, stale or unavailable in the person's region.

## Where to look, in this order

1. **The assistant's own directory:** its built-in connectors, apps, plugins, skills or marketplace. An official option beats any GitHub project.
2. **Official registries and vendor repos:** the MCP Registry and reference servers (github.com/modelcontextprotocol), github.com/anthropics/skills, github.com/anthropics/claude-plugins-official, and the vendor's own MCP server (for example github.com/github/github-mcp-server).
3. **Curated lists, to find candidates only:** punkpeye/awesome-mcp-servers, wong2/awesome-mcp-servers, VoltAgent/awesome-agent-skills, sickn33/antigravity-awesome-skills, hashgraph-online/awesome-ai-plugins. Being on a list is not a recommendation: check the repo itself.

## Specialist tools by job

Search by job, not by brand. Examples to verify:
- **Finding customers or leads:** B2B contact and company databases (e.g. Apollo), business directories, maps data.
- **Researching companies, competitors, markets:** web-data and scraping platforms with an MCP server (e.g. Apify and its ready-made scrapers), news and website-change monitoring.
- **Any other field:** the same approach, with that field's specialist tools.

For each one, check: what it does for this person, the free tier or starting price, whether their assistant and plan can connect it (some plans can't add apps or custom MCP servers), and a free fallback.

## Checking GitHub repos

- Show the link, stars, last commit date, license and one line on what it does for this person.
- Prefer a commit in the last 12 months, a clear license, a README that matches the task, and few open security issues. Stars are a signal, not proof.
- Flag: no license, no recent activity, broad permissions.
- Local servers (npx, uvx, Docker) only for coding agents (Claude Code, Cursor, Codex). Chat apps take remote, hosted-URL connectors.
- For technical users, suggest scanning MCP servers and skills before installing (e.g. Snyk Agent Scan, github.com/invariantlabs-ai/mcp-scan; check it's still maintained).
- If live search isn't available, give 2–3 ready-made GitHub search queries instead of repo names.

## Inspiration: what others built

- **Claude Explore** (claude.ai/explore): a public gallery of artifacts built with Claude, where "Make your own" copies one. Team and Enterprise plans also have a company page. The public page was not available in the EU or UK at launch, so check the region.
- **NotebookLM:** featured and public notebooks. The "Featured notebooks" tab is only on personal accounts; work and school accounts need direct links.
- **OpenAI Academy:** role guides and prompt packs (e.g. "ChatGPT for sales").
- **GitHub:** Explore, Trending, and topic pages (github.com/topics/…).
- **The tool's own gallery** (e.g. Apify Store) and vendor case studies.
- **Posts or case studies** by people in the same role or industry.

For each example: the link, who made it, what it does, and how to adapt it. If nothing is close, show the nearest one and say how it differs.

## Legal and terms notes (warn, don't block)

- **Germany (UWG §7):** promotional email generally needs prior express consent, even to businesses. A sales call to a business needs at least presumed consent, which courts read strictly.
- **EU:** the GDPR applies to contact data about named people.
- **Site terms:** many sites, including LinkedIn, forbid scraping and automation. The risks are a blocked account, a warning letter or a fine.
- **Lower-risk use:** use lead and web data to pick and research companies, then make a personal first contact.
- Always add: general information, not legal advice. Check with the company's legal team or chamber of commerce.
