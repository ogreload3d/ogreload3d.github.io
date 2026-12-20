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
hugo new content -k post posts/$(date +%Y%m%d_%H%M%S)-my-title.md

# post with its own images (folder bundle, drop images next to index.md)
hugo new content -k imaged-post posts/$(date +%Y%m%d_%H%M%S)-my-title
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

## Deploy

Push to `master` builds and deploys via GitHub Actions
(GitHub Pages, plus Neocities as fallback). No server to maintain.

## Theme

Fork of [neopost](https://github.com/salatine/neopost) by salatine,
heavily modified, GPL-3.0. Extracted as dopagaki-theme.
