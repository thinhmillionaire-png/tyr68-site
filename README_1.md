# gm, i'm Tyr

Story-style portfolio for Tyr (Thịnh Lê): Web3 operations, partnerships, community and digital asset education in Vietnam.

Live at **https://www.tyr68.com** (`tyr68.com` redirects there). Hosted on **GitHub Pages**, deployed straight from this repository. No build step, no dependencies, no server.

## Files

| Path | What it is |
|------|------------|
| `index.html` | The whole site in one file: styles, layout, chapter content, and every photo and video embedded inside it |
| `CNAME` | Tells GitHub Pages which domain to serve: `www.tyr68.com`. Do not delete it |
| `README.md` | This file |

Because all images and the mascot video are embedded in `index.html`, the repo needs no `images/` or `media/` folder. Old copies of those folders can stay or be deleted; the site does not use them.

## Update the site

1. Open the repo on GitHub → **Add file → Upload files**.
2. Drag in the new `index.html`. It replaces the old one.
3. **Commit changes**.
4. GitHub Pages redeploys in 1–2 minutes. Hard refresh the site (Cmd+Shift+R or Ctrl+Shift+R).

Never upload over or delete `CNAME`. If it disappears, the custom domain is dropped and has to be set again (see below).

### Edit content

- **Chapters** (2021, 2025, 2026 Campus, Now): the `CH` array inside the `<script>` near the bottom of `index.html`.
- **Opening screen, Saigon skyline, "How I work", closing section and contact links**: plain HTML in `index.html`.

## GitHub Pages settings

Repository → **Settings → Pages**:

- **Source:** Deploy from a branch → `main` → `/ (root)`
- **Custom domain:** `www.tyr68.com` (GitHub redirects `tyr68.com` to it)
- **Enforce HTTPS:** ticked, once GitHub has issued the certificate

Account → **Settings → Pages → Verified domains:** `tyr68.com` (verified with the TXT record below).

## DNS at Mắt Bão

Domain `tyr68.com` is registered at Mắt Bão and uses Mắt Bão's default name servers (`ns1.matbao.com`, `ns2.matbao.com`). Records in **Quản trị tên miền → Bản ghi DNS**:

| Host | Type | Value |
|------|------|-------|
| @ | NS | ns1.matbao.com |
| @ | NS | ns2.matbao.com |
| @ | A | 185.199.108.153 |
| @ | A | 185.199.109.153 |
| @ | A | 185.199.110.153 |
| @ | A | 185.199.111.153 |
| www | CNAME | thinhmillionaire-png.github.io |
| _github-pages-challenge-thinhmillionaire-png | TXT | b08f5a220df4b1b2bfad50180015f5 |

Keep any MX or TXT records used for email. Do not use "Cấu hình tên miền về Hosting"; that is for Mắt Bão hosting, not GitHub Pages.

## Troubleshooting HTTPS

**"Your connection is not private" / Enforce HTTPS greyed out.** GitHub has not issued the certificate yet. It only requests one after a DNS check passes, and it does not retry on its own after a failed check. Once DNS matches the table above:

1. Settings → Pages → **Remove** the custom domain.
2. Set Source to **None**, Save, wait 2–3 minutes.
3. Set Source back to `main` / `/ (root)`, Save.
4. Enter `www.tyr68.com`, Save **once**, then wait 15–60 minutes without touching it.
5. Tick **Enforce HTTPS** when it becomes available.

**Check DNS from outside:** dnschecker.org, or `https://dns.google/resolve?name=tyr68.com&type=A`.

