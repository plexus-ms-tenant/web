# Generated from plexus-ms/tooling, templates/app-nextjs.
# The app's image, the one directory its build leaves copied in as it is (PLX-App/Dockerfile), from the app's directory, which .dockerignore narrows to that directory; by hand, on Linux x64 at the repo root: `mise build <app>`, then `docker build --build-arg APP=<app> -f apps/<app>/Dockerfile apps/<app>`.
FROM node:24-slim@sha256:115c0283a4266dd3efe6c0cd3841738842d8fd66fb8b4fd2eebbaee2ff7d27b8
ARG APP
COPY --chown=node:node .next/standalone /repo
WORKDIR /repo/apps/${APP}
USER node
EXPOSE 3000
ENV NODE_ENV=production
ENV HOSTNAME=0.0.0.0
ENTRYPOINT ["node", "server.js"]
