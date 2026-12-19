# Sound by sound

English pronunciation practice, sound by sound — American and British English.

Plain static website: no build step, no server code. Upload this folder to any static host
(Netlify, GitHub Pages, Vercel, Cloudflare Pages) and open it on phone or computer.
It must be served over https for the microphone, recording and offline mode to work.

Files
- index.html — the whole app
- manifest.webmanifest, sw.js, icons — "Add to Home Screen" and offline support

Data: American pronunciations from the CMU Pronouncing Dictionary (BSD), British from Britfone (MIT).
Recordings and transcripts stay in the visitor's own browser.
