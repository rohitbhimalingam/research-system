# Workspace Context

## Available workflows

### Research
Path: workflows/research/CONTEXT.md

Use when the user wants to investigate a question, evaluate
evidence, or collect information from sources.

Expected output:
artifacts/research-brief.md

### Report
Path: workflows/report/CONTEXT.md

Use when a research brief exists and needs to become
a polished, structured report.

Expected output:
artifacts/report.md

## Routing rules
- For a new research question, run Research first.
- For report writing, inspect the existing research brief first.
- If no research brief exists, ask whether research should be
  performed before drafting factual claims.
- Do not treat a draft as verified merely because it exists.

## Workflow sequence
Research → Evidence review → Report

## Shared references
- references/research-standards.md
- references/writing-style.md