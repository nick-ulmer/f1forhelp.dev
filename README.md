# f1forhelp.dev

Parent repo that runs every f1forhelp.dev service together, plus the single
Cloudflare tunnel that publishes them.

```
f1forhelp.dev/
  docker-compose.yml       pulls in both services, defines cloudflared
  cloudflared/
    config.yml             tunnel ingress rules (tracked)
    <tunnel-id>.json       tunnel credentials (NEVER committed)
  api.f1forhelp.dev/       separate git repo, not tracked here
  music.f1forhelp.dev/     separate git repo, not tracked here
```

## How it fits together

Each service keeps its own repo, Dockerfile, `.dockerignore`, `requirements.txt`,
`.env` and `docker-compose.yml`. This parent file uses Compose's `include` key to
pull those compose files in rather than redefining anything, so paths inside them
(`build: .`, `./data/music`, `env_file: .env`) still resolve against their own
folder. Both services therefore still run standalone, and nothing in either repo
knows this file exists.

Everything `include` pulls in is merged into one Compose project, so all the
containers share one network and reach each other by service name. That is how
cloudflared forwards to `http://api:8000` and `http://music-server:8000`.

## First-time setup

```bash
git clone <api repo url>    api.f1forhelp.dev
git clone <music repo url>  music.f1forhelp.dev
```

Each service needs its own `.env` (copy its `.env.example`). Then move the
tunnel config out of the api repo and into this one:

```bash
mv api.f1forhelp.dev/cloudflared ./cloudflared
```

Add the music hostname to `cloudflared/config.yml`, alongside the api entry:

```yaml
ingress:
  - hostname: api.f1forhelp.dev
    service: http://api:8000
  - hostname: music.f1forhelp.dev
    service: http://music-server:8000
  - service: http_status:404
```

Point DNS at the tunnel for the new hostname (once):

```bash
cloudflared tunnel route dns <tunnel-name> music.f1forhelp.dev
```

Set `COOKIE_SECURE=true` in `music.f1forhelp.dev/.env`, since the site is served
over HTTPS once it is behind the tunnel.

## Running

```bash
docker compose up -d --build     # everything
docker compose ps
docker compose logs -f music-server
docker compose down              # stop everything (volumes are kept)
```

Rebuild one service after a code change:

```bash
docker compose up -d --build music-server
```

Local ports, loopback only: api on 8000, music on 8001.

## Notes

* The api service uses a fixed `container_name`, so run either this parent file
  or the api repo on its own, never both at the same time.
* Running a service's own compose file starts it without a tunnel, which is what
  you want for local testing.
* `docker compose down -v` deletes the named volumes, which means the music
  library database and the api database. The music files themselves are a bind
  mount at `music.f1forhelp.dev/data/music` and are not affected.
