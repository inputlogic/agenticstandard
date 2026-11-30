# theagenticstandard.com

The built site for theagenticstandard.com. Vercel serves the `site/` folder as static files; there is no install or build step here.

- `site/` is the static export of the Agentic Standard Next.js site (`STATIC_EXPORT=1 npm run build`, then the post-export steps). It is the same build that runs at poppy-fjord-gr8k.here.now.
- `vercel.json` sets trailing slashes on, sends the old `/read` section to `/free`, and points links from the previous site (`/standard`, `/foundation`, `/continuum`, `/about`, old industry pages) at their nearest page today.

To update the site, replace `site/` with a fresh export and push to `main`.
