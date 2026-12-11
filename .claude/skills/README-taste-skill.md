# design-taste-frontend (taste-skill)

The `design-taste-frontend/` folder is copied from https://github.com/Leonxlnx/taste-skill
(`skills/taste-skill`), commit 952435f, under the MIT License
(see `LICENSE-taste-skill`). Bundled photos, icons and other assets keep the licences and
credits listed in their own files inside that folder.

Needs Node 22+ and Chrome/Chromium. While the skill is active it registers a Stop hook that runs
`scripts/gate.mjs`, which checks a page the skill built (it does nothing unless a
`.taste-skill/build.json` exists). Its scripts fetch licensed icons from cdn.jsdelivr.net and
photos from Wikimedia Commons / picsum.photos.
