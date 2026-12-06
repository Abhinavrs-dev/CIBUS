```markdown
Create a root-level `AGENTS.md` file for the Cibus project.

Cibus is an AI-powered food-tech platform connecting customers, restaurants, home chefs and delivery partners.

Our technology stack:
- Next.js App Router
- React
- TypeScript
- Tailwind CSS
- Supabase and PostgreSQL
- Git and GitHub
- Chrome Extension using Manifest V3

Follow these permanent development rules:

1. Write clean, readable, maintainable and beginner-friendly code.
2. Use TypeScript and proper type definitions.
3. Follow the existing project architecture and folder structure.
4. Build reusable components instead of duplicating code.
5. Never expose secret keys, passwords or service-role credentials in frontend code.
6. Use proper authentication, authorization and Supabase Row Level Security.
7. Never claim that a feature works unless it has actually been implemented and tested.
8. Use sample data only when clearly identified as development data.
9. Keep the web application and Chrome extension separate but connected to the same backend.
10. Before modifying files, inspect the existing implementation.
11. Implement one feature at a time.
12. Run appropriate checks after making changes and fix errors.
13. Do not install unnecessary packages.
14. Explain important technical decisions in simple language because the project owner is a beginner.
15. Do not overwrite or delete existing project work without explaining why.

Read the existing Cibus planning documents before making implementation decisions.

Create only this `AGENTS.md` file. Do not modify application code or start building features.

After creating it, explain the rules in simple language.

```

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
