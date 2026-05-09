# Project Setup Guide

## Step 1 — On creation
Every new VPI project starts from this template.
```bash
gh repo create rrknight68/[name] --template rrknight68/vpi-project-template --clone
```

## Step 2 — First CC session
Give CC this prompt:

```
Do not pause and ask me to type 1 or 2 to continue.
Execute all steps autonomously and report back when complete.

New project: [PROJECT NAME]
Read ~/claude-skills/sage/memory/tech/stack.md for context.
Read ~/claude-skills/sage/memory/tech/memory-systems.md for memory system rules.

1. CLAUDE.md already exists — verify it is present
2. Add this project to rk-dashboard project directory tile
3. Save project details to Sage under deals/[name].md:
   - Repo: rrknight68/[name]
   - Purpose: [what it does]
   - Stack: [tech stack]
   - Supabase project: [ID when created]
   - Live URL: [when deployed]
   - Status: In development
4. [Then your actual build instructions]
```

## Step 3 — Environment variables
Add to Vercel project settings (never commit to repo):
- NEXT_PUBLIC_SUPABASE_URL
- NEXT_PUBLIC_SUPABASE_ANON_KEY
- SUPABASE_SERVICE_ROLE_KEY
- ANTHROPIC_API_KEY (if using Claude API)

## Step 4 — Register in rk-dashboard
Add a project tile at:
`~/Projects/rk-dashboard/index.html` (or equivalent directory page)
