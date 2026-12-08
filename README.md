# Heaven by Yinpo — public campaign site

Public landing page for **Heaven**, Yinpo's track and 100M-streams campaign.

- **Live:** https://heaven-yinpo.netlify.app
- **Artist:** [Yinpo on Spotify](https://open.spotify.com/artist/0Pmz8yQBFh6KivtXS7shVN) · [X @yinpo_music](https://x.com/yinpo_music) · [Linktree](https://linktr.ee/yinpo_music)

This repository is the public source for that activity site. Publishing this repo does **not** change the live deploy by itself: the current site is on Netlify via Drop/CLI and is **not** git-linked to this repository.

It is static HTML — open `index.html` locally, or deploy the folder root on Netlify (`netlify.toml` sets `publish = "."`; **no build step**). If you later connect Netlify to this repo, use the same settings: publish directory `.`, no build command.

## Preview

```bash
python3 -m http.server 8765
# http://localhost:8765
```

## What's on the page

- Listen CTAs (Spotify / YouTube hook at 0:14)
- Official Heaven sound (TikTok) + official visual
- Public progress chart toward 100M streams (preview taps are local-only; refresh resets)

This public tree does **not** include internal hold files (`PENDING-viso*`, `drafts/`, `index.pending*`).

## Brand notes

| Token | Value |
|---|---|
| Heaven title | `#60a5fa` |
| by Yinpo | `#3A5A7A` |
| Spotify green | `#1db954` |

Fonts: Playfair Display + Outfit. Footer: 🌅 May you more wonderful · 🌊 Stillwater presents

## License

Site content and assets © Yinpo / 🌊 Stillwater. Code in this repo may be viewed as the public campaign source; no extra rights granted beyond viewing and fair use of the live page.

## Assets

Hero and cover images are referenced from the live Netlify deployment so browsing this repo always shows the campaign art:

- https://heaven-yinpo.netlify.app/assets/heaven-cover.jpg
- https://heaven-yinpo.netlify.app/assets/heaven-official-visual.jpg

See `assets/README.md`. Binary jpgs can be added under `assets/` later without affecting the live Drop deploy.
