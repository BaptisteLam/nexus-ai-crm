# Nexus CRM

**Describe your business, and AI builds your CRM.**

[![Nexus CRM workspace](docs/screenshot.png)](https://nexus-three-blond.vercel.app)

**[View the live site](https://nexus-three-blond.vercel.app)**

Instead of adapting your business to a rigid CRM, you explain what you need in natural language and Nexus creates the matching modules.

> **Status: prototype.** The AI engine is currently simulated with keyword detection, and data is not persisted. The Claude API and Supabase integrations are planned.

## How it works

The CRM is not hardcoded: it is described by a schema.

| Element | Purpose |
| --- | --- |
| `modules` | Contacts, deals, tasks, invoices… |
| `fields` | The fields of each module |
| `records` | The data of each module |
| `views` | Table, kanban, calendar or list |
| `pipelines` | The stages of each module |

The target architecture is described in [docs/architecture.md](docs/architecture.md).

## Stack

Next.js · TypeScript · Tailwind CSS · shadcn/ui · Zustand · Framer Motion

## Run locally

```bash
git clone https://github.com/BaptisteLam/nexus-ai-crm.git
cd nexus-ai-crm
npm install
npm run dev
```
