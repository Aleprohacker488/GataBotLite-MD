# CLAUDE.md

Guidance for AI assistants (Claude) working in this repository.

## What this is

GataBotLite-MD is a WhatsApp bot built on **Baileys** (`@whiskeysockets/baileys`,
imported via `lib/simple.js`). It's a simplified ("Lite") version of GataBot-MD,
written in ES modules (`"type": "module"` in `package.json`), and provides
chat commands (downloaders, stickers, group admin tools, RPG/leveling, an
anti-link/anti-spam system, multi-language support, and a "JadiBot" sub-bot
feature that lets users host their own bot session through this one).

## Entry points & runtime flow

- `index.js` — top-level launcher. Prints the ASCII/cfonts banner, then forks
  `main.js` as a child process (via `cluster`/`fork`). Watches files and
  restarts the child on `reset`/`uptime` IPC messages. Supports CLI flags via
  `yargs` (`--server`, `qr`, `code`, etc.).
- `main.js` — the actual bot process. Imports `config.js` first (sets up all
  `global.*` config), connects to WhatsApp via Baileys
  (`makeWASocket`/`useMultiFileAuthState`), wires up the database
  (`lowdb` JSON file or `cloudDBAdapter`/MongoDB), loads every file in
  `plugins/`, and dispatches incoming events to `handler.js`.
- `handler.js` — central message handler (`export async function handler`).
  Normalizes incoming messages with `smsg()` (from `lib/simple.js`),
  initializes/updates the per-user DB record (`global.db.data.users[...]`),
  applies limits/exp/leveling, then matches the message against every loaded
  plugin's `command`/`customPrefix`/`all` to decide whether to run it.
- `server.js` — optional Express + Socket.IO server used when running with
  `--server` (serves a QR code endpoint, used by Docker/Heroku deployments).
- `config.js` — all global configuration: owner numbers, API endpoints/keys
  (`global.APIs`, `global.APIKeys`), language selection (`global.lenguajeGB`),
  branding strings, emoji constants, image/media globals. Hot-reloads itself
  via `watchFile`.
- `GataJadiBot/file.js` — logic for the "JadiBot" sub-bot sessions.

## Directory map

- `plugins/` — all bot commands/features. Each file is a self-contained ES
  module (see "Plugin conventions" below).
- `lib/` — shared libraries: Baileys wrapper (`simple.js`), database
  (`database.js`, `mongoDB.js`, `cloudDBAdapter.js`, `store.js`), media
  helpers (`sticker.js`, `webp.js`, `webp2mp4.js`, `canvas.js`, `converter.js`,
  `uploadFile.js`, `uploadImage.js`, `y2dl.js`, `y2mate.js`), leveling
  (`levelling.js`), welcome messages (`welcome.js`), and `lib/idiomas/`
  (per-language string tables: `espanol.js`, `ingles.js`, etc., aggregated by
  `total-idiomas.js`).
- `src/` — static assets used by plugins (fonts, images, audio for games,
  PDFs, etc.).
- `media/` — bot menu images referenced by `config.js` globals
  (`global.imagen1`, `global.img`, ...).
- `views/` — server-side views for `server.js`.
- `GataJadiBot/` — sub-bot ("JadiBot") session handling.
- `tmp/` — scratch/temp files created at runtime (downloads, conversions).
- `gatalite.sh` / `vortexus.sh` — install/runner shell scripts (mainly for
  Termux deployments).
- `Dockerfile`, `Procfile` — container/Heroku deployment configs.

## Running & developing

- `npm start` — runs `node index.js` (normal start).
- `npm run qr` / `npm run code` — start with QR or pairing-code login.
- `npm run test2` — `nodemon index.js` for auto-restart during development.
- `npm test` — runs `node test.js` (smoke/connection test script).
- `--server` flag (used by `Dockerfile`/`Procfile`) starts the Express/QR
  server from `server.js` alongside the bot.
- Database defaults to a local `database.json` (lowdb). A remote DB URL can
  be passed via `--db <url>` (uses `cloudDBAdapter`), or MongoDB via
  `lib/mongoDB.js`.
- There is no build step — this is plain Node.js ESM. Native deps
  (`ffmpeg`, `imagemagick`/`webp`) must be installed on the host (see
  Dockerfile/gatalite.sh).

## Plugin conventions

Plugins in `plugins/` are loaded dynamically by `main.js`. To add a new
command, create a new file in `plugins/` following this pattern:

```js
let handler = async (m, { conn, usedPrefix, command, text, args }) => {
  // m: the message object (from smsg())
  // conn: the active Baileys socket/connection
  // reply with: m.reply('text') or conn.sendMessage(...)
}

handler.command = ['mycommand', 'alias']   // or handler.help / handler.customPrefix (regex)
handler.tags = ['group']                    // category, shown in menu
// optional gates:
// handler.owner = true
// handler.admin = true
// handler.group = true
// handler.private = true
// handler.botAdmin = true
// handler.register = true                 // requires user registration

export default handler
```

Special export hooks recognized by `handler.js`:
- `export async function before(m, extra)` — runs before normal command
  matching; return `true`/`!0` to short-circuit further processing (used for
  anti-link, anti-spam, anti-virus, auto-sticker, etc. — see files prefixed
  with `_`).
- `handler.all = async function (m) { ... }` — runs on every message
  regardless of command (e.g. `_autobio.js`, `_autodetec.js`).

Naming conventions observed in `plugins/`:
- `_` prefix = passive/background features (anti-link, anti-virus, auto
  features) that hook into `before`/`all` rather than a `command`.
- `propietario(a)-*` = owner-only commands.
- `prueba*` = experimental/in-progress plugins.
- Grouped by feature area: `descargas` (downloaders), `convertidores`
  (converters), `grupos*` (group admin), `rpg-*` (leveling/profile game),
  `audio-efectos*`, `sticker-*`, `buscadores` (search), `scraper.js`, etc.

## Multi-language strings

User-facing text should go through `global.lenguajeGB` (set in `config.js`
from `lib/idiomas/total-idiomas.js`), e.g. `lenguajeGB.smsAdwa()` or
`lenguajeGB['smsAlgunaClave']()`. Each language file in `lib/idiomas/`
(`espanol.js`, `ingles.js`, etc.) exports the same set of keys as functions
returning strings, often with template parameters. When adding new
user-facing strings, add the key to every language file (at minimum
`espanol.js` and `ingles.js`) to avoid runtime errors for users on other
locales.

## Conventions & gotchas

- **Global state**: a large amount of shared state lives on `global.*`
  (`global.db`, `global.conn`, `global.APIs`, `global.lenguajeGB`, branding
  strings, image buffers, etc.), set up in `config.js`. Plugins rely on these
  globals being present — don't assume module-local imports.
- **Database**: `global.db.data` is the lowdb JSON store with `users`,
  `chats`, `settings`, etc. Always guard against missing entries (the
  existing code does `typeof user !== 'object'` checks before use).
- **ESM only**: use `import`/`export`, not `require` (a `createRequire` shim
  exists only where needed for JSON/package metadata).
- **No linter/formatter is enforced** — `eslint`/`eslint-config-google` are
  listed as devDependencies but there's no committed `.eslintrc`; match the
  existing file's style (often unconventional spacing/formatting — don't
  reformat unrelated code).
- **Secrets/config**: API keys and tokens are hardcoded as `global.*` values
  in `config.js` (this mirrors the upstream project's convention). Don't
  introduce `.env`-based secrets unless asked — follow existing patterns.
- **Spanish + English**: code comments, commit-facing docs, and user strings
  are frequently bilingual (ES first, then EN). Keep that pattern when editing
  `config.js` or `lib/idiomas/*`.
- **Sessions/credentials**: WhatsApp auth state, `database.json`, and `tmp/`
  contents are runtime/user data — never commit these, and be careful not to
  print or leak session credentials when debugging.
