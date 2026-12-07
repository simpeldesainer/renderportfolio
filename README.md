# Studio portfolio

## Folder
    index.html          the website; the project list is at the top of <body>
    projects/project1/  1.jpg (cover), 2.jpg, 3.jpg, 4.jpg
    logo.png            your logo (add this yourself)
    .nojekyll           hidden file, keep it

## Edit
1. Open index.html in VS Code or any plain text editor.
2. Search for EDIT YOUR PROJECTS HERE.
3. Change name, address, date, description, specs.
4. Save, then double-click index.html to preview.

## Photos
- JPEG, named 1.jpg, 2.jpg, 3.jpg ... with no gaps. 1.jpg is the cover.
- Lowercase `.jpg` only (not `.JPG` or `.jpeg`): GitHub Pages is case-sensitive.
- 16:9 or 4:3, about 2000 px wide, ideally under 500 KB each.
- No count needed: the site finds 1, 2, 3 ... by itself and stops at the first missing number.

## Logo
Save your logo as `logo.png` (lowercase) next to index.html. A transparent
background works best. It shows at the top left; without it the studio name
shows instead. To resize, search for LOGO SIZE in index.html.

## Replaced a photo but the old one still shows
Raise PHOTO_VERSION at the top of the project list, push, then press Ctrl+F5.

## Order
Projects are sorted automatically, newest `date:` first (e.g. "2026", "March 2026", "03/2026"). Same date keeps the block order.

## Main page
- Two photos per row; wide and narrow alternate. Order of blocks = order on page.
- `1.jpg` is cropped to fill its tile, so keep the subject centred. Use about 2400 px wide.
- Captions: name, client (or type), address.
- Menu: All, Interior, Architecture, Commercial. Each project's `category:` decides where it appears.
- Menu "Contact us" appears when CONTACT_LINK is filled in.

## Colours and fonts
Search COLOURS + FONTS in index.html: navy background, gold text, white card, Cormorant Garamond headings, Inter small text.

## Watermark
Set in the WATERMARK block at the top of the project list in index.html: text, position, opacity, size.
For your own mark, save a transparent PNG as `watermark.png` next to index.html (white or light works best).
`on: false` turns it off. It is added when the page loads, so your original files stay clean.

## Number of projects
30 slots are ready (project1 to project30). Fewer than 30 is fine: delete the blocks you do not need.
More than 30 also works: copy a block and add a folder.

## Add a project
Copy one `{ ... },` block, give it a new `folder:` (lowercase, no spaces),
and create the matching folder in projects/.

## Publish to GitHub Pages
Create an empty repository on GitHub (public, if you are on the free plan), then in this folder:

    git init
    git add .
    git commit -m "Portfolio"
    git branch -M main
    git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
    git push -u origin main

On GitHub: Settings > Pages > Source "Deploy from a branch" > main, / (root) > Save.
The site appears at https://YOUR-USERNAME.github.io/YOUR-REPO/

Later updates:

    git add .
    git commit -m "Update projects"
    git push

Everything on the published site is public, so only add photos and addresses
your clients are happy to show.
