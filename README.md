# The website for Just Notes and Pilcrow

Address: https://wanderingbread0.github.io/notes/

Plain HTML and CSS. There is no build step: what is in this folder is what people see. Edit a file, push it, and GitHub shows the new version a minute or so later.

## What is where

| File | What it is |
|---|---|
| `index.html` | The home page: both apps, the comparison, the questions |
| `just-notes/index.html` | The page about Just Notes |
| `pilcrow/index.html` | The page about Pilcrow |
| `just-notes/privacy/index.html` | Privacy policy. This address is built into the app and is needed for Google Play, so don't move it |
| `pilcrow/privacy/index.html` | Privacy policy. Google Play needs it, and Pilcrow links to this address from version 0.3.0 on, so don't move it |
| `404.html` | Shown for addresses that don't exist. The only page whose links start with `/notes/` |
| `assets/site.css` | The look of every page |
| `assets/shots/` | Screenshots. The pages use these small `.webp` files; the `.png` originals stay on the PC (see `.gitignore`) |
| `assets/og.png` | The picture people see when they share a link |
| `assets/*.svg`, `*-32.png`, `*-180.png` | Icons for browser tabs and phone home screens |
| `assets/fonts/` | Two typefaces, Linux Libertine and Linux Biolinum, cut down to what the site needs (the italic one holds only the "&" of the header). `OFL.txt` is their license and has to stay next to them |
| `robots.txt`, `sitemap.xml` | For search engines |
| `.nojekyll` | Tells GitHub to publish the files as they are |

## When the apps can be downloaded

Search all files for `CHANGE WHEN`. The places are:

Pilcrow for Windows and Linux has been there since 29 December 2026 (a release of this repository, tag `pilcrow-v0.4.1`). With a new version, change the number and the two links in `pilcrow/index.html`, "Try it".

1. `index.html`, near the top.
2. `index.html`, questions: "When can I download them?" and "What will they cost?"
3. `index.html`, comparison: the rows "Can you get it today?" and "Price".
4. `just-notes/index.html` and `pilcrow/index.html`, near the top.

If only one of the two apps can be downloaded, change only its half.

## When something in the apps changes

The site only says what was true in the code on 22 December 2026 (Just Notes 0.1.0, Pilcrow 0.3.0), and the downloads as of 30 December 2026 (Just Notes 0.1.1, Pilcrow 0.4.1). Change the text when one of these changes:

- Pilcrow can sync between devices: home page (comparison and questions), Pilcrow page ("What it does not do"), Pilcrow privacy policy.
- An app starts to send or collect anything, asks for a new permission, or gets accounts: privacy policy first, with a new date, then the rest.
- Pilcrow gets an outside security check, or the source code becomes public: home page (comparison), Pilcrow page ("Nobody outside has checked it").
- Windows Hello is tried and unlocks Pilcrow: Pilcrow page ("It locks itself") says fingerprint only for Android.
- More goes into a backup, or an export takes files or the trash along: Pilcrow page ("If you forget your password", "Moving in and out", "Not everything is in a backup").
- Copied passwords are cleared reliably, or notes pinned to the home screen hide their title: Pilcrow page ("Not encrypted"), Pilcrow privacy policy.
- Pilcrow locks itself on a phone while it is in the background: Pilcrow page ("It locks itself", "How it works underneath").
- The copy on someone's own server can be opened on another device: Pilcrow privacy policy ("Your own server", "Your own network").
- An iPhone, Mac or web version comes out: home page (comparison), both app pages.

The facts about Simplenote and Standard Notes were checked on 22 December 2026. When you check them again, change that date in `index.html` (twice in the comparison) and in `pilcrow/index.html` (once).

## New screenshots

Keep the names and sizes: phones 720 x 1558, windows 1600 x 1047, saved as `.webp`. If a different note is open in the picture, change the `alt` text in the page too.

## Contact

The pages send people to https://github.com/WanderingBread0/notes/issues. That works once the repository `notes` is public and Issues are switched on in its settings.
