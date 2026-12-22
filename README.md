# Iconic Women's Dynam — Website package

This is a static website package for the IWD website. It includes the complete responsive homepage, local photographs, styles, navigation interactions, and a Decap CMS admin area.

## Preview locally
Open `index.html` in a browser. For a local server, run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Deploy
The repository is configured for a static Netlify deploy with the publish directory set to `.`. Upload the contents of this folder to the existing GitHub repository (keep the files at repository root), or deploy a preview first. Do not replace the live site until the preview and image choices have been checked.

## CMS
The admin interface is at `/admin/`. The config keeps the existing GitHub backend repository `luludanny68-collab/iconic-womens-dynam` on branch `main`, and includes collections for stories, events and market days, newsletters, news and field reports, and team profiles. GitHub-backed Decap CMS accounts need repository write permission; this configuration does not create content-only member permissions.

## Image notes
Original image files are copied without retouching or face alteration. The homepage uses the supplied IWD outdoor group photograph at full opacity (`opacity: 1`, `filter: none`). The founder portrait is included as supplied. Team photos use group/team photographs already present in the project library. Review captions and photo placement before publishing.

## Visual corrections in this revision
- Restored the original IWD event group photograph as the homepage hero background using the older gallery image already supplied.
- Homepage photo remains fully opaque (100% opacity); only a subtle text-contrast gradient is used.
- Removed the solid pink square behind the supplied logo by making the background transparent; no purple/pink logo tile is used.
- Retained the founder portrait and combined the existing older project photographs with the later uploaded activity and team photographs in the site image assets.


## Photo integration update
This build combines the existing website image assets with the 23-photo community image set already supplied for the project. The original homepage group photograph is used in the hero at full opacity; the founder portrait and transparent logo are retained. The 23 additional photographs appear in the community photo grid.

## Content sections added in this revision
The public site now includes dedicated sections for Field Work & Field Reports, Research & Findings, Success Stories, Newsletters & Publications, and News & Organisational Updates. The admin CMS has structured collections for Field Reports and Research. These sections use honest empty-state notices until real, approved submissions are entered; no fictional reports or research findings have been added. See CONTENT-MANAGEMENT-GUIDE.txt.
