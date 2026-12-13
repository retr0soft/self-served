---
title: Is There a Mealie App for Android? (Official Answer + Native Option)
description: Mealie has no official Android app — you use the web app or PWA. Here's what that means in practice, and a free native Android client with offline sync and Cook Mode.
---

# Is there a Mealie app for Android?

Short answer: Mealie itself doesn't have an official Android app. Mealie is a self-hosted recipe manager — you run the server, and you use it through your web browser. On a phone that means opening your Mealie address in Chrome, or installing the web app (PWA) to your home screen.

That works, but it has limits. The web app needs a connection to your server, so there's no proper offline access to your recipes. It doesn't feel like a native app, because it isn't one — no home-screen widgets, and things like keeping the screen awake while you cook or ticking off ingredients with messy hands aren't really what a browser tab is built for.

## The native option: Self Served for Mealie

Full disclosure: I built Self Served because I wanted a proper Android app for my own Mealie server. It's free, with no ads and no tracking, and it's on Google Play. What it adds over the web app:

- **Offline library sync** — your recipes are on your phone, so they work in the kitchen even if your server or Wi-Fi is having a moment.
- **Cook Mode** — step-by-step cooking with timers, designed to be read at arm's length.
- **Servings scaling with kitchen fractions** — double a recipe and get "1½ tsp", not "1.5 tsp" or worse.
- **Tick-off ingredients** — check things off as you use them.
- **Shopping lists grouped by aisle**, with offline check-off in the shop.
- **Weekly meal plan** — see and set what's for dinner.
- **Recipe editor and import** — add recipes by pasting a link or sharing to the app.
- **Home-screen widgets** — tonight's dinner at a glance.
- **Multiple servers**, with a home-network address and public fallback, so it works fast at home and still works away.
- **Self-hoster friendly** — Cloudflare Access and Authelia headers, and self-signed certificates, are supported.

Your data stays yours: Self Served talks to your Mealie server, not to anyone else's cloud. There's no account to create and nothing to subscribe to.

## Which should you use?

If you only browse recipes occasionally and always have a connection, the Mealie web app is perfectly fine — it's the official interface and it costs nothing. If you cook from Mealie every week, shop from its lists, or want your recipes available offline, a native app earns its place on your home screen.

Self Served for Mealie is free on Google Play: [Self Served for Mealie](https://play.google.com/store/apps/details?id=io.github.retr0soft.selfserved).
