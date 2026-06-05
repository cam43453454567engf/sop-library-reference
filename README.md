# SOP Library - reference extract

This repo is the **SOP Library section** of a larger internal operations
dashboard, pulled out on its own so it can be read and reasoned about in
isolation. It is a **reference extract, not a standalone runnable app** -
the files keep their original paths from the parent Next.js project so the
structure reads the way it does in production. There is no business data
here: the only seeded content is generic role types and example training
topics.

> Stack: Next.js 15 (App Router, React 19, TypeScript), Tailwind v4,
> Supabase Postgres (with `pgvector`), OpenAI embeddings for semantic search.

## What the SOP Library does

A role-based internal knowledge base. Each team member has a **role**
(Media Buyer, Closer, CSM, Director of Ops, ...). The library shows that
person the SOPs, bootcamp training, and ongoing docs relevant to their
role, and tracks their training completion / ramp-up. There is a **"view
as"** mode so an admin/CEO can see the library through any role's eyes, and
a **CEO Vault** that is only visible to the CEO role. SOPs are searchable by
**AI semantic search** (OpenAI embeddings + a pgvector similarity function).

## Architecture

```
src/app/sops/page.tsx                 Entry page. Loads data, renders the view.
  └─ src/components/sops/
       SopLibraryView.tsx             Main UI: role switcher, SOP grid, view-as, search
       TeamRolesView.tsx              Roles + team-member management
       BootcampPanel.tsx              Bootcamp → folders → modules + completion tracking
       AdminModals.tsx                Create/edit roles, SOPs, bootcamps; CSV import
       AISearchResults.tsx           Semantic search result list
       Modal.tsx                      Shared modal primitive
  └─ src/lib/sop/
       types.ts                       Canonical TypeScript types for the whole section
       admin.ts                       Admin gating helpers
  └─ src/app/api/sops/                One route per resource (App Router handlers):
       data/route.ts                  Bulk read: roles + team members + SOPs for the page
       roles/route.ts  roles/[id]     CRUD for roles
       team-members/route.ts  …/[id]  CRUD for team members
       bootcamps/route.ts             Bootcamps + folders + modules (nested read)
       completions/route.ts           Mark a module complete / read completion state
       ongoing/route.ts  …/[id]       "Ongoing" (always-on) SOP docs
       ceo-vault/route.ts  …/[id]     CEO-only documents
       embed/route.ts                 Generate + store OpenAI embeddings for SOPs
       search/route.ts                Semantic search (embed query → pgvector match)
       import/route.ts                CSV bulk import of SOPs
```

## Data model (`supabase/migrations/`)

| Table | Purpose |
|---|---|
| `t50_sop_roles` | Roles (department, visible departments, offers, invite code) |
| `t51_sop_team_members` | People, each tied to a role (or `user_type='ceo'`) |
| `t52_sop_bootcamps` | Per-role onboarding bootcamps (ramp-up days) |
| `t53_sop_bootcamp_folders` | Folders inside a bootcamp |
| `t54_sop_bootcamp_modules` | Modules inside a folder (video / static) |
| `t55_sop_module_completions` | Which member completed which module |
| `t56_sop_ongoing` | Always-on SOP docs |
| `t57_sop_ceo_vault` | CEO-only docs |

- `0045_sop_library_schema.sql` - tables above
- `0046_sop_library_seed.sql` - generic roles + demo team + bootcamp structure
- `0047_sop_embeddings.sql` - `pgvector` embedding column for semantic search
- `0048_sop_semantic_search_fn.sql` - SQL function for cosine-similarity match

## Key concepts to understand the code

- **Role-based visibility:** a role declares `visible_departments` + `offers`; the
  view filters SOPs to what that role should see. CEO sees everything plus the vault.
- **View-as:** the admin can render the library as any role to QA what each person sees.
- **Bootcamps:** bootcamp -> folders -> modules. Completions roll up into a ramp-up
  progress % per member against `ramp_up_days`.
- **Semantic search:** `embed/route.ts` writes OpenAI embeddings per SOP; `search/route.ts`
  embeds the query and calls the pgvector match function from `0048`.

## Env vars (names only)

```
SUPABASE_URL
SUPABASE_SERVICE_ROLE_KEY
OPENAI_API_KEY        # embeddings for semantic search
```

## Note for whoever reads this next

These files import shared primitives from the parent app (the Supabase
server client, some UI atoms, icon set). They are included for structure
and intent, not to compile as-is. Treat this as the blueprint for how the
SOP Library is built, then wire the imports to your own app.
