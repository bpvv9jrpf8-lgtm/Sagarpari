# Direct sponsorship on Sagarpari

There is one sponsorship card on the Nepali homepage, below the lead and latest stories. It is disabled by default. No AdSense settings, tracker, or payment integration are included.

After approving a sponsor, price, and dates:
1. Save the approved logo, if supplied, in `static/sponsors/` as a PNG, WebP, or JPEG. Confirm the preferred business name, short description, and HTTPS destination.
2. Set `homepageSponsor` in `site.json` to this shape, replacing the sample values. Omit `logo` if not supplied.
   ```json
   {
     "enabled": true,
     "name": "Approved business name",
     "description": "Approved short description",
     "url": "https://example.com/",
     "logo": "/sponsors/approved-business.webp"
   }
   ```
3. Run `npm run build`. Verify the disclosure, link, and layout on the Nepali homepage on desktop and mobile. Confirm the English homepage and article pages do not show it. Send the sponsor the live link and screenshot once deployed.
4. At the agreed end date, set `enabled` back to `false` and redeploy. The card does not expire automatically. Keep the actual payment and dates in your private records, not in this repository.

The card carries a visible “प्रायोजित” label and the outbound link is tagged `rel="sponsored"`. Keep paid placements separate from editorial coverage.
