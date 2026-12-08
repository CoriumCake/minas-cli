# Minas CLI

**Minas** is a small, password-protected file server you start from the terminal. It serves a folder on
your machine through a web dashboard and opens a public tunnel URL, so you can reach the files from
another device without setting up port forwarding.

## Features

- **No network setup**: starts an SSH reverse tunnel through [localhost.run](https://localhost.run)
  and prints the public URL.
- **QR code**: the public URL is also printed as a QR code in the terminal for opening on a phone.
- **Password login**: one master password; sessions use JWTs that expire after 7 days.
- **Login rate limit**: at most 20 login attempts per 15 minutes per client.
- **File management**: upload (up to 10 GB per file), download, preview, create folders and delete
  files from the web dashboard.
- **Responsive web dashboard** that works on phones and desktops.

## Quick Start

Minas needs Node.js and the `ssh` client on your `PATH` (for the tunnel).

```bash
npx minas-cli config password   # set the master password (stored as a bcrypt hash)
npx minas-cli                   # start the server and the tunnel
```

If no password is set, `minas-cli` exits and asks you to run `minas-cli config password` first.

Once started:
1. Open the **Public URL** or scan the QR code printed in your terminal.
2. Log in with the master password.

Minas keeps its config (`.minas-cli.config.json`) and, by default, the shared files (`storage/`) in the
directory you start it from. The server listens on port 3000; set `PORT` to change it.

## Installation (Global)

```bash
npm install -g minas-cli
minas-cli config password
minas-cli
```

## Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/CoriumCake/minas-cli.git
   cd minas-cli
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```

## Security

What Minas does:

- The master password is stored only as a bcrypt hash (`bcryptjs`), and must be at least 4 characters.
- Every file API call requires a signed JWT, issued at login and valid for 7 days.
- The login endpoint is rate limited (20 attempts per 15 minutes).
- File paths from requests are resolved (including symlinks) and rejected if they point outside the
  configured storage folder.
- HTTP security headers, including a Content Security Policy, are set with `helmet`.

What to keep in mind:

- The public URL is provided by a third-party tunnel service. By default traffic goes through
  localhost.run over SSH; `src/tunnel.js` also contains localtunnel and ngrok back ends. Anyone who
  has the URL can reach the login page, so use a strong password.
- Minas has not had an independent security review. Do not use it to expose sensitive data.

## License

ISC License
