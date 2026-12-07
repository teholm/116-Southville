# 116 Southville Road - Southborough, MA

Website for the three-family apartment at 116 Southville Road, Southborough, MA 01772.

## Folder structure
```
index.html          the whole page (text, styles, and scripts)
images/
  property/         house, backyard, and map photos
  unit1/            Unit 1 photos
  unit2/            Unit 2 photos and floor plans
  unit3/            Unit 3 photos
  posters/          preview frames shown before a video plays
videos/
  unit3/            Unit 3 room videos
```

## Publish with GitHub Pages
1. Create a repository on GitHub and upload everything in this folder, keeping the folders as they are.
2. Go to Settings > Pages, choose "Deploy from a branch", pick `main` and `/ (root)`, then Save.
3. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

You can also open `index.html` directly in a browser to preview it on your computer.

## Changing photos and videos
- Replace a file in `images/` or `videos/` with a new one that has the same name and it updates automatically.
- To add or reorder rooms, open `index.html` and look in the `<script>` section:
  - `photos` lists each image file.
  - `V` lists each video and its poster image.
  - `units` lists the rooms shown for each apartment, in order.
- Keep photos under about 1,000 pixels wide and videos short and compressed so the page loads quickly.

## Availability and contact info
- In the `units` list, a unit with `a:1` shows as "Available now". All other units show as "Occupied".
- Email and phone are plain text near the bottom of `index.html`.

2026