# R57-T046 evidence

## Baseline

The assigned 22 - Follow Along Link Highlighter/index-START.html page contains its anchor content and an empty inline script. Playwright measured zero .highlight elements after hovering a body link, with no page errors. Its stylesheet already defines the .highlight appearance; the edited page now positions it to the rendered link. See baseline.json and results.json.

## Check

Run from the repository root after installing Playwright and Chromium:

~~~sh
npm install --no-save --package-lock=false playwright@1.62.1
npx playwright install chromium
node tests/course/r57-t046.mjs
~~~

The check starts an ephemeral local HTTP server, confirms its health endpoint, blocks requests outside localhost, and runs separate fresh browser contexts for the supported and unsupported feature paths. It checks the highlight's rendered dimensions and position, the visible fallback text, link availability, and unexpected page errors.
