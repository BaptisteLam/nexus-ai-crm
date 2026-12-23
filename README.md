# Nexus CRM

**Décrivez votre activité, l'IA construit votre CRM.**

[![Espace de travail de Nexus CRM](docs/screenshot.png)](https://nexus-three-blond.vercel.app)

**[Voir le site en ligne](https://nexus-three-blond.vercel.app)**

Au lieu d'adapter son activité à un CRM figé, on explique son besoin en langage naturel et Nexus crée les modules correspondants.

## Le principe

Le CRM n'est pas codé en dur : il est décrit par un schéma.

| Élément | Rôle |
| --- | --- |
| `modules` | Contacts, affaires, tâches, factures… |
| `fields` | Les champs de chaque module |
| `records` | Les données, stockées en JSONB |
| `views` | Tableau, kanban, calendrier ou liste |
| `pipelines` | Les étapes propres à chaque module |

L'architecture complète est décrite dans [docs/architecture.md](docs/architecture.md).

## Stack

Next.js · TypeScript · Tailwind CSS · shadcn/ui · Supabase · Claude API · TanStack Query · Framer Motion

## Lancer en local

```bash
git clone https://github.com/BaptisteLam/nexus-ai-crm.git
cd nexus-ai-crm
npm install
npm run dev
```
