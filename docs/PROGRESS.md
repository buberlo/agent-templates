# Migration progress

## Completed (2026-12-01) — Batch 22

- **Hand rewrites (12 project-management and research-knowledge backlog templates):** Kanban board flow health review with WIP limits, aging items, cycle time, and GitHub Projects via the GitHub Official MCP (`project-management/agile-kanban`); incoming bug report triage into Jira or Linear with duplicate search, severity and priority split, reproduction fields, and team routing (`project-management/jira-linear`); project plan from a goal statement with a work breakdown, dependencies, critical path, Mermaid Gantt chart, risk register, and assumptions (`project-management/planning`); monthly portfolio report with on track, at risk, and off track milestone evidence, insights notes, and decisions needed (`project-management/reporting`); personal Todoist inbox triage and weekly review with next actions, realistic due dates, and overdue cleanup proposals (`project-management/tasks`); structured literature search protocol with OpenAlex, Semantic Scholar, and arXiv, a screening log, and PRISMA-style flow counts (`research-knowledge/academic`); Zotero tool routing across zotero-mcp local and web modes, the Zotero Web API v3, and Better BibTeX exports (`research-knowledge/library-zotero`); building a Zotero collection from a reading list with DOI imports, a collection and tag scheme, notes, and bibliography export (`research-knowledge/library-zotero`); patent search tool routing across Google Patents, EPO OPS, the USPTO Open Data Portal, and IPC classes (`research-knowledge/patents`); building and evaluating a small RAG index in Qdrant or Chroma with chunking, an embedding record, a retrieval question set, and a refresh plan (`research-knowledge/rag-memory`); research briefing with Exa search and Perplexity Sonar with quote-level citations and conflicting-source handling (`research-knowledge/web-research`); web research tool routing for the reference fetch server, Brave Search, Tavily, Firecrawl, and Playwright with cost, robots, and prompt-injection handling (`research-knowledge/web-research`). Each now has English frontmatter with real source URLs (no star counts), a task-specific full-sentence system prompt, a numbered workflow, tool stack, definition of done, security notes, pitfalls, a sources list, and two self-written examples. Agents propose changes only; humans approve issue writes, card moves, WIP limit changes, reports to stakeholders, Zotero imports and edits, vector-store writes, and external sharing.
- **Official facts cited only with listed sources:** Kanban Guide workflow and flow metrics, GitHub Projects fields and insights docs, and the Scrum Guide; Atlassian Rovo MCP, JQL advanced search, and Linear MCP and triage docs; Mermaid Gantt syntax and the reference filesystem server; GitHub project insights, Linear project and initiative updates, Notion MCP, and Linear MCP; todoist-ai, Todoist API v1, and the Hermes todoist optional MCP; OpenAlex, Semantic Scholar, arXiv, and PRISMA 2020; zotero-mcp, the Zotero Web API v3, Better BibTeX, and the Zotero collections, export, and bibliography docs; Google Patents, EPO OPS, the USPTO Open Data Portal, and WIPO IPC; the Qdrant and Chroma MCP servers and docs plus the reference memory server; the Exa MCP and docs, Perplexity API docs, and the Perplexity MCP server; the reference fetch server, Brave Search, Tavily, Firecrawl, and Playwright MCP servers.
- **Sources:** `research/SOURCES.md` gained a Batch 22 heading with 27 new unique URLs. Unique HTTP sources 563 → 590.
- **Quality backlog:** **60 → 48** entries in `scripts/quality_backlog.txt`.
- **Validator:** `python3 scripts/validate_and_index.py` and `--check` — 0 errors, no warnings for the rewritten templates; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** unchanged at **342** templates, **27** domains, **199** categories.

## Completed (2026-11-30) — Batch 21

- **Eight new templates (gaming, hardware, science, and personal lifestyle categories that only had a generic workflow template):** Read-only OBS Studio stream preflight over obs-websocket v5 or obs-mcp (`gaming-modding/streaming-gaming`); Steam library backlog triage with IPlayerService/GetOwnedGames or steam-mcp-server (`gaming-modding/game-libraries`); Klipper print preflight through the Moonraker API or moonraker-mcp (`hardware-embedded/3d-printing`); logic analyzer capture and UART/I2C decode with sigrok-cli (`hardware-embedded/electronics-diagnostics`); ODE solver choice and tolerance convergence study with SciPy `solve_ivp` (`science-engineering/simulation-numerics`); RFC requirement extraction with RFC Editor status, obsoleted_by chain, and errata check (`science-engineering/tech-standards`); eLabFTW experiment entry drafting via API v2 or elabmcp (`science-engineering/lab-notes`); recipe import, cleanup, and scaling in a self-hosted Mealie via mealie-mcp-server (`personal-lifestyle/food-recipes`). Each has English frontmatter with real source URLs (no star counts), a task-specific full-sentence system prompt, a numbered workflow, tool stack, definition of done, security notes, pitfalls, a sources list, and two examples labeled as self-written example data. Agents read and draft only; humans start streams and prints, connect probes, approve model or register changes, sign or lock lab entries, and confirm every recipe, meal plan, or shopping list write.
- **Real data in examples:** The SciPy examples use solver counters and values from an actual run of the self-written example models with SciPy 1.18.1 (labeled as such). The RFC examples quote real RFC Editor metadata (RFC 2616 → RFC 7230 → RFC 9110/9112 chain, RFC 9112 updated by RFC 9931), real errata states for RFC 9110 and RFC 9112, and real BCP 14 sentences from RFC 9112 Section 6.3 and RFC 9110 Section 8.6, each with its source URL and the retrieval date.
- **MCP catalog:** Added obs-mcp, steam-mcp-server, moonraker-mcp, sigrok-cli, SciPy solve_ivp, the RFC Editor metadata and IETF Datatracker API, elabmcp, and mealie-mcp-server. **137 → 145** entries.
- **Sources:** `research/SOURCES.md` gained a Batch 21 heading with 48 new unique URLs. Unique HTTP sources 515 → 563.
- **Counts:** README templates 334 → 342, MCP entries 137 → 145; `mcp/README.md` 137 → 145.
- **Validator:** `python3 scripts/validate_and_index.py` and `--check` — 0 errors, no warnings for the new templates; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** **342** templates, **27** domains, **199** categories. Quality backlog unchanged at **60** entries.

## Completed (2026-11-30) — Batch 20

- **Eight new templates (software development, IT operations, data, research, office, security, and ai-ops):** Structural codemod planning and rollout with ast-grep (`software-development/refactoring`); iOS TestFlight release preflight with fastlane (`software-development/mobile-apps`); read-only endpoint compliance inventory with osquery SQL (`it-operations-support/endpoint-mdm`); messy CSV validation and cleaning with pandera (`data-analytics/data-cleaning`); reference list verification against Crossref (`research-knowledge/grounded-citations`); codebase-derived Mermaid diagrams with CLI validation (`office-documents/diagrams-whiteboard`); authorized memory image triage with Volatility 3 (`security/forensics`); MCP server contract testing with the MCP Inspector CLI (`ai-ops/mcp-server-build`). Each has English frontmatter with real source URLs (no star counts), a task-specific full-sentence system prompt, a numbered workflow, tool stack, definition of done, security notes, pitfalls, a sources list, and two self-written examples. Agents propose changes only; humans approve codemod applies, TestFlight uploads and external distribution, endpoint remediation, cleaning rules that change meaning, DOI corrections, documentation changes, and any forensic escalation.
- **Official facts cited only with listed sources:** ast-grep rule and test docs plus ast-grep-mcp; fastlane match, build_app, upload_to_testflight, increment_build_number, and App Store Connect API docs plus the TestFlight overview; osqueryi, SQL, configuration, and repository docs; pandera DataFrameModel, checks, lazy validation, and pandas missing-data docs; Crossref REST API, polite-pool, Retraction Watch, Swagger, and DOI handbook; Mermaid syntax, library, and CLI docs; Volatility 3 basics and Windows and Linux tutorials plus NIST SP 800-86; MCP Inspector docs and CLI, the 2026-07-28 tools and security pages, and the build-server guide.
- **MCP catalog:** Added ast-grep-mcp, fastlane, osquery, pandera, the Crossref REST API, the Mermaid CLI, and Volatility 3; added `ai-ops/mcp-server-build` to MCP Inspector (official). **130 → 137** entries.
- **Sources:** `research/SOURCES.md` gained a Batch 20 heading with 47 new unique URLs (the pandas missing-data, Crossref REST API, MCP Inspector, and MCP Inspector repository URLs were already listed). Unique HTTP sources 468 → 515.
- **Counts:** README templates 326 → 334, MCP entries 130 → 137; `mcp/README.md` 130 → 137.
- **Validator:** `python3 scripts/validate_and_index.py` and `--check` — 0 errors, no warnings for the new templates; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** **334** templates, **27** domains, **199** categories. Quality backlog unchanged at **60** entries.

## Completed (2026-11-30) — Batch 19

- **Hand rewrites (12 devops-cloud and education backlog templates):** Azure resource operations with Azure CLI and Azure MCP (`devops-cloud/cloud-azure`); monthly multi-cloud cost review with top movers and savings proposals (`devops-cloud/cloud-costs`); Google Cloud project operations with gcloud and IAM review (`devops-cloud/cloud-gcp`); Dockerfile and image slimming review with multi-stage builds (`devops-cloud/docker-container`); AWS account baseline in Terraform with remote state and guardrails (`devops-cloud/iac-terraform`); Kubernetes deployment rollout and pod debugging with kubectl (`devops-cloud/kubernetes`); logging hygiene and query design review across services (`devops-cloud/logging`); course creation tool routing for MCP servers and skills (`education/course-creation`); Anki flashcard creation with atomic cards and cloze imports (`education/flashcards`); CEFR-aware language coaching with sentence mining and review (`education/languages`); student literature research with OpenAlex, arXiv, and Zotero (`education/study-research`); Socratic tutoring sessions with hint ladders and integrity rules (`education/tutoring`). Each now has English frontmatter with real source URLs (no star counts), a task-specific full-sentence system prompt, a numbered workflow, tool stack, definition of done, security notes, pitfalls, a sources list, and two self-written examples. Agents propose changes only; humans approve applies, resource deletions, IAM and RBAC changes, registry pushes, production rollbacks, Anki imports, audio generation, and graded work.
- **Official facts cited only with listed sources:** Azure CLI install, Azure MCP and RBAC docs, kubelogin; AWS Cost Explorer and Azure and Google Cloud cost and budget docs plus Infracost and the FinOps Framework; gcloud, IAM, project, and Cloud Logging docs; Docker build best practices, multi-stage builds, engine security, hadolint, and dive; Terraform S3 backend and AWS provider docs, Terraform MCP server, CloudTrail, and S3 Block Public Access; Kubernetes Deployment, kubectl rollout, pod debugging, and probe docs plus kubernetes-mcp-server; Loki query docs, OpenTelemetry logs, Grafana MCP, journalctl, and the OWASP Logging Cheat Sheet; Anthropic skills, the Agent Skills specification, MarkItDown, the reference filesystem server, WCAG 2.2, and the Hermes microsoft-office skill; Anki docs, text import, the spaced-repetition FAQ, FSRS, AnkiConnect, and the shared add-on page; the CEFR reference, Anki, ElevenLabs MCP, and Tatoeba; OpenAlex, arXiv, Crossref, Zotero, and MarkItDown; OpenStax, the reference memory server, Anki, and WCAG 2.2.
- **Sources:** `research/SOURCES.md` gained a Batch 19 heading with 39 new unique URLs. Unique HTTP sources 429 → 468.
- **Counts:** README templates unchanged at 326, MCP entries unchanged at 130; `mcp/README.md` unchanged at 130.
- **Validator:** `python3 scripts/validate_and_index.py` and `--check` — 0 errors, no warnings for the rewritten templates; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** unchanged at **326** templates, **27** domains, **199** categories. Quality backlog **72 → 60** entries.

## Completed (2026-11-30) — Batch 18

- **Eight new templates (cloud, data, IT operations, media, and ai-ops):** Azure Bicep what-if deployment review with a change risk table (`devops-cloud/cloud-azure`); Google Cloud IAM basic-role audit with predefined replacements (`devops-cloud/cloud-gcp`); PostgreSQL slow-query review with EXPLAIN ANALYZE and an index plan (`data-analytics/sql-queries`); email authentication DNS audit for SPF, DKIM, and DMARC (`it-operations-support/network`); podcast loudness normalization with the FFmpeg loudnorm two-pass workflow (`media/audio-editing`); Proxmox VE vzdump backup review and isolated restore test (`it-operations-support/homelab`); photo metadata privacy audit and safe stripping with ExifTool (`media/photo-imaging`); structured-output prompt and JSON Schema design across providers (`ai-ops/prompt-engineering`). Each has English frontmatter, a task-specific full-sentence system prompt, a numbered workflow, tool stack, definition of done, security notes, pitfalls, cited sources, and two self-written examples. Agents propose changes only; humans approve deployments, IAM changes, schema changes, DNS records, media processing targets, restores, metadata writes, and production prompts.
- **MCP catalog:** Added Azure MCP Server (microsoft/mcp), Postgres MCP Pro (crystaldba), ExifTool (CLI), and Proxmox VE vzdump and qmrestore (CLI); confirmed `media/audio-editing` on the FFmpeg entry. **126 → 130** entries.
- **Sources:** `research/SOURCES.md` gained a Batch 18 heading with 39 new unique URLs (the reference filesystem and Google sender-guidelines URLs were already listed). Unique HTTP sources 390 → 429.
- **Counts:** README templates 318 → 326, MCP entries 126 → 130; `mcp/README.md` 126 → 130.
- **Validator:** `python3 scripts/validate_and_index.py` and `--check` — 0 errors, no warnings for the new templates; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** **326** templates, **27** domains, **199** categories. Quality backlog unchanged at **72** entries.

## Completed (2026-11-29) — Batch 17

- **Eight new templates (thin categories):** Terraform pull request monthly cost diff review with Infracost (`devops-cloud/cloud-costs`); Terraform plan change review before apply with a risk table (`devops-cloud/iac-terraform`); Loki LogQL incident log query with bounded time ranges (`devops-cloud/logging`); AWS IAM least-privilege policy review with Access Analyzer validation (`devops-cloud/cloud-aws`); supervised fine-tuning dataset preparation for TRL SFTTrainer with a LoRA adapter (`ai-ops/fine-tuning`); bank CSV reconciliation into a Beancount ledger with bean-check (`finance/accounting`); container image vulnerability triage with Trivy, KEV, and EPSS (`security/vuln-management`); Zotero duplicate merge plan and Better BibTeX citation key cleanup (`research-knowledge/library-zotero`). Each has English frontmatter, a task-specific full-sentence system prompt, a numbered workflow, tool stack, definition of done, security notes, pitfalls, official sources, and two self-written examples. Agents propose changes only; humans approve applies, IAM changes, GPU spend, ledger edits, image rebuilds, and library merges.
- **MCP catalog:** Added Infracost CLI, HashiCorp Terraform MCP server, AWS MCP servers (awslabs), Trivy CLI, Beancount and bean-check CLI, zotero-mcp (community), and Hugging Face TRL; added `devops-cloud/logging` to the Grafana MCP (mcp-grafana) entry. **119 → 126** entries.
- **Sources:** `research/SOURCES.md` gained a Batch 17 heading with 45 entries (44 new unique URLs; the Grafana MCP URL was already listed). Unique HTTP sources 346 → 390.
- **Counts:** README templates 310 → 318, MCP entries 119 → 126; `mcp/README.md` 119 → 126.
- **Validator:** `python3 scripts/validate_and_index.py` and `--check` — 0 errors, no warnings for the new templates; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** **318** templates, **27** domains, **199** categories. Quality backlog unchanged at **72** entries.

## Completed (2026-11-29) — Batch 16

- **Hand rewrites (12 data-analytics and communication backlog templates):** Phone and voice agent call planning and review (`communication/phone-voice-agents`); UGC creator briefs and rights checklist (`content-marketing/ugc`); CSAT and support quality review (`customer-service/qos-csat`); BI dashboard specification and metric definitions (`data-analytics/bi-dashboards`); data cleaning with an auditable rulebook (`data-analytics/data-cleaning`); honest data visualization and chart specification (`data-analytics/data-viz`); ETL pipeline design and review (`data-analytics/etl-pipelines`); reproducible tabular model training (`data-analytics/ml-training`); exploratory data analysis with pandas (`data-analytics/spreadsheets-analysis`); ad-hoc reporting with DuckDB (`data-analytics/sql-queries`); structured scraping with Playwright (`data-analytics/web-scraping`); scraping tool routing across Firecrawl, Playwright, and the reference fetch server (`data-analytics/web-scraping`). Each now has English frontmatter with real install URLs (no star counts), a task-specific full-sentence system prompt, a numbered workflow, tool stack, definition of done, security notes, pitfalls, a sources list, and two self-written examples. Agents draft and test only; humans approve calls, recordings, publishes, sends, production writes, deployments, and scraping beyond robots.txt or the agreed budget.
- **Official facts cited only with listed sources:** ElevenLabs agent platform and MCP docs; Twilio Voice and TwiML `<Record>`; FCC robocall guidance; FTC Endorsement Guides (16 CFR Part 255 and section 255.5); Zendesk satisfaction ratings API; Metabase and Superset dashboard docs; pandas missing-data, `drop_duplicates`, `describe`, and IO docs; OpenRefine docs; matplotlib, Vega-Lite, and WCAG 2.2 contrast minimum; Airflow DAG and best-practice docs; dbt incremental models; scikit-learn cross-validation, common pitfalls, and `train_test_split`; MLflow tracking; DuckDB CSV and SQL docs plus the MotherDuck MCP server; Playwright docs and Playwright MCP; RFC 9309 robots.txt; Firecrawl MCP and the reference fetch server.
- **Sources:** `research/SOURCES.md` gained 27 URLs under a new Batch 16 heading. Unique HTTP sources 319 → 346.
- **Quality backlog:** **84 → 72** entries in `scripts/quality_backlog.txt`.
- **Validator:** `python3 scripts/validate_and_index.py` and `--check` — 0 errors, no warnings for the rewritten templates; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** unchanged at **310** templates, **27** domains, **199** categories.

## Completed (2026-11-29) — Batch 15

- **Seven new templates (thin categories):** Prompt regression eval with promptfoo (`ai-ops/evals-benchmarks`); LiteLLM proxy routing, fallback, and budget config review (`ai-ops/model-routing`); Agent Skills `SKILL.md` specification review (`ai-ops/skills-authoring`); Ollama local model fit check and smoke test (`ai-ops/local-models-ollama`); third-party MCP server pre-install security review (`security/appsec-sast`); crontab to systemd service and timer migration (`automation/cron-routines`); Home Assistant automation trace debug (`automation/smart-home`). Each has English frontmatter, a full-sentence system prompt, a numbered workflow, tool stack, definition of done, security notes, pitfalls, official sources, and two self-written examples. Agents propose configs and fixes only; humans approve installs, downloads, reloads, restarts, and credential changes.
- **MCP catalog:** Added promptfoo, LiteLLM Proxy, mcp-scan, MCP Inspector, and the Home Assistant MCP Server integration; renamed the Ollama entry to English. **114 → 119** entries.
- **Sources:** `research/SOURCES.md` gained 35 URLs (promptfoo, LiteLLM, Agent Skills, Ollama, MCP security, systemd timers, Home Assistant). Unique HTTP sources 284 → 319.
- **Counts:** README templates 303 → 310, MCP entries 114 → 119; `mcp/README.md` 114 → 119.
- **Validator:** `python3 scripts/validate_and_index.py` and `--check` — 0 errors, no warnings for the new templates; regenerated `INDEX.md` and root `catalog.json`. The 146 warnings from the existing quality backlog are unchanged.
- **Template total:** **310** templates, **27** domains, **199** categories. Quality backlog unchanged at **84** entries.

## Completed (2026-11-29) — Batch 14

- **Hand rewrites (12 content-marketing templates):** Paid ads performance and creative review; branding design routing with Figma and Canva MCP; content strategy and editorial calendar; influencer research and creator briefs; newsletter drafting and compliance; SEO audits and on-page optimization; Facebook Page posts and Meta ads drafts; Instagram Reels and carousel drafts; LinkedIn organic posts; Reddit community posts; X posts and threads; YouTube metadata and thumbnail briefs. Each now has English frontmatter with real install URLs (no star counts), a platform-specific full-sentence system prompt, a numbered workflow, tool stack, definition of done, security notes, platform pitfalls, a sources list, and two self-written examples. Agents draft only and never publish, post, send, or change budgets without explicit approval.
- **Platform facts cited only with official sources:** X 280 weighted characters and 23-character t.co URLs; LinkedIn 3,000-character posts; YouTube 100-character titles, 5,000-character descriptions, and the paid promotion checkbox; Reddit Rule 2 on authentic participation; Meta Advertising Standards, Community Standards, and Branded Content Policies; FTC Endorsement Guides (16 CFR Part 255); UK ASA ad labelling; CAN-SPAM (15 U.S.C. 7704, 16 CFR Part 316); Gmail sender guidelines and RFC 8058 one-click unsubscribe; Google Search Essentials, title link, snippet, robots.txt, and canonicalization docs; WCAG 2.2 contrast minimum.
- **Sources:** `research/SOURCES.md` gained 36 URLs; every URL in the rewritten templates checked for HTTP 200. Unique HTTP sources 248 → 284.
- **Quality backlog:** **96 → 84** entries in `scripts/quality_backlog.txt`.
- **Validator:** `python3 scripts/validate_and_index.py` and `--check` — 0 errors, no warnings for the rewritten templates; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** unchanged at **303** templates, **27** domains, **199** categories.

## Completed (2026-11-29) — Batch 13

- **Seven new templates (thin categories):** Leaked secret triage in git history with gitleaks (`security/secrets-management`); dbt data test failure triage with the dbt MCP server (`data-analytics/etl-pipelines`); Restic backup restore drill and verification report (`it-operations-support/backup-restore`); Dockerfile lint and hardening review with hadolint (`devops-cloud/docker-container`); HubSpot duplicate contact and company review with the HubSpot MCP server (`sales-crm/crm`); Jira sprint carry-over review with the Atlassian Rovo MCP server (`project-management/jira-linear`); Dependabot pull request triage and merge plan (`software-development/git-github`).
- **MCP catalog:** Added gitleaks, dbt MCP server (dbt-labs), restic, hadolint, HubSpot MCP server (remote), and Atlassian Rovo MCP server (official); reused GitHub Official MCP and the reference filesystem server. **108 → 114** entries.
- **Sources:** `research/SOURCES.md` gained 37 URLs (gitleaks, GitHub secret scanning and sensitive-data removal, OWASP Secrets Management Cheat Sheet, dbt MCP and dbt docs, restic docs, hadolint, Docker build docs, HubSpot MCP and knowledge base, Atlassian Rovo MCP and Jira docs, Dependabot docs, SemVer); every new URL checked for HTTP 200. Unique HTTP sources 211 → 248.
- **Counts:** README templates 296 → 303, MCP entries 108 → 114; `mcp/README.md` 108 → 114.
- **Validator:** `python3 scripts/validate_and_index.py` and `--check` — 0 errors, no warnings for the new templates; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** **303** templates, **27** domains, **199** categories. Quality backlog unchanged at **96**.

## Completed (2026-11-28) — Batch 12

- **Hand rewrites (12 templates):** Postfix DMARC report parsing (`security/compliance-nis2-gdpr`); authorized forensics documentation (`security/forensics`); SIEM and SOC alert triage (`security/siem-soc`); backend API MCP focus; coding MCP focus; developer database workflow; design-to-code workflow; frontend MCP focus; game development workflow; Git and GitHub workflow; technical documentation workflow; testing MCP focus. Each now has a full-sentence system prompt, numbered workflow, tool stack, definition of done, security notes, pitfalls, and two self-written examples; new URLs checked for HTTP 200.
- **Title fix:** `academic-workflow` title changed from the leftover German "Akademische Literatursuche" to "Academic Literature Search" (source frontmatter, `INDEX.md`, `catalog.json`).
- **Quality backlog:** **108 → 96** entries in `scripts/quality_backlog.txt`.
- **Validator:** `python3 scripts/validate_and_index.py` and `--check` — 0 errors; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** unchanged at **296** templates, **27** domains, **199** categories.

## Completed (2026-11-28) — Batch 11

- **Eight new templates (thin domains):** KiCad BOM, ERC, and DRC pre-fab review with kicad-cli (`hardware-embedded/cad`); ESPHome device YAML review before flashing (`hardware-embedded/arduino-esp32`); NDA and terms-of-service change diff with lawyer boundary (`legal-admin/contracts`); rental application document checklist with fair-housing wording notes (`real-estate/property-search`); weekly sleep and workout review from wearable exports, explicitly not medical advice (`health-fitness/health-data-organization`); job description bias and clarity review citing EEOC and Gender Decoder (`hr-recruiting/job-postings`); flight disruption rebooking and EU passenger-rights checklist (`travel-events/flights-hotels`); personal subscription audit from statements and receipts (`personal-lifestyle/household`).
- **MCP catalog:** Added kicad-mcp (lamaalrajih) for `hardware-embedded/cad` (requires KiCad 9.0+, DRC through the KiCad CLI); reused Gmail MCP, google_workspace_mcp, homeassistant-mcp, strava MCP, MarkItDown, and the reference filesystem, fetch, and time servers.
- **Sources:** `research/SOURCES.md` gained 24 URLs (KiCad 9.0 docs, ESPHome CLI/YAML/security/API/OTA, pandoc, git diff, Python difflib/csv/xml.etree, Your Europe air passenger rights, Apple Health export, EEOC prohibited practices, DOJ Fair Housing Act, HUD FHEO, Gender Decoder, kicad-mcp, MCP reference servers); every new URL checked for HTTP 200.
- **Counts:** README templates 288 → 296, MCP entries 107 → 108; `mcp/README.md` 107 → 108; unique HTTP sources 187 → 211.
- **Validator:** `python3 scripts/validate_and_index.py` — 0 errors, no warnings for the new templates; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** **296** templates, **27** domains, **199** categories.

## Completed (2026-11-26) — Cleanup batch

- **English-only repair:** Restored official source URLs (verified with HTTP 200) and remapped 12 dead `mcp/catalog.json` category references. Rewrote 17 MT-garbled templates from pre-migration German sources. Translated residual German and Denglisch in templates, category/domain pages, frontmatter, checklists, and system prompts. System prompts now respond in the user's language (default English). Normalized leftover German slug mentions in prose (folders were already English). No website folder-slug redirects required (`buberlo/agent-templates-web` has no hardcoded German slugs).
- **Headings and quality backlog:** All templates now use the exact `## Definition of done` heading. Quality backlog **115 → 108** after rewritten templates passed existing quality gates.
- **Validator:** Hardened `scripts/validate_and_index.py` — German markers (including heading markers; no `\bdie\b`), German date/thousand-separator checks, repetition/token-loop detection, allowlist-free URL hygiene (known-bad typo patterns and suspicious TLDs), exact required headings, Expected-result extraction beyond `text`/`bash` fences, MCP category referential integrity, published count checks, and `--check` mode. `python3 scripts/validate_and_index.py` — 0 errors; regenerated `INDEX.md` and root `catalog.json`.
- **Repo hygiene:** Removed 27 leftover translation/migration scripts under `scripts/` (kept `validate_and_index.py` and `quality_backlog.txt`). Added `adapters/codex.md`. Corrected count drift: README templates **279 → 288**, MCP entries **105 → 107**; `mcp/README.md` **94 → 107**; `mcp/catalog.json` count **107**; `research/SOURCES.md` unique HTTP sources **187**, with English number/date formats.
- **Template total:** **288** templates, **27** domains, **199** categories.

## Completed (2026-11-26) — Batch 10

- **Hand rewrites (12 templates):** Browser automation MCP routing and Playwright workflow; cron and systemd scheduling; desktop GUI automation; MQTT and IoT; mobile MCP focus and device workflow; n8n/Make/Zapier integration design; RPA solution design; Home Assistant smart home; iMessage and SMS on macOS; meeting transcription MCP stack selection.
- **Sources:** `research/SOURCES.md` — added citations for Playwright docs, crontab/systemd timers, Home Assistant, Mosquitto, OpenRPA, UiPath, Make, Zapier, n8n API, ffmpeg, and Google Workspace CLI where referenced in templates.
- **MCP catalog:** No new servers; existing Playwright MCP, Mobile MCP, Mobilerun, homeassistant-mcp, fireflies MCP, and n8n entries reused with official URLs in template bodies.
- **Quality backlog:** **127 → 115** entries in `scripts/quality_backlog.txt` (12 removed after passing all quality gates).
- **Validator:** `python3 scripts/validate_and_index.py` — 0 errors; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** unchanged count at **288** (rewrites only, no new template files).

## Completed (2026-11-26) — Batch 9

- **Nine new templates (agent platforms and thin ops):** Cursor shell/MCP hook gates and subagent governance; Claude Code PreToolUse permission hooks; Codex nested `AGENTS.md` overrides; Hermes optional MCP sprint onboarding; OpenClaw ClawHub verify-and-install; Grok Bot scheduled X research brief (read-only); personal monthly budget variance review (`finance/budget`); parent-child agent handoff contract (`ai-ops/agent-orchestration`).
- **Assets:** Example data SVGs under `domains/agent-platforms/cursor/assets/` and `domains/agent-platforms/openclaw/assets/`.
- **MCP catalog:** Added Pattern entries for Cursor Agent hooks, Claude Code hooks, and Codex AGENTS.md discovery; tightened `OpenClaw MCP serve / ACP` risk notes and category mapping.
- **Sources:** `research/SOURCES.md` — https://cursor.com/docs/agent/hooks, https://code.claude.com/docs/en/hooks, https://learn.chatgpt.com/docs/agent-configuration/agents-md.
- **Validator:** `python3 scripts/validate_and_index.py` — 0 errors; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** **288** after regeneration.

## Completed (2026-11-25) — Batch 8

- **Eight new templates (thin domains):** Personal Gmail daily digest (`personal-lifestyle/household`); meeting transcript to Notion actions (`project-management/planning`); ElevenLabs voice FAQ with human escalation (`customer-service/live-chat-bots`); pantry weekly meal plan with USDA FDC API (`health-fitness/nutrition`); rubric assignment feedback drafter (`education/tutoring`); Jupyter reproducibility audit with papermill (`science-engineering/data-experiments`); landlord maintenance triage and quote compare (`real-estate/hoa-management`); n8n workflow builder and reviewer via instance MCP (`automation/n8n-make-zapier`).
- **Assets:** Example data (self-written) SVG diagrams under `domains/personal-lifestyle/household/assets/` and `domains/customer-service/live-chat-bots/assets/`.
- **MCP catalog:** Added Gmail MCP (Google Workspace remote), ElevenLabs ElevenAgents, n8n Instance MCP, papermill CLI, and USDA FoodData Central API; extended Notion MCP (hosted) to `project-management/planning`.
- **Sources:** New URLs in `research/SOURCES.md` (Google Gmail MCP, Notion workflow via mcp.notion.com already listed, ElevenLabs ElevenAgents and transfer_to_number, USDA FDC API, papermill, n8n instance MCP connect guide, Twilio ElevenLabs handoff blueprint, markitdown, nbconvert).
- **Validator:** `python3 scripts/validate_and_index.py` — 0 errors; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** **279** after regeneration.

## Completed (2026-11-25) — Batch 7

- **Hand rewrites (13 templates):** Full **ai-ops** backlog cluster (evals-benchmarks, fine-tuning, local-models-ollama, mcp-server-build, model-routing, prompt-engineering, skills-authoring) plus six **devops-cloud** templates (incident-response workflow and MCP focus, monitoring-observability MCP focus, platform-deploy, cloud-aws, kubernetes MCP focus) with English prose, numbered workflows, approval gates, and **Example data (self-written)** blocks citing official tool docs.
- **Sources:** Added Ollama, OpenAI fine-tuning, LiteLLM, Vercel AI Gateway, promtool, AWS CLI install, and MCP Python SDK URLs to `research/SOURCES.md` where cited in templates; Grok Bot Wiki cited only as an unofficial community guide where noted.
- **Quality backlog:** **140 → 127** entries in `scripts/quality_backlog.txt` (13 removed after passing all quality gates with no warnings).
- **Validator:** `python3 scripts/validate_and_index.py` — 0 errors; regenerated `INDEX.md` and root `catalog.json`.

## Completed (2026-11-25) — Batch 6

- **Eight new templates (MCP dev and ops):** Playwright MCP E2E authoring and flaky-test triage; Sentry MCP production error triage to fix PR plan (with example SVG flow); Stripe read-only refund and dispute investigation; Supabase MCP schema migration review with rollback plan; Figma remote MCP design-to-component implementation; Cloudflare MCP DNS and Workers change review; Grafana MCP alert investigation and incident timeline (with example SVG timeline); Linear hosted MCP backlog grooming and sprint prep.
- **Assets:** Example data (self-written) SVG diagrams under `domains/devops-cloud/incident-response/assets/` and `domains/devops-cloud/monitoring-observability/assets/`.
- **MCP catalog:** Added official entries for Supabase MCP Server, Grafana MCP (mcp-grafana), Cloudflare API MCP Server, Figma MCP server (remote), and Linear MCP (hosted) in `mcp/catalog.json`. New source URLs in `research/SOURCES.md` (Sentry CLI MCP, Supabase, Cloudflare, Grafana, Figma, Linear hosted endpoints).
- **Validator:** `python3 scripts/validate_and_index.py` — 0 errors; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** **271** after regeneration.

## Completed (2026-11-24) — Batch 5

- **Eight new templates (thin domains):** Game mod packaging and LOOT-style compatibility report; dedicated server admin via RCON/CLI with restart approval gates; wearable export training plan builder (Strava API, FIT/GPX, not-medical-advice); multi-city trip itinerary and booking checklist (no payments); event run-of-show and attendee comms drafters; course material to Anki TSV and quiz with source-grounded cards; weekly status report from GitHub / Linear / Jira (read-only); arXiv and Semantic Scholar literature search pipeline with required citations.
- **Sources and MCP:** Added CLI/API citations to `research/SOURCES.md` (LOOT, Vortex, MO2, mcrcon, rcon-cli, Strava API, fitparse, gpxpy, arXiv API, Semantic Scholar API, Anki import docs, Minecraft RCON wiki). Extended `GitHub Official MCP` category mapping to `project-management/reporting` in `mcp/catalog.json` (no new MCP servers; Nexus/LOOT and paper APIs use CLI/API).
- **Validator:** `python3 scripts/validate_and_index.py` — 0 errors; regenerated `INDEX.md` and root `catalog.json`.
- **Template total:** **263** after regeneration.

## Completed (2026-11-24) — Batch 4

- **Hand rewrites (12 templates):** Nine `agent-platforms` templates (Claude Code MCP focus and workflow, Codex, Cursor, generic MCP focus and workflow, Hermes, OpenClaw MCP focus and workflow) plus three `ai-ops` templates (agent orchestration, context-token management MCP focus and workflow) with platform-specific system prompts, numbered workflows, security gates, and **Example data (self-written)** blocks citing official docs.
- **GDPR source fix:** `gdpr-dsar-intake-response-v1.md` now cites EUR-Lex for the official GDPR text; gdpr.eu retained as a labeled secondary explainer.
- **Quality backlog:** **152 → 140** entries in `scripts/quality_backlog.txt` (12 removed after passing all quality gates with no warnings).
- **Catalogs:** Regenerated root `catalog.json` and `INDEX.md` via the validator.

## Completed (2026-11-24) — Batch 3

- **Eight new templates (thin domains):** Support ticket triage and reply drafting (Zendesk MCP, drafts only); Help Center KB gap analysis from resolved tickets; HR interview scheduling coordinator (Google Workspace MCP, human sends invites); new-hire onboarding checklist and provisioning tracker; contract review summary with lawyer boundary; GDPR DSAR intake and response workflow; property listing description with comps research (fair-housing-safe wording); firmware build / flash / serial debug loop (PlatformIO, ESP-IDF, optional platformio.mcp).
- **New category:** `hr-recruiting/interview-scheduling` with `_category.md`.
- **MCP catalog:** English cleanup for remaining German labels in `mcp/catalog.json`; added zendesk-mcp-server (reminia), google_workspace_mcp, and platformio.mcp entries with official URLs (94 servers total).
- **Validator:** `scripts/validate_and_index.py` applies the German language gate to string fields in `mcp/catalog.json`.
- **Template total:** **255** after regeneration (`INDEX.md`, root `catalog.json`).

## Completed (2026-11-24)

- **Template quality pass (batch 2):** Hand-rewrote 15 templates (IT ops Google Workspace, Ansible patching, Entra/AD, backup, MDM; content-marketing branding/copy/social; software backend/frontend/mobile/code review; vuln management; household) with concrete system prompts, numbered workflows, actionable pitfalls, and **Example data (self-written)** blocks with explicit Input and Expected result.
- **Validator hardening:** `scripts/validate_and_index.py` enforces minimum system-prompt length, sentence-like lines, keyword-salad heuristics, minimum expected-output length in Basic examples, the `(Example data (self-written))` example heading, and a cap on identical non-trivial system-prompt lines shared across templates (max 10).
- **Quality backlog:** Removed mechanical bootstrap padding from batch 2. **152** templates are listed in `scripts/quality_backlog.txt` and emit **warnings** (not hard errors) until rewritten. Future quality batches must improve backlog entries by hand—no scripted padding or shared guardrail paragraphs.
- **Catalogs:** Regenerated root `catalog.json` and `INDEX.md` via the validator (deterministic ordering).

## Completed (2026-11-23)

- **English migration (full repo):** Domain and category slugs, all template bodies and frontmatter, `_domain.md` / `_category.md` files, and root docs (`README.md`, `CONTRIBUTING.md`, `TEMPLATE.md`, adapter guides) are in English with the standard section headings (Purpose, When to use, Tool stack, System prompt, Workflow, Definition of done, Security, Pitfalls, Basic examples).
- **Validator:** `scripts/validate_and_index.py` enforces English (strict language gate), required sections, schema, and deterministic `catalog.json` / `INDEX.md` generation.
- **Catalogs:** Root `catalog.json`, `INDEX.md`, and `mcp/catalog.json` paths/descriptions aligned to English domain slugs.
- **CI:** `validate-templates.yml` passes locally with regenerated artifacts.

## Hygiene

- Fixed invalid YAML frontmatter in four templates (strict `yaml.safe_load` / js-yaml compatible quoting).
- Validator now parses all `domains/` and `adapters/` frontmatter with PyYAML `safe_load` (mapping required); CI installs `pyyaml`.
- Replaced example-only German domains (`firma.de`, etc.) with `example.com` where found.
- No API keys, private keys, or live tokens found in tracked content.

## Backlog (next)

1. **Hand rewrites for `scripts/quality_backlog.txt`:** Work through the remaining 48 backlog templates in small batches; shrink the backlog as each template passes all quality gates without mechanical padding.
2. **Example richness:** Expand short expected-output blocks with domain-specific outcomes while rewriting backlog templates.
3. **Optional:** Add validator coverage for broken workflow placeholder lines (corrupted migration fragments) when found in future audits.