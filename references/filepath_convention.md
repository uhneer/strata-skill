# STRATA Filepath Convention

Every subagent output goes into a dated run folder. The Coordinator owns the run folder: names the topic, creates the structure, and tells each worker the exact path.

## Tree

```
<working_directory>/
└── <Month YYYY>/
    └── <Month Dayth>/
        └── <Run Topic>/
            ├── Primary/          ← Final deliverable(s) only
            ├── Secondary/        ← Subagent output files
            └── Search-Scrape Runs/ ← Raw dumps, scrapes, JSON
```

## Rules

1. **Coordinator names the run topic** at the start. E.g., "User Workflow Traces Architecture", "nuco v2 Architecture", "International Moving Out Research". Every file for that run goes under this folder.
2. **Primary/** — ONLY the final synthesized document(s). One run = one Primary deliverable (or one main + appendices). The Aggregator (Coordinator) writes here after all subagents return.
3. **Secondary/** — Subagent output files. Naming: `agent_N_role_topic.md`. E.g., `agent_1_researcher_gmb_scraping.md`, `agent_3_analyst_admin_components.md`. Each worker writes exactly one file here.
4. **Search-Scrape Runs/** — Every raw dump, searxng result JSON, scrapling HTML, fetched page text, one-shot parse script. Anything search-adjacent or throwaway. NOT Secondary.
5. **Workers receive the EXACT path** from the Coordinator. They do not create their own folder structure. They write to the path they're given.
6. **Register each file** — after writing, workers say "wrote to <exact path>" in their return summary. Coordinator verifies files exist before synthesizing.
