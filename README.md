# dopagaki.party

Erik's blog. Hugo, old-style single column, works on your phone.
Games, essays and notes. Live at https://dopagaki.party/

## Run it

```sh
hugo serve        # local preview, http://localhost:1313/
hugo --gc --minify
```

## Write

```sh
# plain post
hugo --environment development new content -k post posts/$(date +%Y%m%d_%H%M%S)-my-title.md

# post with its own images (folder bundle, drop images next to index.md)
hugo --environment development new content -k imaged-post posts/$(date +%Y%m%d_%H%M%S)-my-title
```

Posts start as drafts; flip `draft = false` when ready.
Fill in `description` — that is what search engines and social cards read.

- **Categories** are the lanes: exactly one of `essays`, `projects`, `notes`.
  It sets the kicker and title size.
- **Tags** are freeform topics. Whatever, or none.
- **Projects**: declare it in front matter, get a big PLAY button.
  The game itself lives in `static/projects/<slug>/`.

```toml
[[projects]]
name = 'My Game'
slug = 'my-game'        # plays /projects/my-game/
github = 'https://github.com/you/my-game'  # optional
```

Typography and layout shortcodes are documented live on the
specimen page (`content/specimen.md`), each with copyable code.
Sidebar boxes are plain files in `content/sidebar/`: `bio.md`,
`basic-info.md`, and `code-and-contact.md` (header + links).
Delete one to hide it.

## Crunch pics

House style: small, crunchy, under 100 KB. With direnv allowed:

```sh
crunch image.png          # -> image_crunchy.gif, 32 colours
crunch image.png png 64   # format and colour count optional
```

Needs ImageMagick. That is all direnv does here.

## Deploy (Cloudflare Pages)

Push to `master` -> GitHub Actions builds Hugo and deploys to
Cloudflare Pages (`.github/workflows/cloudflare-pages.yml`).
GitHub Pages / Neocities workflows are manual fallbacks now
(Actions tab -> Run workflow). No server to maintain.

One-time setup:

1. Cloudflare dashboard -> Workers & Pages -> Create -> Pages ->
   Upload assets. Project name: `dopagaki`. Upload anything once
   to create it. Do NOT connect the Git repo here; the Action deploys.
2. API token: My Profile -> API Tokens -> Create Token -> Custom:
   permission Account -> Cloudflare Pages -> Edit, scoped to your account.
3. Account ID: Workers & Pages overview, right sidebar.
4. GitHub repo -> Settings -> Secrets and variables -> Actions, add:
   `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
5. Push `master`. Site appears at `dopagaki.pages.dev`.
6. Custom domain: Pages project `dopagaki` -> Custom domains ->
   add `dopagaki.party` and `www.dopagaki.party`. Since the zone is
   already on Cloudflare it creates the DNS records itself; delete the
   old apex A record (Vultr) if it complains. Leave MX/SPF alone,
   mail keeps working. HTTPS is automatic.

## Theme (dogfooding)

This blog runs [dopagaki-theme](https://github.com/ogreload3d/dopagaki-theme)
as a Hugo Module — there are no layouts in this repo anymore, so if the
theme breaks, this blog breaks first. That is the point.

- `hugo serve` uses the sibling checkout `../dopagaki-theme` directly
  (see `config/development/hugo.toml`): edit the theme, refresh the blog.
- Production builds use the version pinned in `go.mod`; CI (GitHub
  Actions / Cloudflare Pages) fetches it from GitHub. Needs Go installed
  for Hugo Modules to download it.
- To ship a theme change: commit + tag a new version in the theme repo
  (e.g. `v0.1.1`), push it, then bump the pin here and commit `go.mod`
  (and `go.sum` once generated):

```sh
hugo mod get github.com/ogreload3d/dopagaki-theme@v0.1.1
hugo --gc --minify   # verify, then commit go.mod/go.sum and push
```


Fork of [neopost](https://github.com/salatine/neopost) by salatine,
heavily modified, GPL-3.0.
