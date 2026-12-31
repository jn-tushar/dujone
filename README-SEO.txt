DUJONE SEO UPDATE — DEPLOY NOTES

Files
- index-seo.html: replace the deployed site's current index.html with this file (rename it to index.html).
- robots.txt: place at the deployed site's public root so it is served at /robots.txt.
- sitemap.xml: place at the deployed site's public root so it is served at /sitemap.xml.

What changed
- Added title, meta description, canonical URL, robots directives, Open Graph and Twitter metadata.
- Added WebApplication and FAQPage JSON-LD structured data matching visible page copy.
- Added crawlable, user-visible English landing copy and FAQs based on the app's actual documented behaviour.
- Reduced the glowing Dujone sign at desktop widths (768px and above). On mobile, centered and constrained the sign, SVG, and Bengali heading to stay within the visible curtain area; softened the glow slightly.
- Preserved the existing app JavaScript and core room UI.

After deploying
1. Verify https://dujone.vercel.app/robots.txt and https://dujone.vercel.app/sitemap.xml load publicly.
2. Add https://dujone.vercel.app/ as a Domain or URL-prefix property in Google Search Console.
3. Submit https://dujone.vercel.app/sitemap.xml and request indexing for the homepage.
4. Use URL Inspection and Page indexing reports to check crawlability and any issues.

SEO note
Metadata and on-page copy improve relevance and crawlability, but cannot guarantee a first-page or top Google ranking. Competitive queries such as “watch together” also depend on product quality, page experience, reputation, relevant links/mentions, and useful supporting content.
