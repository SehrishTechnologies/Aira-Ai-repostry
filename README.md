# Aira AI

Aira AI is a mobile-first, installable Progressive Web App (PWA) starter for a personal AI companion.

## Current starter features
- Dark black-and-yellow interface
- Responsive chat screen
- Basic local replies that work offline
- Browser text-to-speech for replies
- Browser speech recognition when supported
- Service-worker caching for the app shell

## Run it
This is a static web app; no build tools are required.
1. Enable GitHub Pages for this repository, or host the files on an HTTPS static host.
2. Open the site in Chrome on Android.
3. Use the browser menu and choose Add to Home screen / Install app if available.
4. Allow microphone access to try voice input.

For local testing, use a local web server rather than opening index.html as a file. Microphone and service-worker features generally require HTTPS or localhost.

## Security note
The current version uses offline sample replies only. It does not connect to a real language model yet. The next phase should add a small backend that keeps any AI-provider API key on the server. Never put private API keys in app.js, HTML, or any public repository.

## Roadmap
1. Secure backend and real AI chat
2. Better Urdu/Roman Urdu language handling and voice selection
3. User-controlled memory
4. Optional integrations, with permission before actions

Project status: Starter build 0.1 — foundation only; not yet a full AI assistant.
