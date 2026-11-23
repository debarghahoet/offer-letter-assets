# offer-letter-assets

The images used in House of EdTech's offer email. This repo is **public** and served by GitHub Pages, so Gmail, Outlook and phone mail apps can load the images when a candidate opens the email.

The Offer Email Builder (a separate, private repo) puts the address of this folder in front of each file name. That address is the **Image base URL** in the builder's Admin page:

- `https://debarghahoet.github.io/offer-letter-assets/`

Don't add a custom domain in **Settings > Pages** without a developer. It changes the address that every sent email uses.

## The one rule: never rename, move or delete a published file

Every offer email already sent loads its images from here, forever. If a file disappears or changes name, those emails show broken images.

- Don't rename, move or delete any file.
- Don't replace a file with a different picture under the same name. Old emails would suddenly show the new picture.
- Don't make this repo private, and don't rename or delete the repo.
- To change an image, **add a new file with a new name** (for example `ms-award-colour-v2.jpg`) and point the template at it.

This applies to the older images too (see **Older images** below). Emails sent before the builder existed load them.

## How to add a new image

1. Name it in lower case with dashes, and make the name new: `icon-youtube.png`, `ms-new-client-colour.jpg`. Add `-v2`, `-v3` for a new version of an existing picture.
2. Keep it small: under about 60 KB. Match the size of the existing files of the same kind (icons 80×80 px PNG, founder photos 160×160 px PNG, logo 560×101 px PNG, milestone photos 520×347 px JPG). They are about twice the size shown in the email, so they stay sharp on phones.
3. On GitHub: open this repo, click **Add file > Upload files**, drop the file, and click **Commit changes** on `main`.
4. Wait a minute or two, then open `<Image base URL><file name>` in a browser to check it loads.
5. Ask a developer to use the new name in `template/offer-email.html` in the builder repo (that's a template change: new version and changelog line).

## Files and where they appear in the email

| File | Where it's used | Shown at |
| --- | --- | --- |
| `hoet-logo-white-transparent.png` | House of EdTech logo in the black header | 180×32 |
| `avatar-goenka-colour.png` | Founder photo: Aditya Goenka (links to his LinkedIn) | 44×44 |
| `avatar-kachave-colour.png` | Founder photo: Aditya Kachave (links to his LinkedIn) | 44×44 |
| `icon-linkedin.png` | "Stay Connected" button: LinkedIn | 32×32 |
| `icon-facebook.png` | "Stay Connected" button: Facebook | 32×32 |
| `icon-instagram.png` | "Stay Connected" button: Instagram | 32×32 |
| `icon-website.png` | "Stay Connected" button: official website | 32×32 |
| `icon-careers.png` | "Stay Connected" button: careers page | 32×32 |
| `ms-google-cloud-colour.jpg` | Milestone card: be10X at Google for the Google Cloud partnership | 256×171 |
| `ms-jiohotstar-colour.jpg` | Milestone card: be10X learners in "Bharat of My Dreams" (JioHotstar) | 256×171 |
| `ms-award-colour.jpg` | Milestone card: Excellence in AI-Powered Education award | 256×171 |
| `ms-afghanistan-cricket-board-colour.jpg` | Milestone card: Afghanistan and India captains with the trophy | 256×171 |
| `ms-indian-navy-colour.jpg` | Milestone card: Indian Navy officers after the be10X AI training | 256×171 |
| `ms-coca-cola-colour.jpg` | Milestone card: be10X team at the Coca-Cola AI session | 256×171 |
| `ms-rotary-colour.jpg` | Milestone card: AI Masterclass with Rotary Ahmedabad | 256×171 |
| `ms-assam-colour.jpg` | Milestone card: ₹10 lakh for Assam flood relief | 256×171 |
| `ms-bihar-colour.jpg` | Milestone card: ₹10 lakh for Bihar flood relief | 256×171 |
| `ms-stage-colour.jpg` | Milestone card: Boman Irani, Ashneer Grover & Imtiaz Ali on our stage | 256×171 |

That's 18 files: 1 logo, 2 founder photos, 5 icons, 10 milestone photos.

## Older images

These 11 files came before the builder. The current template doesn't use them, but offer emails sent earlier do. **Keep them, unchanged:**

`hoet-logo-white.png`, `hoet-logo-black.png`, `be10x-logo-white.png`, `founder-aditya-goenka.jpg`, `founder-aditya-kachave.jpg`, `ms-google-cloud.jpg`, `ms-jiohotstar.jpg`, `ms-award.jpg`, `ms-afghanistan-cricket-board.jpg`, `ms-indian-navy.jpg`, `ms-coca-cola.jpg`

## Other files

- `.nojekyll` tells GitHub Pages to serve the files as they are, without running Jekyll. Leave it.
