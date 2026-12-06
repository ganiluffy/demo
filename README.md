# demo-site

A standalone static page: the demo video of the running Bhatti console, plus
the claim, the models, the sources and the limitations. It has no build step,
no framework and no server — four files that can be served from anywhere.

```
index.html          the page
bhatti-demo.mp4     3:59, 1920x1080, no audio, captions burned in
demo-poster.jpg     first frame shown before play
architecture.svg    linked from the footer
```

## Deploying it to Vercel

From inside this directory:

```
npm i -g vercel
vercel --prod
```

Answer the prompts, and set the scope to your own account. Vercel treats a
directory with an `index.html` and no framework as a static site, which is
exactly what this is — there is nothing to configure.

Deploying from the GitHub integration instead works too, but needs the repo
pushed first, and needs **Root Directory** set to `docs/demo-site` in the
project settings, otherwise Vercel builds the repository root and finds no
site.

**Check Deployment Protection afterwards.** If it is on, the URL asks for a
login and a judge sees a sign-in wall rather than the demo. Project Settings →
Deployment Protection → Disabled → Save → redeploy. Then open the URL in a
private window, which is the only way to see what someone else sees.

## Replacing the local video with a hosted one

The page plays `bhatti-demo.mp4` from this folder by default, so it works
standing alone. A 6 MB file has to download in full before it plays; a hosted
copy streams instead. To switch, find this near the bottom of `index.html`:

```js
const VIDEO_URL = "";
```

and put a YouTube or Drive link between the quotes. It handles `watch?v=`,
`youtu.be/` and Drive `/file/d/` links. Anything else it does not recognise is
offered as a plain link rather than guessed at, because a wrong embed URL
renders as an empty black box with no error.

## The drawing is a copy

`architecture.svg` here is a byte-for-byte copy of `docs/architecture.svg`.
A relative link out of the deploy root would 404, so the file has to live in
this folder. `test_the_deployed_demo_site_carries_the_same_drawing` fails if
the two ever diverge — every other number in this repository that lived in two
places has drifted at least once.

## Regenerating the video

The recording is produced by driving a real browser against a running console,
not assembled from screenshots. The script is not committed: it depends on
Playwright, and `package.json` deliberately says Node is needed only for the
deck. To rebuild it, run `python run.py api`, then drive
`http://127.0.0.1:8000` with Playwright, clicking each `.navitem[data-view]`
in turn and waiting out the 420 ms KPI count-up before each hold.
