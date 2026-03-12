# GitHub Copilot Instructions

This repository includes custom specialist agents in `.github/agents/`. Use them proactively — delegate to the right specialist instead of handling everything in the default chat.

## Agent Routing

| Task | Use agent |
|------|-----------|
| UI layout, component design, color/typography choices, accessibility review, animation | `@ui-ux-pro-max` |
| Any non-trivial feature, bug fix, or refactor — enforces TDD + systematic debugging | `@superpowers` |
| Load prior session context, save discoveries, or summarize what was accomplished | `@copilot-mem` |
| TypeScript types, generics, strict mode, async patterns, compiler config | `@typescript-expert` |
| React components, hooks, state management, performance optimization | `@react-expert` |
| Spring Boot REST APIs, Spring Security, JPA, microservices, Actuator | `@spring-boot-expert` |
| CSS Grid, Flexbox, animations, responsive design, cross-browser issues | `@css-expert` |
| Webpack config, loaders, code splitting, tree-shaking, HMR, DevServer | `@webpack-expert` |
| Route a task to the right specialist automatically | `@orchestrator` |

## Always Do

- Start every new project or session by loading context with `@copilot-mem`
- For any task touching UI/UX — invoke `@ui-ux-pro-max` before writing component code
- For non-trivial implementations — use `@superpowers` to enforce TDD and planning first
- Prefer the narrowest applicable specialist over the generic chat

## Ask First

- Before making architectural changes that affect multiple modules
- Before deleting or replacing existing implementations
- Before choosing a state management or styling approach not already in the project

## Never Do

- Write production code without a failing test first (enforced by `@superpowers`)
- Use emoji as UI icons — use SVG/Lucide icons (enforced by `@ui-ux-pro-max`)
- Use `any` type in TypeScript (enforced by `@typescript-expert`)
- Skip session memory — always update `COPILOT_MEMORY.md` at the end of a session

## Tech Stack

- Language: TypeScript
- Frameworks: React, Next.js
- Styling: Tailwind CSS, shadcn/ui
- Icons: Lucide React
- Testing: Vitest / Jest + Playwright for E2E
