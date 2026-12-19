# NOVA X

NOVA X is a minimal, iPhone-first web IDE delivered as an installable Progressive Web App.

## Current capabilities
- Mobile-first workspace and code editor
- Local project and file management
- Browser JavaScript console
- Local persistence and project export
- GitHub repository workflow entry point

## Build status
Cloud compilation and Apple code signing are not configured yet. iOS and macOS app builds require a remote macOS/Xcode build environment and valid Apple signing credentials. The iPhone PWA itself cannot run Xcode or produce a signed IPA locally.

## Run locally
Open `index.html` in a modern browser, or serve this directory over HTTPS to enable installation and offline support.


## NOVA AI Agent

The optional coding assistant is provided by `ai-worker.js`. Deploy that file as a Cloudflare Worker, then open Workers & Pages → your Worker → Settings → Bindings and add a Workers AI binding named `AI`. In the Worker settings, use the model `@cf/meta/llama-3.1-8b-instruct-fast` as configured in the source. Paste the deployed Worker URL in NOVA X → AI. The IDE sends the active project files to the Worker as context. The starter endpoint is public and intended for personal testing only; enable rate limiting or add authentication before sharing it. Cloudflare plan limits and model availability apply, so free usage is not unlimited.
