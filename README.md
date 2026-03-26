# Reflexion Partner Alignment Engine v2

This is a single-file static web app.

## What it does
- captures each partner's independent response
- forces trade-offs instead of only collecting broad reflection
- separates belief from commitment
- exports each response as JSON
- imports multiple JSON files into a local dashboard
- works on GitHub Pages or by opening the HTML file directly in a browser

## Suggested use
1. Put the HTML file on GitHub Pages or share the HTML file directly.
2. Each partner fills the form and clicks **Export response JSON**.
3. Collect the JSON files.
4. Open the app, go to **Dashboard**, and import all response files.
5. Use the consensus, friction, and key bet sections to run the alignment discussion.

## Files
- `reflexion_partner_alignment_engine_v2.html` — the app
- exported response JSON files — one per respondent
- exported dashboard summary markdown — optional synthesis output

## GitHub Pages
You can publish this by pushing the HTML file into a repository and enabling GitHub Pages.
If you want a cleaner URL, rename the file to `index.html`.

## Important limitation
This version does **not** use a shared backend. The dashboard becomes useful by importing the exported JSON response files.
