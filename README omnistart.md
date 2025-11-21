
OmniStart — Vercel-ready conversion (Next.js)

What's included:
- Next.js app with basic landing (pages/index.js) and dashboard (pages/app.js)
- API routes:
  - /api/generate-plan  -> calls OpenAI (requires OPENAI_API_KEY)
  - /api/paypal/create-subscription  -> creates PayPal subscription (requires PAYPAL_CLIENT_ID, PAYPAL_CLIENT_SECRET, PAYPAL_PLAN_ID)
  - /api/paypal/success -> minimal redirect handler (PayPal return)

How to deploy on Vercel:
1. Create a new Vercel project and import this repository (upload the zip).
2. Set the following Environment Variables in Vercel:
   - OPENAI_API_KEY (your OpenAI secret key)
   - OPENAI_MODEL (optional, default gpt-4o-mini)
   - PAYPAL_CLIENT_ID
   - PAYPAL_CLIENT_SECRET
   - PAYPAL_PLAN_ID
   - BASE_URL (your deployed URL, e.g. https://omnistart.yourdomain.com)
3. Deploy. Vercel will install dependencies and build the Next.js app.

Notes:
- The local user store in the PayPal success handler writes to /tmp and is ephemeral on serverless platforms. Use a proper DB (e.g., Supabase, PlanetScale, or Postgres) for production.
- Replace placeholder behavior with robust webhook handling for production (validate subscriptions via PayPal webhooks).
- OpenAI usage costs money — monitor tokens.

Files found in your uploaded project (top-level sample):
[
  "OmniStartAI/.gitignore",
  "OmniStartAI/.replit",
  "OmniStartAI/components.json",
  "OmniStartAI/design_guidelines.md",
  "OmniStartAI/drizzle.config.ts",
  "OmniStartAI/package-lock.json",
  "OmniStartAI/package.json",
  "OmniStartAI/postcss.config.js",
  "OmniStartAI/tailwind.config.ts",
  "OmniStartAI/tsconfig.json",
  "OmniStartAI/vite.config.ts",
  "OmniStartAI/.git/COMMIT_EDITMSG",
  "OmniStartAI/.git/HEAD",
  "OmniStartAI/.git/config",
  "OmniStartAI/.git/description",
  "OmniStartAI/.git/index",
  "OmniStartAI/.git/hooks/applypatch-msg.sample",
  "OmniStartAI/.git/hooks/commit-msg.sample",
  "OmniStartAI/.git/hooks/fsmonitor-watchman.sample",
  "OmniStartAI/.git/hooks/post-update.sample",
  "OmniStartAI/.git/hooks/pre-applypatch.sample",
  "OmniStartAI/.git/hooks/pre-commit.sample",
  "OmniStartAI/.git/hooks/pre-merge-commit.sample",
  "OmniStartAI/.git/hooks/pre-push.sample",
  "OmniStartAI/.git/hooks/pre-rebase.sample",
  "OmniStartAI/.git/hooks/pre-receive.sample",
  "OmniStartAI/.git/hooks/prepare-commit-msg.sample",
  "OmniStartAI/.git/hooks/push-to-checkout.sample",
  "OmniStartAI/.git/hooks/sendemail-validate.sample",
  "OmniStartAI/.git/hooks/update.sample",
  "OmniStartAI/.git/info/exclude",
  "OmniStartAI/.git/logs/HEAD",
  "OmniStartAI/.git/logs/refs/heads/main",
  "OmniStartAI/.git/logs/refs/heads/replit-agent",
  "OmniStartAI/.git/logs/refs/remotes/gitsafe-backup/main",
  "OmniStartAI/.git/objects/01/b8b6d4f716ff7c26065bc9e46aebd932729fc1",
  "OmniStartAI/.git/objects/06/ebdad9e5450b620e10c8c660f53a491179c316",
  "OmniStartAI/.git/objects/0d/a5cb8b74d1b02569a8bf0eaf36d135c97315d5",
  "OmniStartAI/.git/objects/0e/cb100c2adcf634b77982a84dc9efa4260b2155",
  "OmniStartAI/.git/objects/14/032e5ea1a6225585f06e20ce544f970e8ebb56"
]

