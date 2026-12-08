# monomi

物見, _your watchtower, always watching._

A small status page and resource monitor for Linux that runs in a browser tab. It borrows its look from [btop](https://github.com/aristocratos/btop) and is sized to sit on a small case-mounted screen or in a tab you check now and then.

![monomi-dashboard](https://files.catbox.moe/o62kam.png)

The layout also resizes for slim portrait monitors and PC case screens (not pictured yet).

## What it is

One Python process runs on the machine you want to watch. It reads `/proc` and `/sys` every second, keeps a few minutes of history in memory, and serves the dashboard on a local port. Your browser polls that port and repaints. To reach it from outside your network, put a Cloudflare Tunnel, nginx, Tailscale or whatever you already use in front of it.

There is no database, no Docker, no web framework, no JavaScript build step and no remote backend. The server uses the Python standard library only, the client is plain JavaScript, and the whole project is about 2,700 lines.

## Features

- **Updates every second** by default, with no flicker. Change the rate with `INTERVAL`.
- **Braille graphs** in the style of btop, mirrored for CPU and network.
- **Per-core sparklines** coloured green to red on btop's CPU gradient.
- **Memory and swap** drawn as filling buckets.
- **Disk I/O sparkline** per pool, reads on top and writes below.
- **Several network interfaces**, each with its LAN IP and public IP. The public IP stays blurred until you hover over it.
- **Top 40 processes** by CPU, sorted live.
- **System info footer** with OS, kernel, model, arch, GPU, shell, package count, last `apt` run and UPS state.
- **Responsive layout** from 1920px wide down to phone screens.
- **Self-hosted.** Nothing leaves your machine unless you put it on the internet yourself.

## Why

I wanted a status page for my home Pi 5 that I could check without opening SSH. btop looks great but only runs in a terminal. Glances, Netdata and Cockpit were heavier than I wanted, with web stacks, large metric stores, paid tiers and big installs. I wanted the smallest thing that looked good, updated live, ran entirely on the host, and could stay open on a small case display without loading the Pi.

## How it works

```
   ┌─────────────────────────────────────────┐
   │             Linux box                   │
   │                                         │
   │   ┌─────────────────────────────────┐   │
   │   │  monomi.py                      │   │
   │   │                                 │   │
   │   │  collector thread ─┐            │   │
   │   │   (every 1 s)       ▼            │   │
   │   │    /proc, /sys ─▶ in-memory     │   │
   │   │    smartctl,      state +       │   │
   │   │    upsc, ps        history      │   │
   │   │                     ▲           │   │
   │   │  HTTP server ───────┘           │   │
   │   │   on 127.0.0.1:8080             │   │
   │   └─────────────────────────────────┘   │
   │                  ▲                      │
   │                  │   /  /api/stats      │
   └──────────────────┼──────────────────────┘
                      │
            ┌─────────┴──────────┐
            │  Any browser       │
            │  polls every 1 s   │
            └────────────────────┘
```

The collector thread refreshes shared state and the HTTP server reads it. The browser polls `/api/stats` and repaints. The same server serves the HTML, CSS and JS in `collector/assets/`.

## Tech stack

| Layer | Tech |
| --- | --- |
| Backend | Python 3, standard library only (no `pip install`) |
| Server | `http.server.ThreadingHTTPServer` |
| UI | About 930 lines of JS, 690 of CSS and 160 of HTML, no runtime dependencies |
| Wire format | JSON over HTTP |
| Cadence | 1 s collector and 1 s browser poll by default (`INTERVAL`) |
| Service unit | systemd (`Type=simple`, always restarts) |

## Footprint

| Resource | Cost |
| --- | --- |
| Memory (RSS) | About 25 MB |
| CPU at 1 s cadence | Under 1% on a Pi 5 |
| Disk | journald log lines only |
| Page weight | One HTML, one JS and one CSS file |
| External services | None |

## Quick start

The host needs `monomi.py`, the `assets/` folder next to it, and one systemd unit.

From your laptop:

```sh
git clone https://github.com/825i/monomi.git
cd monomi/collector
scp -r monomi.py assets monomi.service monomi.env.example user@host:/tmp/monomi-install/
```

On the host:

```sh
sudo install -d /opt/monomi /etc/monomi
sudo install -m 0755 /tmp/monomi-install/monomi.py /opt/monomi/
sudo cp -r /tmp/monomi-install/assets /opt/monomi/
sudo install -m 0644 /tmp/monomi-install/monomi.service /etc/systemd/system/

sudo cp /tmp/monomi-install/monomi.env.example /etc/monomi/monomi.env
sudo chmod 600 /etc/monomi/monomi.env
# edit /etc/monomi/monomi.env if the defaults don't suit you

sudo systemctl daemon-reload
sudo systemctl enable --now monomi
sudo systemctl status monomi --no-pager
```

The server listens on `127.0.0.1:8080` by default. To reach it:

- **From your LAN**, set `BIND_ADDR=0.0.0.0` in `/etc/monomi/monomi.env` and open `http://<host-ip>:8080/`.
- **From the internet**, put a tunnel or reverse proxy in front of `127.0.0.1:8080`, as described below.

Install takes under three minutes.

## Putting it on the public internet

monomi binds to localhost by default so nothing is exposed until you choose a way in. Use the tunnel or reverse proxy you already trust.

**Cloudflare Tunnel** works if your IP changes or you don't want to forward ports:

1. Zero Trust → Networks → Tunnels → your tunnel → Public Hostnames → Add
2. Subdomain `monomi`, your domain, service `HTTP`, URL `localhost:8080`
3. Optionally, add a Cloudflare Access policy on the same hostname to put it behind SSO

The page and the JSON come from the same host, so one Access app and one policy cover both.

**Tailscale** needs no setup. Open `http://<tailscale-name>:8080/` from any device on your tailnet.

**nginx, Caddy or Traefik** need a standard reverse proxy to `127.0.0.1:8080`. monomi sends `Cache-Control: no-store` on the JSON endpoint, so no cache settings are needed.

## Configuration

`/etc/monomi/monomi.env`:

```
INTERVAL=1.0                                # snapshot cadence (seconds)
BIND_ADDR=127.0.0.1                         # 0.0.0.0 to expose on LAN
PORT=8080
HISTORY_CAP=360                             # 6 minutes at INTERVAL=1.0

# Optional integrations. Comment out the ones you don't use.
PIRONMAN_URL=http://127.0.0.1:34001/api/v1.0/get-data
NUT_UPS=eaton3s
```

The watched services and the pool devices are listed at the top of `monomi.py`. Edit them to match your machine.

## Compatibility

monomi was built on a Raspberry Pi 5 in a Pironman 5 case, but most of what it reads is standard Linux:

| Reads from | Available on |
| --- | --- |
| `/proc/{stat,uptime,loadavg,meminfo,diskstats,net/dev,net/route,net/if_inet6}` | Every Linux kernel |
| `/sys/class/net/<iface>/{mtu,address}` | Every Linux kernel |
| `/etc/{os-release,resolv.conf}` | Every modern Linux distro |
| `statvfs`, `ps`, `systemctl`, `dpkg-query` | Standard userspace |
| Docker container list | Optional, via `/var/run/docker.sock` |
| NVMe SMART data | Optional, via `smartctl -j` |
| UPS battery and runtime | Optional, via `upsc` (NUT) |
| CPU temp, frequency, fan, per-core %, memory %, throttling | Pironman 5 local API (Pi only) |
| Tunnel interface (wg0) inside a Docker network namespace | Optional, via `nsenter` |

On a Linux server without a Pironman case, CPU temperature and per-core percentages show empty. Everything else works. A fallback that reads `/proc/stat` and `/sys/class/thermal/thermal_zone0/temp` is on the roadmap.

## Hacking on it

The whole UI is `collector/assets/{index.html,style.css,app.js}`. Edit, restart the service, and refresh the browser:

```sh
sudo systemctl restart monomi
```

The service caches the assets in memory, so a restart is needed for changes to show. You can also run `monomi.py` straight from your checkout on any Linux box and open `http://localhost:8080/`. There is no build step.

To make the whole dashboard bigger or smaller, change `UI_SCALE` in `app.js` and scale the `px` values in `style.css` by the same factor.

## Roadmap

- `--no-pironman` mode for generic Linux servers, reading `/proc/stat` and thermal zones directly
- Configurable layout, adding or removing panels through a JSON config
- GPU stats for machines with a discrete GPU
- Per-process CPU heatmap
- Debian and Arch packages (`apt install monomi`, `yay -S monomi`)
- Container image
- Optional WebSocket transport instead of polling

Pull requests for any of these are welcome.

## License

[PolyForm Noncommercial 1.0.0](./LICENSE). You can use, modify and share monomi for any non-commercial purpose, such as personal use, home labs, education, research and internal use at non-profits. Commercial use, including selling it, hosting it as a paid service or bundling it in a paid product, is not allowed.

This makes monomi source-available, not OSI open source. In practice it means it's free for hobbyists, but please don't sell it.

## Credits

monomi wouldn't exist without [btop](https://github.com/aristocratos/btop) by [@aristocratos](https://github.com/aristocratos). It copies no code from btop, but the panels, gradients and braille graphs follow its design, and the colour palette is btop's `Default_theme` taken from `src/btop_theme.cpp`. If you like monomi, install btop too.

Also thanks to:

- [Pironman5](https://github.com/sunfounder/pironman5) for the Pi 5 case telemetry API
- [NUT (Network UPS Tools)](https://networkupstools.org/) for the UPS data
