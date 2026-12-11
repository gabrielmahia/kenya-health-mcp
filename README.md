# 🏥 Kenya Health MCP

> **Health information only. Not medical advice.** This tool returns general public information. It does not diagnose, prescribe, or replace a qualified health worker. In an emergency in Kenya, call **999** or **112**, or Kenya Red Cross **1199**. *Taarifa kwa jumla tu, si ushauri wa kitabibu.* Status: experimental, not clinically validated.

<!-- mcp-name: io.github.gabrielmahia/kenya-health-mcp -->
MCP server for Kenya health information: a SHIF contribution calculator, a small hand-compiled facility sample (not the master facility list), the maternal care schedule and health rights. It has no live KHIS or DHIS2 connection.
See also: [swahili-health-mcp](https://github.com/gabrielmahia/swahili-health-mcp)

## Live data

- `dhs_health_indicator`: official Kenya DHS 2022 figures (vaccination, stunting, skilled birth attendance, modern contraception, under-five mortality), nationally or by county, via the [DHS Program API](https://api.dhsprogram.com).

Each live answer names its source, attribution and retrieval time; if a service does not answer, the tool returns an error instead of a number. The other tools are unchanged.

## IP & Collaboration

MIT licensed. Feedback via GitHub Issues only — pull requests are not accepted. Demo data is labeled DEMO and is not suitable for operational decisions. Full policy: [docs/architecture/IP_POLICY.md](docs/architecture/IP_POLICY.md). Security reports: see [SECURITY.md](SECURITY.md).

<!-- interconnect:v2 -->
## Part of the East Africa coordination stack

- **Install & run:** `pip install reli-cli && reli list` — the MCP servers on the [official MCP Registry](https://registry.modelcontextprotocol.io) under `io.github.gabrielmahia`
- **Evaluate any model on Swahili agent tasks:** [kipimo](https://github.com/gabrielmahia/kipimo) · [dataset](https://huggingface.co/datasets/gmahia/kipimo) · [leaderboard](https://huggingface.co/spaces/gmahia/kipimo-leaderboard)
- **Coordinate across servers:** [africa-coord-bus](https://pypi.org/project/africa-coord-bus/) — offline-first event bus with a built-in Kenya routing table
- **Datasets:** [huggingface.co/gmahia](https://huggingface.co/gmahia) · **Docs hub:** [nairobi-stack](https://github.com/gabrielmahia/nairobi-stack)

Model-agnostic by design: closed APIs, open-weight models, and small distilled models are all first-class citizens.
<!-- /interconnect:v2 -->
