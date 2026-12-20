# JARVIS V1 — Starter Prototype

A lightweight Android + Windows browser prototype. No paid API key and no build tools required.

## Included in V1
- Futuristic responsive dashboard
- Clock and date
- Typed commands
- Browser speech input where supported
- Spoken replies using browser text-to-speech
- Local task list saved in the current browser
- PWA manifest and basic service worker

## Important limitations
This is a command-based prototype, not yet a general AI model. Voice recognition support varies by browser/device and may require internet. Tasks are stored separately on each device and do not sync. It does not control Android or Windows system functions yet.

## Run it
For a quick preview, open `index.html` in a modern browser. Some browsers restrict microphone and PWA features on local files.

For full voice/PWA features, serve the folder over HTTPS or localhost:
- On Windows with Python installed, open Command Prompt in this folder and run:
  `python -m http.server 8000`
- On the same PC, open `http://localhost:8000`
- On Android, use a secure HTTPS host to access the app. `localhost` on the phone refers to the phone itself, not your PC.

To install:
- Android: open the HTTPS site in Chrome → menu → Add to Home screen / Install app.
- Windows: open the HTTPS site in Edge or Chrome → install icon/menu → Install app.

## Roadmap
1. V1 core interface and commands (included)
2. AI backend with a secure server-side API connector or local model
3. Android companion integration and permission-based actions
4. Windows companion service with allowlisted commands and confirmation prompts
5. Cross-device sync, memory, vision, wake-word and smart-home integrations

## Safety
Do not expose API keys in browser JavaScript. Keep future PC actions allowlisted and require confirmation for deleting files, sending messages, purchases, or other consequential actions.
