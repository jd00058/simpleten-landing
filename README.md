# SimpleTen

Static marketing website for Sacramento-based AI consulting, implementation, and workforce development.

Production: https://simpleten.ai/

## Local preview

No build step or dependency installation is required.

```bash
python3 -m http.server 8142
# Open http://localhost:8142
```

## Homepage

`index.html` contains the approved homepage copy, styling, community photographs, responsive navigation, interactive workflow tabs, six FAQ disclosures, and three service-section “Read more” disclosures. The first paragraph for each service is collapsed by default; its bullet points and service link remain visible. The assessment CTA opens a prefilled email to jesse@simpleten.ai, not an automatic appointment booking.

The homepage includes its search title, description, canonical URL, Open Graph tags, and structured data. Production must not include the preview-only `noindex` tag.

## Pages and assets

Preserve all existing service pages, blog articles, assets, `robots.txt`, and `sitemap.xml` when publishing. Editable source snapshots for the lead-generation page remain in `source/lead-generation/`.

## Deployment

The live custom domain is hosted on Netlify, site ID `62a03197-167e-424c-90b8-7b1cc66eade0`. Git pushes may deploy a separate Vercel site; a Git push alone does not update the live Netlify site.

Publish only with Jesse's approval. Deploy a clean, verified complete site snapshot, not a homepage-only directory, so existing pages and assets are retained. Use a draft deploy without `--prod` for reviews. Production uses `--prod`. Netlify configuration is preserved in `netlify.toml`.

After production deployment, verify the custom-domain homepage, mobile interactions, metadata, service pages, blog, sitemap, and robots file. Netlify may normalize published file paths to lowercase; account for that when comparing the production manifest against case-sensitive Git paths.
