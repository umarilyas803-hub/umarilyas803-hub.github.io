# Portfolio Redesign & Aegis Enterprise Roadmap

## Confirmed direction
- Design: Hybrid — premium 3D moments with a clean, readable, professional interface.
- Flagship project: Aegis Enterprise — an agentic workflow and operations platform.
- Budget: Free-first; no paid hosting or API dependency for initial milestones.
- Preserve the current static GitHub Pages site and its working project pages. Work in this separate branch; do not replace production until checks pass.

## Product positioning
Umar Ilyas — Software Developer | AI Automation & Agentic Systems

Position the portfolio around engineering evidence: working interfaces, documented architecture, tested APIs, realistic workflows, honest project status, and clear case studies. Do not present prototypes as deployed client systems or invent client metrics.

## Visual design specification

### Art direction
- Hybrid editorial + technical aesthetic.
- Canvas: deep navy/charcoal (#0B1020); raised surfaces (#121A2B); primary text (#F4F7FB); secondary text (#A6B1C2).
- Accent: electric violet (#8B7CFF) with restrained aqua (#5EEAD4); gradients only for key interactions.
- Typography: Manrope or Geist for display/UI; Inter for body; JetBrains Mono for technical labels.
- Layout: 12-column desktop grid, max content width 1200px, generous whitespace, consistent 8px spacing scale.
- Corners: 12–20px cards; subtle borders and layered shadows, not excessive glassmorphism.

### Motion and 3D
- Start with CSS transforms and lightweight SVG/CSS visuals.
- Reserve Three.js / React Three Fiber for one lazy-loaded hero scene or one project visual, only after the static layout is fast and stable.
- Respect prefers-reduced-motion and provide a pause/disable control.
- No autoplay video, heavy particle fields, cursor hijacking, or animation that blocks navigation.
- Mobile uses a static or low-motion fallback.

### Homepage sections
1. Header: wordmark, Work, Engineering, About, Services, Contact; accessible mobile menu.
2. Hero: concise positioning, primary project CTA, contact CTA, lightweight technical 3D visual.
3. Proof strip: actual skills, current focus, and project status; no fabricated client logos or outcome metrics.
4. Featured engineering: Aegis first, then Clinic Desk, PanelPilot, Restaurant POS, StayWise as implementation status supports.
5. Aegis deep dive: problem, architecture, workflow, live demo, tests, repository.
6. Engineering process: requirements → architecture → implementation → testing → deployment.
7. About: CS background, practical domain experience, tools and learning focus.
8. Services: scoped web applications, dashboards, workflow automation; explicit deliverables.
9. Contact: working email/LinkedIn/GitHub links and a validated contact method.
10. Footer: sitemap, copyright, social profiles.

### Project card contract
Each card shows: project name, problem solved, intended user, implemented capabilities, honest status (Prototype / Functional Demo / Backend Connected / Deployed), stack, Demo link, Source link. Hide unavailable links. Label fictional/sample data.

## Aegis Enterprise — product scope

### Initial product definition
A local-first, API-backed agentic workflow system that accepts a user task, plans approved tools, requests human approval for sensitive actions, records execution events, and returns a traceable result. Initial release must be deterministic and testable without paid LLM APIs.

### Initial vertical slice
1. GET /health returns service status and version.
2. POST /api/v1/tasks validates and creates a task (in-memory first if database setup is deferred).
3. A rule-based planner produces a structured plan; no autonomous external actions.
4. Tool registry exposes safe demo tools (calculator, mock CRM lookup, text-processing stub).
5. Approval gate blocks any tool marked requires_approval.
6. Execution trace records task ID, plan, tool calls, status, timestamps, and errors.
7. Tests cover health, validation, tool permissions, approval, and failures.
8. Frontend dashboard displays tasks, plan steps, approvals, and event logs.

### Architecture
- API: FastAPI routers and request/response schemas.
- Core: settings, logging, error handling, security boundaries.
- Services: task lifecycle, planning, approvals, execution orchestration.
- Agents: planner and executor interfaces; provider adapters optional.
- Tools: allowlisted tools with typed inputs/outputs and permission metadata.
- Models: persistence models after the first API slice is verified.
- Tests: pytest unit and API tests.
- UI: separate frontend later; verify backend independently first.

### Proposed repository structure
    aegis-enterprise/
      app/
        main.py
        core/
        api/v1/
        agents/
        services/
        tools/
        models/
        schemas/
      tests/
      .env.example
      .gitignore
      requirements.txt
      README.md

### Engineering rules
- Never execute arbitrary shell commands, code, SQL, or unrestricted URLs from an agent.
- Use an explicit tool allowlist and typed schemas.
- Require human approval for external writes, messages, payments, deletion, or sensitive data access.
- Keep secrets in environment variables; commit only .env.example.
- Use fictional demo data; never place patient, credentialing, or personal records in the public demo.
- Log decisions and tool outcomes without logging secrets.
- Do not claim production autonomy until integrations and tests prove it.

## Delivery roadmap and acceptance gates

### Phase 0 — Baseline and safety
- Preserve main; work on portfolio/hybrid-3d-aegis.
- Run existing HTML/site/feedback checks.
- Confirm local Node, Python, and available disk space.
- Acceptance: baseline checks recorded; no production files overwritten.

### Phase 1 — Aegis backend foundation
- Confirm Python 3.14.7 and create .venv on E:.
- Install minimal dependencies for the first API slice.
- Implement entrypoint, settings, health endpoint, typed schemas, and pytest.
- Acceptance: local server starts; /health returns 200; tests pass.

### Phase 2 — Agent workflow vertical slice
- Implement task lifecycle, rule-based planner, safe tool registry, approval gate, and execution trace.
- Acceptance: a demo task completes; an approval-required action cannot run before approval; outcomes are tested.

### Phase 3 — Aegis dashboard
- Build responsive overview, task queue, plan detail, approval inbox, and execution logs.
- Acceptance: dashboard consumes real local API responses; loading/error/empty states work.

### Phase 4 — Portfolio design system and homepage
- Create tokens/components and redesign the homepage in this branch only.
- Add accessible motion and responsive fallbacks.
- Acceptance: keyboard navigation, reduced-motion, mobile layout, and existing project links work.

### Phase 5 — Case study and integration
- Add Aegis architecture diagram, screenshots, demo instructions, tests, and source link.
- Display exact implementation status and limitations.
- Acceptance: visitors can understand and operate the demo without being misled.

### Phase 6 — Quality and deployment
- Run HTML checks, API tests, accessibility checks, Lighthouse, link checks, and responsive testing.
- Keep the portfolio static on GitHub Pages; host the API separately only after a suitable free service is verified.
- Acceptance: reproducible build, no exposed secrets, accurate links and status labels.

## Current checkpoint
- [x] Hybrid design, Aegis first, free-first confirmed.
- [x] Audited public repository: static HTML/CSS/JS portfolio with existing demos and CI checks.
- [x] Created isolated branch: portfolio/hybrid-3d-aegis.
- [ ] Run baseline checks locally.
- [ ] Verify E: drive free space and Aegis virtual environment.
- [ ] Implement the first Aegis API endpoint.
