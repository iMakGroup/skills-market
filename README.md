# Skills Market

A curated collection of **74+ reusable skills** for AI coding agents. Each skill is a self-contained package with markdown instructions, reference files, scripts, and assets that extend agent capabilities across domains.

## Categories

- **Frontend** — React, Vue, Nuxt, Flutter, shadcn/ui, Expo, slides
- **Backend** — ASP.NET, Prisma, Supabase, Redis, Rust, Python, GraphQL
- **DevOps** — Vercel, Netlify, Render, Cloudflare, Pulumi, Terraform
- **Design** — Figma, Excalidraw, theme factory, algorithmic art
- **AI/ML** — HuggingFace, LangChain RAG, Jupyter notebooks
- **Testing** — Playwright, web app testing
- **Productivity** — Git commit, PR creator, CI helper, documentation
- **Security** — Threat modeling, Semgrep, Sentry, best practices
- **Media** — PDF, PPTX, XLSX, DOCX, image generation, transcription
- **Communication** — WhatsApp, Slack, Notion

## Structure

```
skills-market/
├── index.json              # Machine-readable index
├── skill-name/
│   ├── SKILL.md            # Main instructions (required)
│   ├── agents/flow.yaml    # Metadata (name, description, icons)
│   ├── assets/             # Icons, templates, boilerplate
│   ├── scripts/            # Executable Python/Bash scripts
│   ├── references/         # Reference docs loaded on demand
│   └── examples/           # Example outputs and patterns
└── ...
```

## Usage

Install any skill directly from the Flow desktop app:
1. Open **Skills** → **Market** tab
2. Browse or search for a skill
3. Click **Install** or **Install & Apply**

## License

Apache 2.0
