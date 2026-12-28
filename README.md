# Bellwork

A free kettlebell workout planner and interval timer that runs entirely in the browser. No account and no backend.

**Live:** [bellwork.sfalter.de](https://bellwork.sfalter.de)

## Features

- **45 animated exercises.** A 3D stick figure demonstrates each movement, with front and side views in the exercise guide.
- **Two workout formats.** Fixed rounds with rest after every exercise, or AMRAP (as many rounds as possible) against a time cap.
- **Configurable plans.** Set reps or time, weight and rest per exercise. Single-side moves automatically run right, then left.
- **Grip variants.** Many exercises can be switched between one-arm, two-hand and double-kettlebell versions.
- **Guided training.** Voice cues, countdown beeps and a screen wake lock where the browser supports it.
- **Workout history.** Past sessions and AMRAP personal bests.
- **Sharing without a server.** Plans are encoded in a link or QR code that can be opened on another device.
- **Installable and offline-capable.** The app at `/app/` is a PWA with its own service worker.

## Tech stack

[Next.js](https://nextjs.org) 16 (App Router, static export), React 19, TypeScript, Tailwind CSS 4 and Vitest.

## Getting started

Requires Node.js 22.12+ or 24.

```bash
npm ci
npm run dev
```

Then open [localhost:3000](http://localhost:3000).

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build the static site into `out/` |
| `npm test` | Run the unit tests |
| `npm run lint` | Run ESLint |
| `npx tsx scripts/check-poses.ts [ids...]` | Sanity-check the exercise animations |
| `node scripts/make-favicon.mjs` | Regenerate `favicon.ico` from `src/app/icon.svg` |

`npm start` does not work with a static export. To preview a production build, serve `out/` with any static file server, for example `npx serve out`.

## Project structure

```text
public/            Service worker, sitemap and response headers
scripts/           Pose checker and favicon generator
src/app/           Routes: landing page, /app, /exercises, icons, OG images, llms.txt
src/components/    Planner, workout player, history, sharing and shared UI
src/lib/
  exercises.ts     Exercise catalogue, including animation keyframes
  skeleton.ts      3D skeleton and inverse kinematics
  figure.tsx       SVG rendering of a pose
  workout.ts       Workout steps and timer state machine
  store.ts         Saved plans (localStorage)
  history.ts       Saved sessions (localStorage)
  share.ts         Share-link encoding and validation
```

When you add an exercise to `src/lib/exercises.ts`, also add its page to `public/sitemap.xml`, which is maintained by hand.

## Deployment

Run `npm run build` and upload `out/` to any static host.

- **Site URL:** set `NEXT_PUBLIC_SITE_URL` at build time to change the origin used for canonical URLs and metadata. It defaults to `https://bellwork.sfalter.de`. `public/sitemap.xml` contains hard-coded URLs, so update it separately.
- **Headers:** `public/_headers` is read by Netlify and Cloudflare Pages. On other hosts, configure the same headers yourself. In particular, serve `/app-sw.js` with `Cache-Control: no-cache` so that updates reach users, and serve the extensionless Open Graph images as `image/png`.
- **Analytics:** `src/app/layout.tsx` loads scripts from a self-hosted analytics instance. Remove them or replace the website ID if you deploy your own copy.

## Data and privacy

Plans and workout history are stored in the browser's `localStorage`, so clearing site data deletes them. Shared plans travel in the URL fragment, which browsers do not send to the server. The site also loads the analytics scripts mentioned above, including a recorder script.
