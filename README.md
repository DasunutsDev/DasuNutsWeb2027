# DasuNuts 2027 Website

Single-page brand site for DasuNuts (Premium Sri Lankan Cashew), built on the
2027 design system (Premium mandala look: near-black ground, reserve-gold,
foil logo, bronze mandala hero). Static no build step.

## Deploy (Cloudflare Pages)
GitHub is not connected to Cloudflare, so a push does not change the live site. To go live, zip these files
(files at the top of the zip) and upload the zip in Cloudflare Pages, project `dasunutsweb`, Production.
`_headers` and `_redirects` are read by Cloudflare. `404.html` shows for any wrong address.

Fonts (Space Grotesk, JetBrains Mono) are in `assets/fonts/`.

The share picture and page address in the head point to https://dasunuts.com/.
Change them there if the site lives at another address.

## Admin

`admin/` is the login page. Everything behind the login is encrypted inside `admin/vault.json`
and opens only with the right username and password. Never commit the password.
To change the login: log in, choose "Change username and password", and replace `admin/vault.json`
with the file it downloads.

Inside is the label maker for the Premium bag labels. Its artwork is in the encrypted `admin/label-*.json` files.
`admin/lib/` holds pdf-lib 1.17.1 and @pdf-lib/fontkit 1.1.1 (MIT) and Space Grotesk (SIL Open Font License).
