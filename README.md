# crmoore.net

Static site served by Cloudflare Pages.

- `/` (`public/index.html`): landing page with personal GitHub, work GitHub and LinkedIn links
- `/arenapong` (`public/arenapong.html`): embeds Arena Pong from https://arenapong.pages.dev

## Local preview

    npx wrangler pages dev public

## Deploy

Connect this repo in the Cloudflare dashboard (Workers & Pages > Create > Pages > Connect to Git) with
no build command and `public` as the build output directory. Or deploy directly:

    npx wrangler pages deploy public --project-name crmoore-net

Then add `crmoore.net` under the project's Custom domains tab.
