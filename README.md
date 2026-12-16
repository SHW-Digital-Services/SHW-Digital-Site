# SHW Digital Services

Target production domain: https://shwdigitalservices.site

## Local Development

```bash
npm install
npm run dev
```

Use local development for editing and testing. Production is intended to run on Cloudflare Workers at the target domain above.

## Editing Help Centre content

Help Centre pages are plain Markdown files kept in the `KnowledgeBase` folder and versioned with the website in Git. Obsidian is not required to read or edit them. Open the project in Visual Studio Code, edit a `.md` file under `KnowledgeBase/<category>/`, and save the change. The `title`, `category`, and `published: true` frontmatter fields control how an article appears. Files under `KnowledgeBase/temps/` are templates and are not published.

Preview the changes locally with `npm run dev:vinext`, then deploy them to Cloudflare with `npm run deploy:vinext`. Commit changes to Git to keep the article history and a recoverable copy.

## Production Environment Variables

```env
NEXT_PUBLIC_SUPABASE_URL=your-supabase-project-url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-supabase-publishable-or-anon-key
MAILCHIMP_API_KEY=optional
MAILCHIMP_SERVER_PREFIX=optional
MAILCHIMP_AUDIENCE_ID=optional
STRIPE_SECRET_KEY=optional
BITRIX_WEBHOOK_URL=optional
```

## Deploy to Cloudflare Workers

Install dependencies and deploy the Cloudflare Worker:

```bash
npm install
npm run build:vinext
npx cf auth login
npm run deploy:vinext
```

For Cloudflare dashboard builds, use these deployment settings:

```text
Build command: npm run build
Deploy command: npm run deploy:cloudflare
```

The site uses Cloudflare Workers Cache for edge response caching and does not require an R2 bucket. Set `CLOUDFLARE_ACCOUNT_ID` before deploying (`$env:CLOUDFLARE_ACCOUNT_ID="..."` in PowerShell, or `export CLOUDFLARE_ACCOUNT_ID="..."` in POSIX shells).

Set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` in the build environment. Configure the server secrets (`MAILCHIMP_API_KEY`, `STRIPE_SECRET_KEY`, and `BITRIX_WEBHOOK_URL`, when used) on the Worker in Cloudflare. For local Worker development, use `.dev.vars` (keep it out of version control). Add `shwdigitalservices.site` as a custom domain after its zone is active in the connected Cloudflare account and the registrar points its nameservers to Cloudflare.
