# acido.tech

DJ mixes, Traktor mappings and music I've been listening to. Built with
[Hugo](https://gohugo.io) and published to GitHub Pages at https://acido.tech.

## Writing

```sh
brew install hugo          # once
git submodule update --init # once per clone, fetches the theme
hugo server -D             # preview at http://localhost:1313, drafts included
```

New posts (they start as drafts; set `draft: false` to publish):

```sh
hugo new mixes/2026-12-warehouse.md
hugo new listening/some-album.md
```

- **Mixes**: upload the mix to Mixcloud, then put its path (`user/mix-name`, the part
  after `mixcloud.com/`) in `mixcloud:` and fill in `tracklist:`. Inside a post body
  you can also use `{{< mixcloud "user/mix-name" >}}`.
- **Mappings**: one folder per mapping under `content/mappings/`, with an `index.md`
  and the `.tsi` next to it. Every `.tsi` in the folder is listed as a download.
- **Listening**: plain posts. `genres` and `tags` build their own index pages.

Pushing to `main` builds and publishes the site (`.github/workflows/hugo.yml`).

## Layout

| Path | What |
|---|---|
| `hugo.toml` | Site settings and menu |
| `content/` | Posts, one folder per section |
| `themes/hugo-bearblog/` | [Bear Blog theme](https://github.com/janraasch/hugo-bearblog) (git submodule; don't edit) |
| `layouts/` | Overrides of the theme: mix/mapping pages, lists, footer, extra CSS in `_partials/custom_head.html` |
| `archetypes/` | Templates for `hugo new` |
| `static/CNAME` | Custom domain for GitHub Pages |

## Domain and hosting setup (once)

1. **GitHub repo**: create it empty, with the default SHA-1 object format, then
   `git remote add origin … && git push -u origin main`.
2. **Pages**: repo *Settings → Pages → Source: GitHub Actions*.
3. **DNS** at the registrar for `acido.tech`:
   - `A` records for `acido.tech`: `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153`
   - optionally `AAAA`: `2606:50c0:8000::153`, `2606:50c0:8001::153`,
     `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - `CNAME` for `www` → `<github-user>.github.io`
4. **Custom domain**: *Settings → Pages → Custom domain*: `acido.tech`, then tick
   *Enforce HTTPS* once the certificate is issued.
5. **Verify the domain** in your GitHub account (*Settings → Pages → Add a domain*) so
   nobody else can point a repo at it.
