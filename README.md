# acido.tech

DJ tooling (Traktor mappings, automation) and music I've been listening to. Built with
[Hugo](https://gohugo.io) and published to GitHub Pages at https://acido.tech.

## Writing

```sh
brew install hugo          # once
git submodule update --init # once per clone, fetches the theme
hugo server -D             # preview at http://localhost:1313, drafts included
```

New posts (they start as drafts; set `draft: false` to publish):

The site has three sections, two of them with subsections:

| Menu | Folder | Subsections |
|---|---|---|
| Mixed | `content/mixed/` | none |
| Tooling | `content/tooling/` | `mappings/`, `automations/`, `tweaks/` |
| Listened | `content/listened/` | `songs/`, `sets/` |

```sh
hugo new mixed/2026-12-warehouse.md
hugo new tooling/automations/some-script.md
hugo new tooling/tweaks/some-tweak.md
hugo new --kind songs listened/songs/artist-track.md
hugo new --kind sets listened/sets/dj-at-event.md
```

Songs and sets need `--kind`: Hugo picks the post template by top-level section, so
without it they get the plain default.

- **Mixed**: upload the mix, then fill in one of `mixcloud:` (the path after
  `mixcloud.com/`, e.g. `user/mix-name`) or `soundcloud:` (the full track URL), plus
  `tracklist:`. Inside a post body you can also use `{{< mixcloud "user/mix-name" >}}`
  or `{{< soundcloud "https://soundcloud.com/user/mix" >}}`.
- **Mappings**: come from the releases of
  [navander/k3-mappings](https://github.com/navander/k3-mappings): one page per mapping,
  built at deploy time by `content/tooling/mappings/_content.gotmpl` from the latest
  release (notes, layer diagrams, `.tsi`). Publishing a release there redeploys this
  site. To preview locally, run `hugo server` with internet access. A hand-made folder
  with `index.md` and a `.tsi` next to it still works too.
- **Automations** and **Tweaks**: plain posts.
- **Songs** and **Sets**: fill in `links:` (bandcamp, spotify, youtube, soundcloud,
  mixcloud, applemusic; leave unused ones empty) and they show as "Listen on" links.
  Sets also take `dj:` and `event:`.

`genres` and `tags` build their own index pages. To reorder subsections, change
`weight:` in their `_index.md`.

Pushing to `main` builds and publishes the site (`.github/workflows/hugo.yml`).

## Layout

| Path | What |
|---|---|
| `hugo.toml` | Site settings and menu |
| `content/` | Posts, one folder per section and subsection |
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
