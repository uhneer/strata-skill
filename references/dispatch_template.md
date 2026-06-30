# STRATA Dispatch Template

This is the EXACT template the Coordinator uses when calling `delegate_task` for Research lane. Copy this structure verbatim. Fill in the bracketed fields.

## Minimal Dispatch (2 agents: Researcher + Analyst)

```
delegate_task(tasks=[
  {
    goal: "[ONE SENTENCE: what the Researcher should find out]",
    context: "[Copy the ENTIRE content of references/researcher.md here. Then append:]\n\nTASK GOAL: [one sentence]\nSCOPE: [exact files/dirs or research topics]\nOUTPUT FILE: E:\\Logseq\\[Month YYYY]\\[Month Dayth]\\[Run Topic]\\Secondary\\agent_1_researcher_[topic].md\nOUTPUT SCHEMA: Follow the schema in your role prompt exactly.",
    toolsets: ["terminal", "file", "web"]
  },
  {
    goal: "[ONE SENTENCE: what the Subject Analyst should map]",
    context: "[Copy the ENTIRE content of references/analyst.md here. Then append:]\n\nTASK GOAL: [one sentence]\nSCOPE: [exact files/dirs to read]\nOUTPUT FILE: E:\\Logseq\\[Month YYYY]\\[Month Dayth]\\[Run Topic]\\Secondary\\agent_2_analyst_[topic].md\nOUTPUT SCHEMA: Follow the 7-layer subject map schema in your role prompt exactly.",
    toolsets: ["terminal", "file"]
  }
])
```

## Full Pipeline Dispatch (4 agents: Researcher + Analyst → Implementer → Verifier)

**Phase 1 — Fan out Researcher + Analyst in parallel:**
Same as Minimal Dispatch above. Wait for both to return.

**Phase 2 — Implementer (sequential):**
```
delegate_task(
  goal: "[ONE SENTENCE: what to implement/build/write]",
  context: "[Copy the ENTIRE content of references/implementer.md here. Then append:]\n\nTASK GOAL: [one sentence]\nRESEARCHER BRIEF: read file at E:\\Logseq\\...\\Secondary\\agent_1_researcher_*.md\nANALYST MAP: read file at E:\\Logseq\\...\\Secondary\\agent_2_analyst_*.md\nSCOPE: [exact files/dirs to modify or create]\nOUTPUT FILE: E:\\Logseq\\...\\Secondary\\agent_3_implementer_[topic].md",
  toolsets: ["terminal", "file"]
)
```

**Phase 3 — Verifier (sequential):**
```
delegate_task(
  goal: "[ONE SENTENCE: verify the implementation against the spec]",
  context: "[Copy the ENTIRE content of references/verifier.md here. Then append:]\n\nTASK GOAL: [one sentence]\nRESEARCHER OUTPUT: E:\\Logseq\\...\\Secondary\\agent_1_researcher_*.md\nANALYST OUTPUT: E:\\Logseq\\...\\Secondary\\agent_2_analyst_*.md\nIMPLEMENTER OUTPUT: E:\\Logseq\\...\\Secondary\\agent_3_implementer_*.md\nOUTPUT FILE: E:\\Logseq\\...\\Secondary\\agent_4_verifier_[topic].md",
  toolsets: ["terminal", "file"]
)
```

## Model Assignment

Subagents inherit the parent session's model. The user controls model selection from the Hermes UI — select GLM 5.2 for heavy reasoning tasks, DeepSeek V4 Pro Max for volume work. No per-agent model override needed.

## Scaling Rules (Multiple Agents Per Role)

When the Coordinator determines more workers are needed:

- **Multiple Researchers**: Each gets a DIFFERENT research angle. E.g., Researcher 1: "scraping tools comparison", Researcher 2: "proxy pricing", Researcher 3: "anti-bot reliability." Dispatch ALL simultaneously.
- **Multiple Analysts**: Each gets a DIFFERENT surface of the codebase. E.g., Analyst 1: src/components/admin/, Analyst 2: src/pages/, Analyst 3: supabase/ edge functions. Dispatch ALL simultaneously.
- **Multiple Implementers**: Each gets a DIFFERENT file or module. Only after Analyst maps are complete. Dispatch ALL simultaneously if workstreams are independent.
- **One Verifier**: Always one. Multiple Verifiers on the same output = redundant. ONE adversarial pass is sufficient.

Fan-out limit: max 3 concurrent subagents per `delegate_task` call (Hermes default). For 9 Researchers, batch them: 3 calls of 3 each.
