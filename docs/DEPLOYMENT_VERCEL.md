# Vercel demo, written for a first deploy

This page is a checklist. It does not deploy anything. The owner approved a Pro budget of about $20 per month in principle, and wants a judge link that can stay up until 6 May 2027. He has not approved starting the paid subscription or running a deploy. He will create the Vercel account himself.

As of 28 November 2026, GitHub `main` is `c45d40f6c07c12e27efb1264885d51e2db041d4a` and contains the app (PR #1, including Phase 9). Deploy from the current `main` branch, not from `cursor/eduflow-agent-prototype-a5df` and not from an older commit such as `af2467d`. Do not change the GitHub default branch; it stays `main`. Later commits on `main` are also the app: check out current `main` at deploy time, and confirm the SHA is `c45d40f6c07c12e27efb1264885d51e2db041d4a` or a descendant of it.

The recommended path is a one-off CLI production deploy from that checkout, authenticated with a temporary team-scoped token. Do not connect the GitHub repository to Vercel for automatic deploys unless the owner approves that separately. A Git link would deploy later pushes, including this repository’s pull requests, without a further yes.

`vercel.json` is not in this repository. Vercel detects Next.js. Do not add an ignore-build rule that skips `main`; that was for the old plan of hosting only the prototype branch. `.vercel/` is gitignored and must not be committed.

Do not run `vercel`, `vercel link`, or `vercel deploy` until the owner is ready to pay and has approved the first deploy.

## What the hosted copy is

- Next.js, no database, no login, fictional seed in `lib/seed.ts`.
- Add no environment variables for the demo. Leave `AI_PROVIDER` unset on Vercel, or set it to `none` if a value is required. With the default, `POST /api/agent` returns `source: "template"` and the badge says **Local template draft** / **مسودة من القالب المحلي**.
- A key alone never turns a provider on. A model is called only if the owner later sets `AI_PROVIDER` to `openai` or `anthropic` and adds that provider’s key. Do not add keys for this demo.
- `POST /api/approve` never sends.

## 1. Deploy current main with the CLI, no Git auto-deploy

The old plan was to import the GitHub repo and host `cursor/eduflow-agent-prototype-a5df` (or commit `af2467d`) because `main` was still the initial README at `c3f21387f75d6e61b9a27833c46fc7a765b15763`. That is no longer true. Do not set Production Branch Tracking to the prototype branch. Do not add an Ignored Build Step that builds only that branch and cancels `main`.

https://vercel.com/docs/projects/deploy-from-cli and https://vercel.com/docs/cli/deploying-from-cli describe a CLI deploy. https://vercel.com/docs/accounts/access-tokens describes tokens. The first deployment of a new project is a production deployment even without `--prod`; still pass `--prod` so the intent is explicit.

### Recommended path

1. Create the Vercel account and the Pro plan only when the owner is ready to pay. Stop there if he is not.
2. Create an empty project in the dashboard, or let the first `vercel link` create it. Do not use Import Git Repository, and do not connect `https://github.com/mahdimohmmed97-commits/eduflow-agent`, unless the owner has approved a Git auto-deploy link. On the project, add no environment variables. Framework: Next.js. Node.js: 22.x, the version in `.github/workflows/ci.yml`. Install: `npm ci`. Build: `npm run build`. Leave Start empty. Vercel serves the Next.js build. `npm start` is only for a local check.
3. Create a temporary team-scoped token on the Account Tokens page, https://vercel.com/account/settings/tokens (from the personal account, not while a team is selected in the top-left switcher):
   - Name it for this one deploy, for example `eduflow-main-deploy`.
   - Scope: the team that owns the project, then All Projects. That is a team-scoped token. Do not choose Full Account. If the project already exists, a project-scoped token (the same team, then that one project) is narrower and also acceptable.
   - Choose a short expiration, then Create. Copy the value immediately; Vercel shows it only once. It starts with `vcp_`. Treat it as a secret: do not commit it, put it in the repo, or paste it into screenshots or logs.
4. On a machine the owner controls, check out current `main` of this repository and confirm the commit:

   ```bash
   git fetch origin
   git checkout main
   git pull --ff-only origin main
   git merge-base --is-ancestor c45d40f6c07c12e27efb1264885d51e2db041d4a HEAD && git rev-parse HEAD
   ```

   The last command should print the current `main` SHA and exit 0. If it exits 1, stop; that checkout is not the app that landed on `main` on 28 November 2026.
5. When the owner approves the deploy, link the local checkout to the Vercel project if it is not already linked, then deploy production. Prefer the environment variable over `--token`, so the token is less likely to appear in a process list or shell history:

   ```bash
   export VERCEL_TOKEN="…"   # the token from step 3; never commit this
   npx vercel@latest link --yes --scope <team-slug>
   npx vercel@latest deploy --prod --scope <team-slug>
   unset VERCEL_TOKEN
   ```

   `vercel link` writes `.vercel/`, which is gitignored. Do not add it to the commit. Add no environment variables during link or deploy.
6. Revoke the token on the Account Tokens page as soon as the deploy finishes, even if it has not reached its expiry.
7. Open the `*.vercel.app` URL and run the checklist below. Keep that URL live until 6 May 2027. Pausing, deleting, or disconnecting is covered in section 5; do not do those before the competition ends unless something is wrong.
8. Leave Git disconnected so later pushes do not deploy. If the owner later approves a Vercel–GitHub auto-deploy link, connect only this repository, keep GitHub’s default branch as `main`, and set Production Branch Tracking to `main` (not `cursor/eduflow-agent-prototype-a5df`). That link is a separate yes; it is not part of the first deploy.

If a Git import already ran under the old plan and built the README-only `main` or tracked the prototype branch, disconnect Git, then use the CLI steps above from current `main`. Delete the stale deployment after the new URL works. Deleting is covered below. None of this changes GitHub.

## 2. What Pro can cost beyond $20

Fetched 20 November 2026. Prices are USD and, on the Pro plan page, exclude tax.

https://vercel.com/docs/plans/pro-plan :

> $20/month Pro platform fee
> 1 deploying team seat included
> $20/month in usage credit

> Once you have used your monthly credit, Vercel bills additional usage on-demand.

> By default, Vercel enables spend management notifications for new customers at a spend amount of $200 per billing cycle.

> Additional paid seats (Owner or Member roles) for $20/month each
> Unlimited free Viewer seats

The same page lists add-ons. Do not turn these on:

- Password Protection: “$20 per month per protected project”
- Observability Plus: “$1.20 per 1 million events”
- Web Analytics Plus: “$10/month”
- Speed Insights Plus: “$10/month per project, plus $0.65 per 10,000 events”
- Preview Deployment Suffix: “$100/month”
- Static IPs: “$100/month per project”
- SAML Single Sign-On: “$300/month”
- Flags Explorer: “$250/month”

https://vercel.com/pricing also says Pro is “$20/mo.” and “Pro plans have a $20 included credit”. A free first-year domain renews at the normal price after year one. Do not claim a domain unless the owner wants one. The `*.vercel.app` URL is enough.

https://vercel.com/docs/spend-management :

> Setting a budget does not stop usage on its own. To stop incurring costs above the budget amount, turn on Pause production deployments

> Spend Management is available at no additional cost to Pro teams

> On Pro, a team budget only counts usage beyond the monthly credit, while project and product budgets count all of their usage, including usage the credit covers.

> Pausing is not instantaneous. Because Vercel checks your spend every few minutes, projects can keep serving traffic and accruing usage for several minutes after your spend reaches the budget amount.

> Pausing only affects production deployments.

Seats and add-ons are monthly charges and, on that page, are not what the metered budget stops. Do not add seats. Do not add Password Protection. Use a Shareable Link if judges need access through Deployment Protection. A public site has no login on the two POST routes.

### Settings to turn on before sharing the link

- One project budget of $20 for this project, with Pause production turned on. On Pro that budget counts usage before the credit, so it can pause the project while the $20 credit still covers it.
- Leave the default team notification, or lower the team on-demand budget from the default $200 toward $0 if the dashboard allows $0. The page says new customers start at $200 of on-demand notifications. $200 is above the owner’s base budget. Lower it. Turn on pause at 100% so the hard stop exists.
- Notifications at 50%, 75%, and 100% are described on https://vercel.com/changelog/set-budgets-for-projects-and-products-in-spend-management (16 November 2026).
- No OpenAI key and no Anthropic key, so a public visitor cannot create a model bill.
- No Observability Plus, no analytics plus, no extra domain, no extra seats.

This app does not measure a dollar cost per task. With no model key there is no model invoice from this repository.

Keep the spend caps in place for as long as the judge link is live (until 6 May 2027).

## 3. Build with no keys

Local check, already in CI as well: `npm ci`, then `npm run build`, then `npm start`, with `AI_PROVIDER`, `OPENAI_API_KEY`, and `ANTHROPIC_API_KEY` unset. `POST /api/agent` with a valid reminder returns `source: "template"` and no `sent` field. Tests cover no key, `AI_PROVIDER=none` even when keys are present, OpenAI, and Anthropic. The model calls in tests use a fake `fetch`. No live model was called.

## 4. Checklist after the URL exists

Do this on the live URL. Do not tick a line you did not try.

Desktop (about 1280×800) and a phone width (390×844), in Arabic and in English:

- The banner says class records are simulated and that WhatsApp, email, and SMS never leave the browser.
- Reset to demo scenario, then Restore. The inbox comes back. Language stays.
- Prepare a parent draft for Sultan. The badge says Local template draft / مسودة من القالب المحلي.
- Arabic draft text is right-aligned. English draft text is left-aligned. Check one case where the draft language and the page language differ.
- Approve the text. Badges include Approved, Sending is simulated / إرسال محاكى, and Not sent / لم تُرسل. Nothing is delivered.
- The risk pill says it is an experimental indicator from fictional simulated data.
- Browser network log: requests go to this site’s own host. No `api.openai.com` and no `api.anthropic.com`.
- Response headers include `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `X-Frame-Options: SAMEORIGIN`, and a Permissions-Policy that disables camera, microphone, and geolocation.
- `POST /api/agent` with a body larger than 64,000 characters returns HTTP 413.

## 5. How to stop it

Fetched 20 November 2026. These actions do not change GitHub `main`. Until 6 May 2027, pause or delete only if something is wrong or the owner wants the demo taken down.

- Instant rollback, https://vercel.com/docs/instant-rollback : on the project overview, Instant Rollback, pick an earlier production deployment, Confirm Rollback. “The rollback happens instantaneously.” Afterward, new pushes do not replace that deployment until you promote one again. With no Git link, new pushes to GitHub also do not deploy.
- Pause the project, https://vercel.com/docs/projects/managing-projects : Settings, General, Pause Project. Visitors then see `503 DEPLOYMENT_PAUSED`. Resume is on the same page. Pause stops production traffic. It does not delete the project.
- Spend pause, https://vercel.com/docs/spend-management : a project budget with Pause production stops that project when the budget is reached. It can lag by a few minutes.
- Deployment Protection: leave Vercel Authentication on, and share a Shareable Link, if the dashboard offers it. Turning protection off makes the site public. Do not buy Password Protection.
- Delete one deployment, https://vercel.com/docs/deployments/managing-deployments : Deployments, open the deployment, …, Delete. “Deleting a deployment prevents you from using instant rollback on it.”
- Delete the project, https://vercel.com/docs/projects/managing-projects : Settings, General, Delete Project, type the name. This deletes deployments, domains, environment variables, and settings.
- Disconnect Git, https://vercel.com/docs/project-configuration/git-settings : Settings, Git, Connected Git Repository, Disconnect. Use this if a Git link was added earlier. New pushes then do not deploy. The current URL can stay up until you pause or delete it.

If something looks wrong, pause first. Delete the project only if the owner wants it gone.

## 6. A model later, still off today

`.env.example` has `AI_PROVIDER=none`, empty `OPENAI_API_KEY`, empty `ANTHROPIC_API_KEY`, `OPENAI_MODEL=gpt-6-luna`, and `ANTHROPIC_MODEL=claude-haiku-5-5`. No real key is in the repo. A key in `.env.example` is never filled in, and a key alone never enables a provider.

`lib/model-provider.ts` chooses the call:

- `none`, `off`, an unknown value, a missing `AI_PROVIDER`, or a selected provider with an empty key: local template, no network.
- `openai` plus `OPENAI_API_KEY`: `https://api.openai.com/v1/chat/completions` only.
- `anthropic` plus `ANTHROPIC_API_KEY`: `https://api.anthropic.com/v1/messages` only. Confirm the model id on Anthropic’s site before enabling it. A rejected model falls back to the template.

Any model text still goes through validation. Unsafe or ungrounded text is replaced by the template. The teacher still approves before the card says approved, and approval still does not send.

Do not set either key on Vercel for the public demo.
