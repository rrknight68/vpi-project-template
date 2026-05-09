# [Project Name]

> VPI project initialized from vpi-project-template

## Setup checklist (complete before first build)

- [ ] Rename this README with the project name
- [ ] Read Sage stack: `read Sage tech/stack`
- [ ] Add project to rk-dashboard directory
- [ ] Save project details to Sage: `save to Sage deals/[name].md`
- [ ] Add Vercel project and set environment variables
- [ ] Add Supabase project ID to Sage stack.md

## Stack

- Runtime: Node.js / Next.js or Vite React
- Database: Supabase
- Deploy: Vercel (GitHub → auto-deploy on push to main)
- Memory: Sage at ~/claude-skills/sage/memory/
- Directory: rk-dashboard-zeta.vercel.app

## Key commands

```bash
# Start dev server
npm run dev

# Build
npm run build

# Deploy (auto via GitHub push)
git push origin main
```

## Sage

This project's context lives at:
`~/claude-skills/sage/memory/deals/[project-name].md`

To read: give CC "read Sage [project-name]"
To write: give CC "save to Sage: [content]"
