# criticalto-site

The landing page for **criticalto.ca**. It introduces CriticalTO and links to its boards; it does not duplicate them.

| Board | Address | Repo |
|---|---|---|
| Toronto Infrastructure Intelligence | data.criticalto.ca | toronto-infrastructure |
| CSI Global | global.criticalto.ca | csi-global |
| Global Refinery Intelligence | fuel.criticalto.ca | refinery-intelligence |
| WaterWatch (Canada and New York) | waterwatch.criticalto.ca | waterwatch |
| RailWatch (Canada) | rail.criticalto.ca | railwatch |
| PEI Infrastructure Intelligence | pei.criticalto.ca | pei-infrastructure |

`home/`, `about-1/`, `weeklyintelligencebriefs/`, `blog/` and `post/` redirect old Wix addresses so existing links keep working.

## Hosting

GitHub Pages, deployed from branch `main`, folder `/ (root)`. No workflow needed.

Until criticalto.ca is moved off Wix, the site is previewed at https://sargjones.github.io/criticalto-site/ (the redirect pages only work once the custom domain is live).

## Moving criticalto.ca off Wix (in this order)

1. **Preview** this site at the github.io address above.
2. **Save Wix-only content:** blog posts (TII W21–W23), contacts (Customers & Leads → export), form submissions, and a full copy of the Wix DNS records.
3. **Move DNS off Wix:** recreate every record at the new DNS host (Rebel or Cloudflare), keeping the Zoho MX/TXT records and the CNAMEs for data, fuel, global, pei, rail and waterwatch exactly as they are. Then switch criticalto.ca's name servers in Wix to the new host. Check email and every subdomain.
4. **Point criticalto.ca here:** at the new DNS host, set
   - apex `criticalto.ca`: four **A** records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www`: **CNAME** → `sargjones.github.io`

   Then add the `CNAME` file (contents: `criticalto.ca`) to this repo, set the custom domain in **Settings → Pages**, and tick **Enforce HTTPS** once offered.
5. **Transfer the registration** from Wix (Domains → ⋯ → Transfer away from Wix; the code goes to the registrant email) and cancel the Wix site.
