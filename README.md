# gm, i'm Tyr

Story-style portfolio for Tyr (Thịnh Lê): Web3 operations, partnerships, community and digital asset education in Vietnam.

A plain static site. No build step, no dependencies: one `index.html` plus images and a video.

## Files

| Path | What it is |
|------|------------|
| `index.html` | The whole page: styles, layout and the chapter content (in the `CH` array near the bottom) |
| `images/` | Event and profile photos, compressed to about 900px wide |
| `media/avatar.mp4` | Looping robot mascot shown in the opening screen |
| `media/avatar-poster.jpg` | Still frame shown while the video loads |

## Edit content

- **Chapters** (2021, 2025, 2026 Campus, Now): edit the `CH` array inside the `<script>` at the bottom of `index.html`. Each chapter has a title, paragraphs, roles, event cards and photos.
- **Opening text, "How I work", closing section and contact links**: plain HTML in `index.html`.
- **Photos**: replace a file in `images/` keeping the same name, or add a new one and point to it in `CH`.

## Preview locally

Open `index.html` in a browser, or run a small server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

### GitHub Pages
1. Push these files to the root of a repository.
2. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. Custom domain (optional): enter `tyr68.com` in Settings → Pages, then add the DNS records GitHub shows at your domain registrar.

### Railway
1. New Project → Deploy from GitHub repo → pick this repo.
2. Railway detects a static site from `index.html` and serves it; no settings needed.
3. Settings → Networking → Custom Domain → `tyr68.com`, then add the CNAME record Railway shows at your registrar.
