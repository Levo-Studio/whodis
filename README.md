# whodis

Ask a domain who it is. It usually answers.

> **Maintenance mode.** whodis is maintained: bugs get fixed and it keeps working with new Node.js versions, but no new features are planned. Pull requests are welcome.

```
$ whodis google.com

██╗    ██╗██╗  ██╗ ██████╗ ██████╗ ██╗███████╗
██║    ██║██║  ██║██╔═══██╗██╔══██╗██║██╔════╝
██║ █╗ ██║███████║██║   ██║██║  ██║██║███████╗
██║███╗██║██╔══██║██║   ██║██║  ██║██║╚════██║
╚███╔███╔╝██║  ██║╚██████╔╝██████╔╝██║███████║
 ╚══╝╚══╝ ╚═╝  ╚═╝ ╚═════╝ ╚═════╝ ╚═╝╚══════╝

  Domain    google.com
  Redirect  → www.google.com
  IP        142.251.20.100 (+5 more)
  Response  361ms
  SSL       Google Trust Services · 66 days left
  DNS       Google
  Platform  Google
  Network   Google LLC · Frankfurt am Main, DE
  A record  142.251.20.100
```

## What it does

You give it a domain. It looks up the IP, finds out where the website actually answers, measures how long that takes, and guesses who hosts it. Then it prints all of that in color, because plain text is for people with no joy.

- Tries `https`, `https://www.`, `http` and `http://www.` until something answers
- Shows where you end up if the site redirects you
- Warns in red if the site only speaks plain HTTP or has a broken SSL certificate
- Shows who issued the SSL certificate and how many days are left, green above 30, yellow at 30 or less, red at 7 or less
- Shows who runs the DNS of the domain (Cloudflare, AWS Route 53, Hetzner, …) from its nameservers
- Detects the platform from response headers (Vercel, Netlify, Cloudflare, …) or from the network behind the IP (Hetzner, AWS, Google, …)
- Tells you if the site sits behind a CDN like Cloudflare, Fastly or CloudFront, marked as `proxied` or `likely proxied`. If the real host is known it stays the platform and the CDN is shown as `(via Cloudflare)`
- Shows the A record of the root domain and marks it as `likely origin` if the site is proxied but the root domain is not

## Detailed view

`whodis <domain> --detailed` adds IPv6 addresses, the mail provider, the registrar and the registration date, and lists the reasons behind the proxy verdict. See [docs/how-it-works.md](docs/how-it-works.md) for the full output and how proxy detection is scored.

## Install

```
npm install -g whodiskit
```

The package is called `whodiskit`, the command is `whodis`.

## Usage

```
whodis <domain> [options]
```

Paste whatever you have. `google.com`, `https://www.google.com/search?q=cats` and `GOOGLE.COM` all work.

| Option | |
|---|---|
| `--help`, `-h` | show help |
| `--version`, `-v` | show the version |
| `--detailed`, `-d` | show everything, grouped by section |

## Requirements

Node.js 18 or newer. No dependencies, no build step.

## Privacy

Network and location info comes from [ipinfo.io](https://ipinfo.io). whodis sends it the first IP address of the domain you look up, not the domain name. It is the only third-party lookup service whodis uses.

Apart from that, whodis only talks to:

- your system DNS resolver, for the DNS lookups
- the site itself, its www or non-www variant if the first attempt fails, and any site it redirects to, over HTTP(S), plus a TLS connection to read the certificate
- with `--detailed`: the IP directly, with one plain HTTP request that does not include the domain, and the domain's own registry over RDAP, for the registrar and registration date

## Why

Because `dig`, `curl -I` and `openssl s_client` are three commands too many.

Releases are published from GitHub Actions without tokens. See [docs/releasing.md](docs/releasing.md).

## License

MIT. See [LICENSE](LICENSE).
