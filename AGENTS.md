# Portfolio frontend (portfolio-web)

Requirements live in `docs/BRD.md`. Read it before planning. Do not add features outside its scope.

## Stack
React, Vite, TypeScript, Tailwind v4, React Router, Zustand, React Three Fiber, drei, @react-three/rapier. Icons: lucide-react, plus react-icons for brand logos only. Deployed on Vercel.

This stack replaces the Astro stack written in `docs/BRD.md`.

## How to work
- Follow `docs/WORKFLOW.md`, ONE step at a time. Plan first, wait for my approval, then code.
- After each step, run `npm run build` and tell me how to test it manually.
- Do not start the next step until I confirm the current one works.
- Ask before adding a library that the BRD does not mention.
- Explain things to me in Egyptian Arabic. Code and comments in English.

## Rules
- Quick View must not load any Three.js code. Load the game route with `React.lazy`.
- Game Mode loads only when the visitor chooses it. If WebGL fails, fall back to Quick View.
- API base URL and Turnstile site key come from env variables (`VITE_API_URL`, `VITE_TURNSTILE_SITE_KEY`).
- If the API is down, show a message with a retry button. The page and the game keep working.
- Use only the colors and fonts in the BRD. No GTA assets, names, or look-alikes.
- Check the license of every model before adding it.
