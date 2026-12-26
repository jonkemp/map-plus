# Working on map-plus

The CommonJS entry point is `index.js`. The separate package-utils repository can regenerate this file from `lib/map.js`. Compare upstream behavior before regenerating so local changes survive.

Test both array-like inputs and keyed objects. Check the callback context, key and collection arguments, and verify output order for object inputs.

## Verification

Use Node 24 for local checks. From the repository root, run `npm ci`, then `npm run lint` and `npm test`. Allow Puppeteer to install Chrome during setup or set `PUPPETEER_EXECUTABLE_PATH` to a compatible browser.

`npm test` builds `umd/index.js` with Rollup, then serves `test.html` on port 8080 through `test-runner.mjs`. Keep that port free. Add browser Mocha cases in `test.js` and rerun the build after source changes.
