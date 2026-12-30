# Personal website

Static site built with [blood-web](https://github.com/anomalyco/blood-web).
The compiler version (Blood 0.0.26) and framework revision are pinned in
`package.blood`. Install [Blood](https://github.com/anomalyco/blood/releases/tag/v0.0.26)
and Clang 16 or newer.

```sh
blood pkg fetch
blood run
python3 -m http.server 4173 --bind 127.0.0.1 --directory dist
```

Visit <http://127.0.0.1:4173>. Edit `src/main.blood` for pages and `src/site.css`
for styles. Run `blood run` after edits,
or use [watchexec](https://github.com/watchexec/watchexec) in a second terminal
to rebuild on save:

```sh
watchexec -w src -w package.blood -w package.lock -- blood run
```

Refresh the browser to see changes.

## Deploy to kiahjh.com

Build locally and publish the static files to the `personal-website` project.
From a clean checkout with the Vercel CLI signed in:

```sh
blood pkg fetch
blood --frozen run
mkdir -p target/deploy
vercel link --cwd target/deploy --scope kiahjh-projects --project personal-website --yes
cp -R dist/index.html dist/robots.txt dist/assets dist/fonts dist/kiah.svg dist/favicon.ico target/deploy/
vercel deploy --cwd target/deploy --prod
```

Git pushes alone do not deploy the site.
