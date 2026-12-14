# Self Served — privacy policy

*Last updated 14 December 2026.*

Self Served is an Android app for reading, editing and cooking recipes. It can connect to a Mealie or Tandoor Recipes server you run yourself, or keep your recipes entirely on your phone. It has no servers of its own. In server mode it talks to the recipe server you point it at, and nothing else.

The same text is in the app under **Settings → Privacy**, so it can be read offline.

## What is kept on your phone

- Your server address, and the API token or password you signed in with.
- The recipes, meal plans, shopping lists and photos Self Served has fetched from your server — or, in on-phone mode, the recipes you created or imported there.
- Settings such as your theme, default servings and sync preferences.
- Two small counters for the review prompt: how many cooks you have finished, and when you were last asked. These never leave your phone.

Sign-in details are encrypted with a key held by the Android keystore and are excluded from Android's automatic backups.

## What leaves your phone

- Requests to your own server: the address, token and any extra headers you configured, and the recipes, plans and lists you read or change. In on-phone mode there is no server, so none of this happens.
- If you tap **Report a problem**, a new GitHub issue opens in your browser with the app version, your device model, your Android version and your server version filled in. Nothing is posted unless you submit it, and GitHub issues are public, so your server's address is never included.

## Microphone and voice commands

Hands-free Cook Mode is off by default. If you turn it on, Self Served asks for microphone permission and listens for a small set of commands — "next", "back", "repeat", "start timer" — while Cook Mode is open. Commands are recognised by Android's on-device speech recogniser, on your phone. Audio is never recorded, stored or sent anywhere, and there is no cloud fallback: if your phone has no on-device recogniser, the feature stays unavailable rather than sending audio to a server. The microphone is closed while steps are being read aloud.

Read-aloud uses your phone's text-to-speech engine to speak recipe steps. Self Served passes the step text to that engine on your device; it does not send it to the developer.

## Review prompt

After you have finished a few cooks, Self Served may ask Google Play to show its standard in-app review sheet. That sheet is Google's: if you leave a rating or review, Google handles it under Google's own privacy policy, and it appears publicly on the store listing like any other review. The developer receives no personal data from the prompt.

## What the developer collects

Nothing. There is no account with us, no analytics, no advertising and no crash reporting. The developer cannot see your recipes, and nobody but you and your server sees what you cook.

For the Google Play Data Safety form: **no data is collected or shared by the developer.**

## Permissions

| Permission | Why |
| --- | --- |
| Internet / network state | To reach your recipe server. |
| Local network | To reach a recipe server on your home network. |
| Notifications | Cooking timers ring when they finish. |
| Foreground service | Timers keep running while the app is in the background. |
| Camera, photo picker | Only when you add a picture to a recipe; the picture goes to your server. |
| Microphone | Only if you turn on hands-free Cook Mode. Commands are recognised on your phone; audio is never recorded or sent. |

## Deleting your data

Signing out of a server clears everything Self Served saved for it on this phone. Uninstalling Self Served removes the lot, including any on-phone library. Recipes on your own server are yours to delete there.

## Children

Self Served is not directed at children and collects nothing from anybody.

## Changes

If this policy changes, the new version ships with the app update and is published here alongside the store listing.

Questions about this policy: open an issue at github.com/retr0soft/self-served/issues, or use **Settings → Report a problem** in the app, which does the same with your versions filled in.

---

Self Served is an unofficial app. It is not affiliated with the Mealie or Tandoor Recipes projects.
