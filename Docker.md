The Docker images serve the **web configurator**: the built page and a small web server ([Caddy](https://caddyserver.com/)), listening on port 8080. They are for running the configurator without installing Node or the desktop app.

Two things to know before you use one:

- **The macropad does not run in the container.** It is AutoHotkey or PowerShell on Windows and cannot run in a container; its scripts ride along in the page as the app's copy: the page sets up a new folder with them, and offers them as an update to a folder whose scripts are older ([Configurator](Configurator) describes the page, and [Updating the scripts](Updating-the-Scripts) says what an update does). The page edits the Open Macro Builder folder on the computer whose browser opens it, wherever the container runs.
- **The page can open a folder only on `https://` or on `localhost`.** That is a browser rule for the File System Access API, in Chrome and Edge. On the same computer, `http://localhost:8080` works. From another device you must put HTTPS in front of the container (see [From another device](#from-another-device)).

## Run it

```
docker run --rm -p 8080:8080 ghcr.io/hotdog-studio/open-macro-builder
```

Open <http://localhost:8080> in Chrome or Edge, press **Open folder** and pick your copy of the repository, or an empty folder: the page offers to set up a fresh copy there, and **Create new folder…** makes the folder. The scripts and icons for that copy are served with the page.

The image runs as an unprivileged user, writes nothing, and needs no volumes or environment variables, so it can be locked down:

```
docker run --rm -p 8080:8080 --read-only --cap-drop ALL ghcr.io/hotdog-studio/open-macro-builder
```

`/healthz` answers `ok` for health checks; the Linux image has a Docker `HEALTHCHECK` that uses it.

### With Compose

```yaml
services:
  open-macro-builder:
    image: ghcr.io/hotdog-studio/open-macro-builder
    ports:
      - "127.0.0.1:8080:8080"
    read_only: true
    cap_drop: [ALL]
    restart: unless-stopped
```

Binding to `127.0.0.1` keeps it to the computer it runs on, which is also the only place plain HTTP is enough.

## Which image

| Platform | Built from | Notes |
| --- | --- | --- |
| `linux/amd64`, `linux/arm64` | [`Dockerfile`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/Dockerfile) | About 90 MB. Also what Docker Desktop on Windows and macOS runs. |

The tags a release publishes are `<version>`, `<MAJOR>.<MINOR>` and `latest`, each naming both architectures, and `<version>-amd64` and `<version>-arm64` for one ([Releasing](Releasing#what-jenkins-does)).

## From another device

Serve the container through a reverse proxy that has a certificate the browser trusts, and open the `https://` address. With Caddy on the host, for example:

```
macropad.example.com {
	reverse_proxy 127.0.0.1:8080
}
```

A self-signed certificate works only once the browser has been told to trust it. Over plain `http://` to anything but `localhost`, the page loads and then says it needs Chrome or Edge to open a folder, because the browser hides the folder picker there.

## Build it yourself

From the repository root.

Both architectures:

```
docker buildx build --platform linux/amd64,linux/arm64 --build-arg "APP_VERSION=$(node scripts/ci-version.mjs)" -t open-macro-builder .
```

The build argument gives the page its version, as Jenkins gives it: without it the image is a development version, `<MAJOR>.<MINOR>.0-dev`, which counts as older than every later release of its line, so it never offers its scripts to a folder such a release set up or updated. The command needs Node and a clone with its tags (`git fetch --tags origin`): without the tags it gives `<MAJOR>.<MINOR>.0`, and without Node or the clone's `.git` it gives nothing, so the image is the development version again.

The page is built once, on the machine doing the build, and copied into each architecture's image, so no emulation is needed.

Both images use the same server settings, [`docker/Caddyfile`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/docker/Caddyfile): compression, long-lived caching for the hashed files, and a Content-Security-Policy that lets the page load only its own files.

## What is in the image

The [`Dockerfile`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/Dockerfile) has two stages.

1. **`build`**, from `node:24-alpine`, pinned to the machine doing the build (`--platform=$BUILDPLATFORM`), so it runs once whatever architectures the image is for. It copies `configurator/package.json` and the lock file and runs `npm ci` first, so the install is cached until a dependency changes. It then copies `scripts/validate-config-core.mjs` and its `.d.mts` (the configurator imports the repository's validator from outside `configurator/`, see [Configurator architecture](Configurator-Architecture)), the whole of `configurator/`, and the starter copy the page carries: `config.json`, `ahk/`, `powershell/` and `img/`. It sets `PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1` (the build never starts Electron or a test browser; `npm ci` fetches no Electron binary), takes `APP_VERSION` as a build argument and runs `npm run build`.
2. **The final stage**, from `caddy:2-alpine`. It copies the `Caddyfile` to `/etc/caddy/Caddyfile` and the built page (`configurator/dist`) to `/srv`, sets `SITE_ROOT=/srv` and points Caddy's state (`XDG_DATA_HOME`, `XDG_CONFIG_HOME`) at `/tmp`, where any user can write. It runs as user `65534:65534`, exposes port 8080, has the `HEALTHCHECK` on `/healthz`, and carries the image labels for the source repository, the title and the licence (the build adds the version and the commit).

The Caddyfile does these things:

| Setting | Effect |
| --- | --- |
| `admin off`, `auto_https off` | No admin API and no certificates: the server only hands out files, over plain HTTP on `:8080`. |
| `root * {$SITE_ROOT:/srv}` | Serves the folder `SITE_ROOT` names, `/srv` by default. |
| `encode zstd gzip` | Compresses responses. |
| `respond /healthz "ok" 200` | The health check. |
| `Content-Security-Policy` | `default-src 'self'`, and for images `'self' blob: data:` (icons the page shows are `blob:` URLs it makes from the folder you open), for styles `'self' 'unsafe-inline'` (the code editor writes its styles into the page), and `object-src 'none'`, `base-uri 'none'` and `frame-ancestors 'none'`. |
| `X-Content-Type-Options`, `Referrer-Policy`, `-Server` | `nosniff`, `no-referrer`, and the `Server` header removed. |
| `/assets/*` | `Cache-Control: public, max-age=31536000, immutable`: built files have a hash in their name, so they never change. |
| `/` and `/index.html` | `Cache-Control: no-cache`: the page itself is looked up each time, so a new image shows up at once. |

## The smoke check

[`docker/smoke.sh`](https://github.com/hotdog-Studio/Open-Macro-Builder/blob/develop/docker/smoke.sh) starts an image the locked-down way (`--read-only --cap-drop ALL --cpus 1 --memory 256m`) and checks it from inside the container, so no port is published and it works on a build agent that is itself a container:

```
sh docker/smoke.sh <image> [<machine>]
```

It waits up to 20 seconds for `/healthz`, fetches `/` and requires `<div id="root"`, requires that the page names at least one `<link rel="icon">` and that each icon is served, and, when you give `<machine>` (`x86_64` or `aarch64`, what `uname -m` prints in the container), requires that the image is of that architecture. It stops the container on exit. Jenkins runs it on every image of a `develop` build ([Continuous integration](Continuous-Integration#13-container-images)).
