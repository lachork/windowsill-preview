# Windowsill Preview

Test builds of open Windowsill pull requests, installed on an iPhone as a second app ("WS Preview"):
https://lachork.github.io/windowsill-preview/

The workflow in `.github/workflows/deploy.yml` reads lachork/windowsill-plant-app (never writes to it) and
deploys only this site. Which PR it shows:

- Add the label `preview` to a PR: within 10 minutes the newest-updated labeled PR shows here, with new commits.
- Or Actions → Deploy preview → Run workflow with a PR number (empty box = back to the label rule).

How the build is kept apart from the live app: see `preview/README.md` in windowsill-plant-app.
