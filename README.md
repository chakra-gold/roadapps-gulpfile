roadapps-gulpfile
================

This is basic gulpfile for Javascript/CSS used in some applications of the RoadApps platform.

## Recap (2014)

- The project is three commits from 25/07/2014: the initial commit (license and `.gitignore`), the gulpfile with
  sample sources (version 0.1.1) and a README update.
- **Status:** inactive, no commits since 25/07/2014. History in [`CHANGELOG.md`](CHANGELOG.md).

## Usage

```bash
$ npm i
$ gulp
```

*combine > minify > save*

All files are saved in: `public/app/{css/js}`.

## What the tasks do

- **Sources:** vendor CSS and JS in `public/prebuild/css` and `public/prebuild/js`; app CSS and JS in
  `app/browser/css` and `app/browser/js`.
- **`gulp` (default) / `gulp assets`:** concatenates vendor and app files, minifies each (`*.0.1.1.min.css`,
  `*.0.1.1.min.js`, with the version from `package.json`), then joins vendor and app into one bundle named after the
  package and version, with a copyright banner on top.
- **`gulp watch`:** reruns `assets` when the vendor CSS or any JS source changes (app CSS is not watched).
- **`gulp app-clean`:** removes the generated CSS and JS from `public/app`.
- The banner signature comes from the `BY` environment variable.

The gulpfile uses the Gulp 3 API (task dependencies as arrays) and the `package.json` pins Gulp `^3.8.6`, so it needs
the Gulp 3 CLI and a Node.js version that Gulp 3 still runs on.


MIT
