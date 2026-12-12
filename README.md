# jean-website

My dad old website from a google-site dump

## Deploy

Cloudflare Worker via [Alchemy](https://alchemy.run). Pushes to `master` deploy via GitHub Actions (`.github/workflows/deploy.yml`), which needs the repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.

Manual deploy needs a local Alchemy Cloudflare profile (`pnpm alchemy profile edit --add Cloudflare`).

```sh
pnpm install
pnpm run plan
pnpm run deploy
```
