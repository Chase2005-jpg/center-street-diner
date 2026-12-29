# Center Street Diner
The approved static website demo, ready for GitHub and Vercel. No database, build step, external dependencies, credentials or environment variables are required.

## Local preview
Run `python3 -m http.server 8000 --directory public`, then visit http://localhost:8000.

## Launch
1. Create a private GitHub repository named center-street-diner under the intended owner's account; upload the contents of this folder (including public/ and vercel.json) or push them to its main branch.
2. In a commercial-use Vercel team, import that GitHub repository. Select framework preset Other; root directory is the repository root; output directory is public. Build and install commands are not required.
3. Deploy and check the Vercel-generated URL. Confirm mobile layout, menu prices and tabs, click-to-call, directions and Facebook.
4. Add the desired apex domain and www subdomain in Vercel Project Settings > Domains. Configure a redirect from www to the preferred apex domain, or vice versa.
5. In GoDaddy's DNS manager, apply the precise A, CNAME and (if requested) TXT values supplied by Vercel for this project. Preserve existing MX, TXT and unrelated DNS records. Do not switch nameservers unless intentionally migrating DNS.
6. Confirm both domain variants resolve correctly over HTTPS. Keep domain ownership and billing with the diner or the agreed owner.

The existing demo remains available independently; no domain or billing changes have been made.

## Editing
- public/index.html: page copy, hours, address, contact and links.
- public/style.css: responsive styling.
- public/menu.js: digital menu categories, items and prices.
- public/assets/: original menu images and photographs.

Before launch, confirm advertised hours, menu prices and applicable payment terms with the diner. Verify the Facebook page loads correctly from the final site.
