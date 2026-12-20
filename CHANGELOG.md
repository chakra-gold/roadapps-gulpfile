# Changelog

All notable changes to this project are recorded here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). There are no tags in the repository; the version is
the one in `package.json`.

## [0.1.1] - 2014-07-25

### Added

- `gulpfile.js` with tasks to concatenate and minify vendor and app CSS and JS into `public/app`, build one versioned
  bundle per type with a copyright banner, watch the sources and clean the output.
- `package.json` with the Gulp 3 plugins (concat, uglify, cssmin, rename, insert, clean, util).
- Sample sources in `app/browser` and `public/prebuild`.
- README with usage.
- Initial commit with the MIT license and `.gitignore`.
