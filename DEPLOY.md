# Deploying sealegs.me

How the Sea Legs site is hosted, how to publish a change, and how the old `state-shift.com`
address keeps working.

> **Pushing is deploying.** This folder is the live site's repo: `website/` has its own `.git`
> whose remote is `github.com/inkslinger00801/stateshift-site`, and GitHub Pages publishes
> whatever reaches its `main` branch within about a minute.
>
> This file ships with the site, so anyone can read it. Keep account details, addresses and
> anything else private out of it.

## How it's hosted

| Piece | Where |
|---|---|
| Site | GitHub Pages, from `main`, repo root. `CNAME` holds `sealegs.me`. |
| DNS for `sealegs.me` and `state-shift.com` | Cloudflare |
| Mail for both domains | Cloudflare Email Routing: `support@` and `privacy@` forward to an inbox |
| `state-shift.com` | The old address. A Cloudflare Redirect Rule sends it to `sealegs.me` with a 301, keeping the path |

Both domains are registered through Route 53 Domains in AWS; their name servers point to
Cloudflare. Change a domain's name servers there, under **Registered domains**. Its DNS records
live in Cloudflare.

## Two repos, one folder

The same site files are tracked twice:

- **The deploy repo:** `website/.git` → `stateshift-site`. Pushing its `main` publishes the site.
- **The app repo:** the parent `StateShift` repo also tracks `website/*`, as a design record.

Commit every site change in **both**. Committing in the app repo publishes nothing.

`_config.yml` excludes this file from the published site, so it is not served at sealegs.me/DEPLOY.
It is still readable in the public `stateshift-site` repo.

## Publishing a change

```bash
cd website
git status
git add <the files you changed>
git commit -m "Update copy"
git push origin main
```

GitHub Pages rebuilds in about a minute; the repo's **Actions** tab shows the build. Then
commit the same files in the app repo.

## Preview locally

The site is plain static HTML: no build step and nothing to install.

```bash
cd website && python3 -m http.server 8080
```

Then open http://localhost:8080/ and http://localhost:8080/reset.html. The local server does not
map `/reset` to `reset.html`; only GitHub Pages does.

## DNS records

### sealegs.me (Cloudflare)

| Name | Type | Content | Proxy status |
|---|---|---|---|
| `sealegs.me` | A ×4 | `185.199.108.153` `185.199.109.153` `185.199.110.153` `185.199.111.153` | **DNS only** |
| `sealegs.me` | AAAA ×4 | `2606:50c0:8000::153` `2606:50c0:8001::153` `2606:50c0:8002::153` `2606:50c0:8003::153` | **DNS only** |
| `www` | CNAME | `inkslinger00801.github.io` | **DNS only** |
| `_github-pages-challenge-…` | TXT | GitHub's domain-verification value | — |
| `sealegs.me` | MX, TXT (SPF) and `cf2024-1._domainkey` TXT | Managed by Email Routing | — |

**The GitHub records must stay DNS only (grey cloud).** Proxied through Cloudflare, GitHub
can't renew the site's HTTPS certificate, and Enforce HTTPS sends pages into a redirect loop.
Keep the verification TXT: it stops any other GitHub account from claiming the domain.

### state-shift.com (Cloudflare)

Web traffic is **proxied** (orange cloud) on purpose, so the Redirect Rule below can answer it.
Mail is handled by Email Routing, the same as `sealegs.me`.

## The state-shift.com redirect

A single Cloudflare Redirect Rule on the `state-shift.com` zone:

- **Applies to:** hostname equals `state-shift.com` or `www.state-shift.com`
- **Action:** dynamic redirect to `concat("https://sealegs.me", http.request.uri.path)`
- **Status:** 301, with the query string preserved

It must keep the path. `state-shift.com/privacy.html` was the App Store privacy-policy URL and
is still linked from older builds of the app, so it has to land on `sealegs.me/privacy.html`,
not the home page.

## Verify

All of these should load over HTTPS with no certificate warning:

- https://sealegs.me
- https://sealegs.me/privacy.html
- https://sealegs.me/terms.html
- https://sealegs.me/support.html
- https://sealegs.me/reset.html
- **https://sealegs.me/reset**: the address the app's "Send a 90-second reset" shares. GitHub
  Pages serves `reset.html` at `/reset`; every shared link depends on it.
- https://www.sealegs.me → redirects to `https://sealegs.me`

And the redirect:

```bash
curl -sI https://state-shift.com/privacy.html | grep -iE "^(HTTP|location)"
```

expects a `301` with `location: https://sealegs.me/privacy.html`.

On `reset.html`, open the browser's network panel and reload: the page itself should be the only
request. It loads no fonts, scripts or images, and its Content-Security-Policy refuses any that
are added later.

## After the move

- **The app:** repoint `PRIVACY_URL` and `TERMS_URL` in `app/(tabs)/settings.tsx` to
  `https://sealegs.me/privacy.html` and `/terms.html`. That needs a build or an OTA update.
  `src/__tests__/screens/Settings.test.tsx` pins the old `state-shift.com` URLs on purpose and
  must change with them.
- **App Store Connect:** update the Privacy Policy, Support and Marketing URLs.

## Troubleshooting

**"Domain does not resolve to the GitHub Pages server" in Pages settings**
Check that the `sealegs.me` records match the table above and are DNS only. A proxied record
answers with Cloudflare's addresses, not GitHub's.

**"Too many redirects"**
A GitHub record has been switched to Proxied. Set it back to DNS only.

**Site loads over HTTP only, not HTTPS**
The certificate is still being issued; it takes from a few minutes to an hour. After 24 hours,
remove and re-add the custom domain in the repo's Pages settings to force a new one.

**Site shows 404 after pushing a change**
GitHub Pages takes about a minute to rebuild. The repo's Actions tab shows the build.

**CSS or fonts not loading**
Usually a wrong path. Every asset link here is relative (`styles.css`, not `/styles.css`), so it
works on both github.io and the custom domain. `reset.html` loads no assets at all.
