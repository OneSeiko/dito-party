# DITO!

A Russian-language party association game for 3–7 players.

## Play online

Open the deployed page, choose player names and settings, then choose **Комната → Создать комнату**. Share the generated link or 8-character code. Guests open the link, enter the name assigned by the host, and mark themselves ready during the writing phase.

The host controls the game. Keep the host's browser open for the whole session; room state is synchronized live and is not stored after everyone disconnects.

## Supabase

This app uses Supabase Realtime public Broadcast channels. It does not store game data in database tables, so no SQL migration is required. The project's Realtime settings must allow public channels. The room code is a random 8-character code; anyone with the link/code can view and send room events.

The publishable key in `index.html` is intended for browser use. Never add a Supabase secret/service-role key to this repository.

Supabase project: `xnpjwtslnasgpdmzsnmu`

## GitHub Pages

GitHub Pages publishes the root `index.html` from the `main` branch (`/(root)`). The expected URL is:

`https://oneseiko.github.io/dito-party/`
