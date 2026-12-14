# rajlabs blog (blog.rajlabs.in)

Source for https://blog.rajlabs.in — Jekyll (GitHub Pages native build, minima theme, no local build dependencies).

- Posts live in `_posts/` as markdown (79 older posts migrated from Blogger on 2026-12-14; new posts go here first as the canonical originals, then syndicate to DEV/Hashnode with canonical links back).
- Site config: `_config.yml` (`url: https://blog.rajlabs.in`).
- Custom domain: `CNAME` file contains `blog.rajlabs.in`. DNS for `blog` must be a **DNS-only CNAME → authoritydmc.github.io** in Cloudflare (not proxied), after which GitHub provisions the TLS certificate; enable "Enforce HTTPS" in repo Settings → Pages once the cert is ready.

Local preview (optional): `bundle exec jekyll serve` after `gem install bundler jekyll` — GitHub Pages builds it otherwise.
