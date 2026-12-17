# 3.5D Foyer · Demo showcases

A static site for GitHub Pages, made to sit in its own tab on the 3.5D Foyer Google Site.

## What's inside

```
index.html                  Landing page: robot concierge + the four lobbies
assets/                     Shared styles, lobby images, robot images
showcase/telco/index.html   Telco Company (sample store "Pulse Lane Mobile"): Levels 1–4 (ready)
showcase/telco/level1-4.*   Telco Level 1 floorplan, Level 2 animated, Level 3 3D, Level 4 concept image
showcase/dental/index.html  Dental Clinic (sample clinic "Mintleaf Dental Studio"): Levels 1–4 (ready)
showcase/dental/level1-4.*  Dental Level 1 floorplan, Level 2 animated, Level 3 3D, Level 4 concept image
showcase/mechanic/index.html Mechanic Workshop (sample workshop "Torque Lane Auto"): Levels 1–4 (ready)
showcase/mechanic/level1-4.* Mechanic Level 1 floorplan, Level 2 animated, Level 3 3D, Level 4 concept image
showcase/cafe/index.html    Harbour Lane Café: Levels 1–4 (ready)
showcase/cafe/level1.html   Level 1 Interactive (clickable floorplan)
showcase/cafe/level2.html   Level 2 Enhanced (animated, optional sound)
showcase/cafe/level3.html   Level 3 Immersive (3D, loads three.js from cdn.jsdelivr.net)
showcase/cafe/level4.html   Level 4 Shared (concept image)
build.py                    Regenerates index.html and the showcase hubs (python3 build.py)
```

## 1. Before publishing

The website links in every demo already point to https://sites.google.com/view/35dfoyer-demo/welcome.
To change it later, edit `WEBSITE_URL` near the top of the script in each `level1.html`, `level2.html` and `level3.html`.

The same files work on GitHub Pages or on your own Linux hosting: upload the whole folder as it is.

## 2. Publish on GitHub Pages

1. Create a new public repository on GitHub, for example `foyer-demos`.
2. Upload every file and folder from this package (keep the folder structure).
3. In the repository: **Settings › Pages › Build and deployment** → Source: *Deploy from a branch*,
   Branch: `main`, folder `/ (root)` → Save.
4. After a minute the site is live at `https://<your-username>.github.io/foyer-demos/`.

## 3. Add it as a tab on Google Sites

1. In Google Sites, open **Pages** and add a new page, for example *Demo showcases*.
2. On that page: **Insert › Embed › By URL**, paste the GitHub Pages address, and choose *Whole page*.
3. Drag the embed box to full width and make it tall (the landing page is about 2,900 px tall on desktop).
4. Publish the Site.

Visitors can move between showcases inside the tab. Every page has a **Full screen ↗** link that
opens it in a new browser tab, which is best for the Level 3 3D café.

## Adding the next showcases

Build each new level as its own file in that business's folder (for example
`showcase/dental/level1.html`), then in `build.py` set that business's `live=True`
(or extend it per level) and run `python3 build.py`.

## Contact Us form (Book a discovery workshop)

`contact.html` sends each request by email to 35dfoyer@gmail.com through FormSubmit (formsubmit.co), a free form-to-email service.
After you upload it, send one test request yourself: FormSubmit emails 35dfoyer@gmail.com an activation link first, and
requests are delivered only after that link is clicked. Visitors then see `thanks.html`.

Live address for the Google Sites "Book a discovery workshop" button: https://35dfoyer-eng.github.io/Demo/contact.html
