# Monday Blues — Website (mondayblues.net)

Static, mobile-first, SEO-ready website for **Monday Blues-Digital marketing Services**, Mirzapur, Uttar Pradesh. No build step, no JavaScript framework, no external dependencies — pure HTML + CSS, fast on 4G.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Homepage (LocalBusiness + FAQ schema) |
| `digital-marketing-agency-mirzapur.html` | Main money page |
| `local-seo-mirzapur.html` | Local SEO service page |
| `google-business-profile-optimisation-mirzapur.html` | GBP/GMB service page |
| `google-ads-mirzapur.html` | Google Ads service page |
| `social-media-marketing-mirzapur.html` | Social media service page |
| `website-design-mirzapur.html` | Website design service page |
| `content-marketing-mirzapur.html` | Content marketing service page |
| `election-social-media-management-mirzapur.html` | 2027 election vertical (media vendor) |
| `services.html` | Services index |
| `about-kumar-neepu.html` | Founder page (Person schema) |
| `contact.html` | Contact + map (full LocalBusiness schema) |
| `css/style.css` | Single stylesheet |
| `sitemap.xml`, `robots.txt` | SEO files |

Every service page has: unique title/meta/H1, Service + FAQPage JSON-LD (5 questions), two real Google-review testimonials, call/WhatsApp CTAs, and links to sibling services.

## Deploy

**GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root → Save. Then set custom domain `mondayblues.net` and add DNS records at the domain registrar (A records to GitHub Pages IPs or CNAME to `ulukpandit.github.io`).

**Netlify/Vercel alternative:** connect the repo, deploy, attach `mondayblues.net`.

Canonical URLs and sitemap point to `https://mondayblues.net/` — if deploying elsewhere first, update these.

## ⚠️ Pre-launch checklist (from the client brief)

1. **Phone number conflict:** Google Profile shows 088823 66931, but profile WhatsApp chat used 95197 01143. **This site uses +91 88823 66931 everywhere** (call + `wa.me/918882366931`). Confirm this is correct, then update the Google Profile and Justdial to match. If wrong, search-replace across all files.
2. **Hours:** site uses Mon–Sat 10:00–18:00, Sunday closed (Google's data). Justdial says "Open 24 Hrs" — fix Justdial.
3. **Google Business Profile website field** currently points to astrologymarketing.in — point it at this site once live.
4. **Re-verify claims:** rating (5.0) and review count (21) were accurate on 25 Nov 2026. Re-check before launch and update if changed. Also verify current rank claims — none are stated on-site to avoid stale claims.
5. **Testimonials** are verbatim Google reviews, attributed as first name + initial. Get written permission before using full names or business names. The `sunil mishra` review was paraphrased/unverified — deliberately excluded. Employee reviews excluded.
6. **Aqua Fair RO System** case study: ask permission before featuring.
7. `astrologymarketing.in` is a separate business — deliberately not linked or mentioned on this site.
8. FAQ/claims in Hinglish copy are drafted from the brief — Kumar should review tone before launch.

## Contact (site owner)

Kumar Neepu · +91 88823 66931 · info@mondayblues.net
