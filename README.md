# beyond.co.uk holding page

A single static page for Beyond Pictures Limited. No build step, no JavaScript, no dependencies.

## Files

| File | Purpose |
|---|---|
| `index.html` | The page. All styles are inline or in one `<style>` block in the `<head>`. |
| `favicon.svg` | Browser tab icon. |
| `apple-touch-icon.png` | 180×180 icon for iOS home screens. |
| `og-image.png` | 1200×630 preview image shown when the link is shared (WhatsApp, LinkedIn, Slack, email etc.). |

## Deploying

Upload all four files to the web root for `beyond.co.uk` so the page is served at `https://beyond.co.uk/`. Any static host works (Netlify, Vercel, Cloudflare Pages, GitHub Pages, or plain shared hosting).

- Please serve it over HTTPS and redirect `www.beyond.co.uk` to `beyond.co.uk` (or the other way round. If so, update the `canonical` and `og:url` tags in `index.html` to match).
- The `og:image` tag uses an absolute URL (`https://beyond.co.uk/og-image.png`), which share previews require. Update it if the domain changes.

## Things to check

- **Email:** all links go to `scripts@beyond.co.uk`. Please make sure that mailbox exists. The three "Request the script" links pre-fill the subject line, e.g. `Script request: EUtopia`.
- **Fonts:** loaded from Google Fonts (Syne for headings, Manrope for body text). If you'd rather self-host them for privacy/GDPR reasons, download both families and swap the `<link>` tag for `@font-face` rules.
- **Responsive layout:** tested at 320–430px (phones), 768–1024px (tablets) and 1440px (desktop). The breakpoints are 700px (tablet) and 900px (desktop) in the `<style>` block.
- **Reduced data:** there are no images on the page itself. The sun and horizon are pure CSS.

## Editing copy

All text is plain HTML in `index.html`: the tagline, the three screenplays (title, genre, tagline) and the footer. The colours used are:

- Background `#0D1320`, footer `#080C15`
- Text `#F4EFE6`, secondary text `#C9CFDA` / `#A9B1C2`
- Accent (sun, links) `#F2B33D`
