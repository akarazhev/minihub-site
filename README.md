# minihub-site

The page served at [minihub.app](https://minihub.app).

Hand-written static HTML. No build step, no dependencies: an edit is a
commit is a deploy.

## Deployment

Cloudflare Workers static assets, connected to this repository. A push to
`main` deploys.

- Build command: none
- Assets directory: repository root, configured in `wrangler.toml`
- `not_found_handling = "404-page"` so `404.html` is served for unknown paths
- `.assetsignore` keeps config and docs out of the served site
- Custom domain: `minihub.app` (apex), `www` redirects to it

## The one rule

**Only list what works right now.**

Project examples link directly to working demos or reports. Contributions link to the PR, test or published investigation. Research links to the data or the published tool.

## Adding a project

Copy a card from the relevant section of `index.html`:

```html
<a class="project" href="https://example.minihub.app">
  <h3>Product Name</h3>
  <p>One sentence, taken from the product's own meta description.</p>
  <span class="project-url">example.minihub.app</span>
</a>
```

Describe the result shown at the linked destination. Identify fictional demo data in the card.

## Design notes

The page is read by people who spend their day reading dense financial
documents. It is set as a document, not as a startup landing page: system
fonts and one accent colour. The introduction includes the project contact email.

Content must be present in the server response. No client-side rendering.
