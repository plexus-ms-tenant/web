---
templates: [stack]
profile: stateless
---

- A stack: `compose.yaml` is every service it runs, in each of its environments, and is its own since `plx new` rendered it once; `plx update` touches neither file.
- Its name is its directory's under `stacks/`, or at `stack/` the repo's, the `repo` of the root marker.
- An app joins it by a service whose image is `<registry>/<owner>/<app>:${PLEXUS_TAG:?set by the deploy}`, which loads `.env` and `.env.secret` (optional) and declares a healthcheck; one service of the stack publishes `PLEXUS_LOOPBACK_PORT`.
- A second stack in the repo moves `stack/` to `stacks/<repo>/` and is created beside it with `plx new stacks/<stack> stack -a apps=<app>`.
