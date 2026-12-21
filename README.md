# SHADOW CITY website

One page. The hero is your own street art. The download button always serves the newest
build, and the version, the date, the size and the "what's new" line fill themselves in
from the newest GitHub release. Publishing a build never means editing the page.

## What is in this folder

- `index.html` the whole page, styles and script inside
- `assets/` the street art in three composed crops (phone, tablet, desktop) plus the full plate for the footer, the two fonts, the icons and the share image
- `release.json` fallback version info, used only before GitHub answers
- `.nojekyll` stops GitHub from running Jekyll over the files

Every file is local. The page makes no request to any font service or image host.

## Put it live, once, about ten minutes

1. **GitHub account** at `github.com/signup`. Skip this if you already have one.
2. **New repository** at `github.com/new`. Name it `shadowcity`. Choose **Public**.
   Do not tick "Add a README". Create it.
3. **Upload the files.** On the empty repo page click "uploading an existing file",
   then drag everything inside this folder: `index.html`, `assets`, `release.json`
   and `.nojekyll`. Commit.
4. **Turn on Pages.** Settings, then Pages. Source: "Deploy from a branch".
   Branch: `main`. Folder: `/ (root)`. Save.
5. **Wait a minute, then reload that page.** Your address is
   `https://YOURNAME.github.io/shadowcity/`

If `.nojekyll` will not upload (some uploaders hide dot files), skip it. The site works
without it. It only matters if a file name ever starts with an underscore.

## Publish a build, every time after that

1. Releases, then **Draft a new release**
2. Tag `v0.1` (next time `v0.2`), any title you like
3. Description: one line for the "what's new" strip on the page
4. Attach `shadowcity.apk`
5. **Publish release**

The page then shows the new version, the date, the size and that line, and the button
downloads the attached APK. Nothing to edit, nothing to rebuild, no page to upload again.

**Always name the file `shadowcity.apk`.** The button points at
`releases/latest/download/shadowcity.apk`, which always serves the newest release that
carries a file by that name. That link never changes, so it is safe to share directly.

## The repository is public. Keep the game project out of it.

The repo holds the website only. Keep the Godot project on your own machine, in its own
folder or a private repo. What the public repo holds is the page and the APK, and the APK
is what you are giving away anyway.

If you ever want the site repo private too, GitHub Pages for private repos needs a paid
plan. There is no free way around that on GitHub.

## Check it locally first, optional

```
cd into this folder
python3 -m http.server 8000
```
Then open `http://localhost:8000`. Without a server the download button has nothing to
point at, because the page reads its release info over HTTP.

## If you want a different download link

Put it in `release.json` as `"url"`. The page uses that instead of GitHub. The `"repo"`
field pins `owner/name` if the site is ever hosted somewhere other than `github.io`.

## The share image

`assets/og.jpg` is what appears when the link is pasted into WhatsApp or anywhere else
that previews links. Some previewers want a full address for it. Once you know your final
URL, open `index.html`, find the line with `og:image` and put your address in front of
`assets/og.jpg`.
