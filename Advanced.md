# Development

To develop the web player or Iris, you need to run it from a local directory that you can manage. You will also need to recompile the code once you've made your changes.

1. Remove previous installations of Iris (eg `pip uninstall Mopidy-Iris`)
2. Clone this repository `git clone git@github.com:antoniooodev/SavorSound.git` to your local system
3. Install [Node.js](https://nodejs.org/en) and [NPM](https://www.npmjs.com/)
4. Install all dependencies `npm install`
5. Compile Iris `npm run build:dev` (and `npm run build:prod` for final minified code). You can watch for file changes by running `npm run watch:dev` instead to auto-build (you then just need to refresh the browser to load recompiled code).
6. Install Iris in develop mode `python ./setup.py develop`
7. Run Mopidy `mopidy`