# Next.js on Vercel Hobby, with Postgres on Neon Free

Potluck is a non-commercial side project, so it runs on free plans: a Next.js (TypeScript) app on Vercel's Hobby plan and a Postgres database on Neon's Free plan, both in AWS Singapore (Neon `aws-ap-southeast-1`, Vercel functions `sin1`). We chose Neon over Supabase even though COShub uses Supabase, because Supabase's Free plan pauses a project after a week without use (and it must be restarted by hand), has no backups, and has no preview databases, all of which matter for an app friends open only now and then.

## Consequences

- **Potluck must stay non-commercial.** Vercel's terms allow the Hobby plan only for personal, non-commercial use. Ads, charging, or business use means moving to Vercel Pro first.
- **How a change reaches production.** Every change is a pull request into `main`. GitHub Actions runs tests, type checks and lint, and branch protection requires them to pass. Vercel builds a preview of each pull request, and merging to `main` deploys to production.
- **Databases per environment.** Neon is connected through the Neon-managed integration, so the database stays in our Neon account. Each pull request's preview gets its own Neon branch copied from production, and a GitHub Action deletes that branch when the pull request closes, because the Free plan allows only 10 branches. Local development uses one long-lived `dev` branch. Previews never touch the production database.
- **Schema changes.** Drizzle ORM, with drizzle-kit migrations committed to the repo and applied during the Vercel build (migrate, then `next build`). Because the build migrates before the new code is live, every migration must work with the code already running: add first, remove in a later release.
- **The region is fixed.** Neon cannot move a project between regions, so changing region means a new project and a data copy.
