# Portfolio site SOPs

Single-page portfolio for Naeem Ashraf: `index.html` plus media in `videos/` and `samples/`, and the owner's photo in `images/`. The video grid is built from `videos.json`, which the owner manages through `admin.html`. Meta Ads case studies are separate pages (`case-study-<n>.html`) linked from the Case Studies section of `index.html`. Their numbers come from the owner's Ads Manager reports; never change or add figures without the owner. Hosted on GitHub Pages from `main` at https://naeemdev8-dev.github.io/Naeem/. The repo is public.

Follow these on every update.

## Content rules

1. **Four brands only.** Daiichi Technologies, NS Japan Auto, Daiichi Marketing and Daiichi Real Estate are the only brands shown. The owner works at Daiichi Technologies and creates content for the other three (approved by the owner, December 2026). Case Study 3 still describes its client without a name.
2. **No other client names.** The one exception is the testimonial in rule 3.
3. **One testimonial only.** Muhammad Nadeem, Daiichi Technologies. Star ratings and a quote go on the page only when he has given them; until then the page shows just his name.
   The label of each sample in `videos.json` is its brand. The brand buttons above the samples are built from those labels, so spell them exactly as in rule 1. The spelling is "Nadeem", never "Naeem". Naeem Ashraf is the site owner, a different person.
4. **Nothing invented.** Do not write or add reviews, star ratings, results, numbers or client names unless the owner supplies them and approves them.
5. **Rules 1 and 2 cover everything public**, not just visible text: page text, captions, `<title>`, meta and `og:` tags, `aria-label`s, alt text, file names, commit messages, and this file and `README.md`. Do not name any other client here, even to ban them.

## Design

The site uses the approved Royal blue and white look: white page, pale blue panels, navy text, one royal blue accent (#1D4ED8). All colours are variables in `:root` at the top of each page, so change them there and nowhere else. The hero is a tilted 3D "control desk" with nine tiles (eight services and the owner), one of them a silent video loop (`images/hero-desk.mp4`). On phones the tiles show icons. The AI Workflow section is a "robot road": a robot hops along six steps (a vertical road on phones), 3 seconds each.

1. Animations must switch off under `prefers-reduced-motion`, and visitors in that mode must still get the full text.
2. Animations must not show like counts, view counts or other numbers, because of rule 4 above. The one exception is the campaign tile on the hero desk, which repeats the real figures from Case Study 3. If that case study changes, change the tile and `images/share.jpg` too.
3. `images/share.jpg` is the picture shown when the link is shared. Its address in the `og:image` tags must stay a full web address.

## Before every commit

1. Run `git pull`. Uploads from `admin.html` commit directly to `main`, so the local copy may be behind.
2. Read the changed text against the content rules, including anything new in `videos.json`.
3. Run `git status` and confirm only intended files are staged.
4. Confirm every `src`, `poster`, `file` and `poster` path in `index.html` and `videos.json` points to a tracked file, using a relative path and matching upper and lower case. GitHub Pages is case-sensitive and serves from `/Naeem/`.
5. `.gitignore` allows only `videos/daiichi-technologies.*` from `videos/`. Do not widen it or force-add other media from there without the owner's approval.

## Sample uploads

1. New videos and images go in `samples/` with generated names (`sample-<timestamp>`), because original file names may name a client. `admin.html` does this, so keep it if you change that page.
2. Commit messages from `admin.html` stay generic and never include sample titles.
3. `admin.html` holds no credentials. The owner's token stays in their browser. Never commit a token, and do not add third-party scripts or styles to that page.

## Publishing

1. Commit to `main` with a message that names no clients, then push.
2. Do not force-push or rewrite history without the owner's explicit approval.
3. Check the live URL and report what actually loaded. If Pages is not serving the change yet, say so.
