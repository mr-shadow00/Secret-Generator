<div align="center">

# Secret Generator

**Generate a strong `BETTER_AUTH_SECRET` for your `.env` file, right in the browser.**

![Static page](https://img.shields.io/badge/Static%20page-HTML%20%2B%20JS-e34f26?logo=html5&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-alpine-009639?logo=nginx&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![ZimaOS / CasaOS](https://img.shields.io/badge/ZimaOS%20%2F%20CasaOS-ready-4c8bf5)

</div>

---

## Overview

[Better Auth](https://www.better-auth.com) needs a long random secret to encrypt and sign its data. Secret Generator is a single web page that creates one for you and shows it as a ready-to-paste `.env` line.

The page runs entirely in your browser. The secret is created with the Web Crypto API on your device, it is never sent anywhere, and the page makes no network requests while it works.

## Screenshot

![Secret Generator](docs/screenshots/generator.png)

> The secret shown in the screenshot was generated for this documentation and is not used anywhere.

## Features

- Secrets of 32, 48 or 64 bytes (256, 384 or 512 bits).
- Output in base64 or hex.
- Shown as a ready-to-paste line: `BETTER_AUTH_SECRET=...`.
- One-click copy.
- Generate a new secret as many times as you like.
- Reminders on how to create a secret from the command line instead.
- Works fully offline once loaded: fonts are bundled and nothing is fetched from the internet.
- No backend, no database and no cookies.

## How it works

```mermaid
flowchart LR
    Browser["Your browser"] -->|"loads the page once"| Nginx["nginx container<br/>serves static files"]
    Browser --> Crypto["crypto.getRandomValues<br/>runs on your device"]
    Crypto --> Secret["BETTER_AUTH_SECRET=..."]
    Secret --> Copy["Copy to .env"]
```

The server only delivers the page. Everything after that happens locally in the browser.

## Project structure

```text
secret-generator/
├── index.html                       The whole app: markup, styles and script
├── fonts.css                        Local font definitions
├── fonts/                           Bundled font files (IBM Plex Mono, Space Grotesk)
├── Secret Generator compose.yaml    Docker Compose file for ZimaOS / CasaOS
└── docs/
    └── screenshots/                 Images used in this README
```

## Installation on ZimaOS or CasaOS

### 1. Copy the files to your server

Create the folder `/DATA/AppData/secret-generator` on your server and copy the page and its fonts into it. All three items are needed: without `fonts.css` and `fonts/` the page falls back to default fonts.

```text
/DATA/AppData/secret-generator/
├── index.html     <- copy
├── fonts.css      <- copy
└── fonts/         <- copy the whole folder
```

### 2. Add the app

1. Open the **Custom Install** option in your ZimaOS or CasaOS dashboard.
2. Choose **Import** and paste the contents of `Secret Generator compose.yaml`.
3. Click **Install**.

Then open `http://<server-ip>:8090`.

> **Port note:** the compose file publishes Secret Generator on host port `8090`, the same port used by the Smart Budget compose file. If you run both apps, change the first number in one of the `ports` entries.

## Configuration

There is nothing to configure in the app. The compose file only defines the container.

| Setting | Value | Description |
| --- | --- | --- |
| Image | `nginx:alpine` | Serves the static files. |
| Host port | `8090` | Mapped to port `80` in the container. |
| Mounted folder | `/DATA/AppData/secret-generator` | Mapped to `/usr/share/nginx/html` in the container. |

## Usage

1. Choose the **Length**: 32, 48 or 64 bytes. 32 bytes is the default.
2. Choose the **Encoding**: base64 or hex.
3. Click **Generate new secret** to create a fresh value.
4. Click **Copy** and paste the line into your `.env` file.

Use a different secret for each environment, such as development, staging and production. Changing the secret of a running application invalidates existing sessions and encrypted data, so plan it carefully.

### Command-line alternatives

The page also lists two ways to create a secret in a terminal:

```bash
openssl rand -base64 32
npx @better-auth/cli secret
```

## Security notes

- The secret is generated in your browser and is not transmitted or stored by the page.
- Copying uses the browser clipboard. In a browser that blocks the clipboard on plain HTTP pages, the page falls back to an older copy method, and you can always select the text and copy it by hand.
- Treat every generated secret like a password. Do not commit it to a public repository.

## Run without Docker

It is a static page, so any web server works. For a quick local test:

```bash
python3 -m http.server 8090
```

Then open `http://localhost:8090`.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The page shows default fonts | `fonts.css` or the `fonts` folder was not copied next to `index.html`. |
| Copy does not work | Select the secret and copy it by hand, or open the page over HTTPS or `localhost`. |
| The port is already in use | Another app uses `8090`. Change the first number in the `ports` entry. |
| A 403 or empty page appears | Make sure `index.html` is directly inside `/DATA/AppData/secret-generator`. |
