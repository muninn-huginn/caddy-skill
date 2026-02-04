# Caddy Local Proxy Manager

A Claude Code skill that manages local development reverse proxies using [Caddy](https://caddyserver.com/)'s Admin API. Allocate ports, create reverse proxies, and access your dev servers via friendly URLs like `myapp.localhost`.

## Features

- **Port allocation** -- Automatically find available ports in the 3000-3100 range
- **Reverse proxy management** -- Create, list, update, and remove proxies via Caddy's Admin API
- **Friendly URLs** -- Access apps at `<name>.localhost` instead of remembering port numbers
- **Session tracking** -- Keep track of which ports and proxies are in use across Claude Code sessions
- **Auto-naming** -- Generates proxy names from your project directory (e.g., `myapp-x7k2`)

## Prerequisites

- [Caddy](https://caddyserver.com/) installed and running locally
  ```sh
  brew install caddy   # macOS
  caddy start
  ```
- Caddy's Admin API available at `localhost:2019` (enabled by default)

## Installation

```
npx skills add muninn-huginn/caddy-skill
```

## Usage

Ask Claude Code naturally:

- "Set up a proxy for my dev server on port 3000"
- "Allocate a port for my app"
- "What's running on localhost?"
- "Register my app as a local proxy"
- "Remove the myapp proxy"

### Example

```
> set up a proxy for this project

Registered proxy: myproject-a3f1
  URL:    http://myproject-a3f1.localhost
  Target: localhost:3042
```

Your dev server is now accessible at `http://myproject-a3f1.localhost`.

## How It Works

The skill communicates with Caddy's [Admin API](https://caddyserver.com/docs/api) to manage reverse proxy routes. Each proxy is registered as a route that matches a `*.localhost` hostname and forwards traffic to your local dev server port.

**Route structure:**
```
<name>.localhost  -->  reverse_proxy  -->  localhost:<port>
```

## Platform Notes

- **macOS**: `*.localhost` resolves to `127.0.0.1` automatically -- no extra configuration needed.
- **Linux**: You may need to add entries to `/etc/hosts` for each `<name>.localhost` address.

## License

MIT
