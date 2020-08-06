The following highlights key files and folders you're likely to use in chromeOS.dev's folder structure, with explanations following.

```
.
├── functions
├── lib
│   ├── collections
│   ├── filters
│   ├── gulp
│   ├── helpers
│   ├── linting
│   │   └── schemas
│   ├── markdown
│   └── transforms
├── pages
│   ├── _data
│   ├── _generated
│   │   └── _components
│   └── {{langcode}}
│       ├── {{langcode}}.11tydata.js
│       └── _data
├── src
│   ├── fonts
│   ├── images
│   ├── js
│   │   ├── animation
│   │   ├── components
│   │   ├── lib
│   │   ├── worklets
│   │   ├── main.js
│   │   └── search-worker.js
│   ├── sass
│   │   ├── components
│   │   ├── globals
│   │   │   └── extends
│   │   ├── layouts
│   │   └── style.scss
│   ├── videos
│   ├── manifest.json
│   └── sw.json
├── templates
│   ├── _components
│   └── _layouts
├── tests
│   ├── fixture
│   ├── helpers
│   └── {{tests}}
├── .eleventy.js
├── gulpfile.js
├── package.json
├── rollup.config.js
└── rollup.sw.js
```

<!-- TOC -->

1. [functions](#functions)
2. [lib](#lib)
3. [pages](#pages)
4. [src](#src)
5. [templates](#templates)
6. [tests](#tests)
7. [Config files](#config-files)

<!-- /TOC -->

## functions

The `functions` folder is home to our Firebase function code.

## lib

The `lib` folder contains scripts that get used as part of our build process. Files in the `collections`, `filters`, and `transforms` folders are automatically found and included in our Eleventy build process. The `markdown` folder includes our Markdown compiling configuration and project-specific plugins, the `helpers` folder contains shared functionality across our build process, and the `linting` folder contains linting helpers, especially for our Markdown and Schema linting.

## pages

The `pages` directory is where content for the site is stored. The `_data` directory is where [global data files](https://www.11ty.dev/docs/data-global/) are stored. The `_generated` folder contains templates that get output multiple times based on variables using Eleventy's [pagination](https://www.11ty.dev/docs/pagination/) functionality. This is especially used for generating localized versions of generic and data-drive pages (as opposed to content-drive pages) and shared components (in the `_components` folder) like the global header and footer

In addition to those two folders, there are folders named after [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) (such as `en` and `es`). These folders contain the internationalized content for that given language code. Each of these folders (in the tree named as `{{langcode}}`) _must_ have a `_data` folder and corresponding `{{langcode}}.11tydata.js` file in order internationalization to properly work.

## src

The `src` folder contains images, videos, and other non-content assets (like fonts, browser JavaScript, and Sass) for the site. Important to call out is `manifest.json` which is the site's [web app manifest](https://web.dev/add-manifest/), `sw.js` which is the Service Worker, `js/main.js` which is the main JavaScript entry point for the site, `js/search-worker.js` which a [web worker](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API) for offline search, and `sass/style.scss` which is the main Sass entry point for the site.

In `src/js`, the `animations` folder holds [Lottie](https://airbnb.io/lottie/#/) animation information, the `components` folder holds browser JavaScript components, the `lib` folder holds helpers to use across browser JavaScript, and the `worklets` folder holds worklets, like those used in the [CSS Paint API](https://developers.google.com/web/updates/2018/01/paintapi).

In `src/sass`, the `components` folder holds individual component styling, the `globals` folder holds Sass shared across all files (but shouldn't write any CSS itself), and the `layouts` folder holds styling for individual layouts. Components and layouts should match their corresponding templates

## templates

The `templates` folder contains [Nunjucks](https://mozilla.github.io/nunjucks/) templates used throughout the site; either components in the `_components` folder (called `includes` in Eleventy documentation) or layouts in the `_layouts` folder. See [Eleventy's Nunjucks documentation](https://www.11ty.dev/docs/languages/nunjucks/) for more information on how they work together.

## tests

The `tests` folder contains tests and test helpers. The `fixture` folder contains test fixtures to use throughout testing, the `helpers` folder contains code to help when testing. Other folders in the `tests` directory are for grouping of like tests together and are not significant to the overall test hierarchy.

## Config files

Build system config files, `.eleventy.js`, `gulpfile.js`, `rollup.config.js` (for standard JavaScript compiling), and `rollup.sw.js` (for Service Worker compiling), all largely pull from the [static site scaffold module](https://github.com/chromeos/static-site-scaffold-modules/tree/master/modules/static-site-scaffold), although you'll see there are local overrides from what's shipped there.
