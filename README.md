<div align="center">

<a href="https://trydomain.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img alt="trydomain — A pretty name for whatever you're building." src=".github/assets/banner-dark.svg" width="100%">
  </picture>
</a>

<h3>A pretty name for whatever you're building.</h3>

Free subdomains on <code>trydomain.dev</code>. Claim <code>yourname.trydomain.dev</code> in about a minute.

<p>
  <a href="https://trydomain.dev"><strong>Get a name →</strong></a>
</p>

<p>
  <img alt="Status: Beta" src="https://img.shields.io/badge/status-beta-0A0A0A?style=flat-square">
  <img alt="DNS: Cloudflare edge" src="https://img.shields.io/badge/DNS-Cloudflare%20edge-0A0A0A?style=flat-square">
  <img alt="Records: A, AAAA, CNAME, TXT, MX" src="https://img.shields.io/badge/records-A%20·%20AAAA%20·%20CNAME%20·%20TXT%20·%20MX-0A0A0A?style=flat-square">
  <img alt="Price: free" src="https://img.shields.io/badge/price-free-0A0A0A?style=flat-square">
</p>

</div>

---

## Why trydomain

You shipped something. It deserves better than `my-app-git-main-3f9a2c.vercel.app`.

**trydomain** gives you a clean, memorable name for vibecoding sessions, prototypes, demos and side projects, without buying a domain and without locking yourself into one host.

- **A pretty name, no lock-in.** Point it at Vercel, Cloudflare Pages, Netlify, GitHub Pages, a VPS or a tunnel. Switch hosts any time; your name stays.
- **Live in about a minute.** Check, claim, add a record. That's it.
- **Real DNS on Cloudflare's edge.** Records propagate fast and resolve from everywhere.
- **The record types you actually need.** `A`, `AAAA`, `CNAME`, `TXT` and `MX`, enough for websites, APIs, domain verification and email.
- **Free.** One name per account, on the house.

## Quick start

| | Step | What you do |
|:-:|---|---|
| **1** | **Check** | Go to [trydomain.dev](https://trydomain.dev) and search for the name you want (5+ characters). |
| **2** | **Claim** | Sign up, verify your email, and the name is yours. |
| **3** | **Point** | Add a DNS record pointing to wherever your project lives. Done. |

```text
yourname.trydomain.dev  →  CNAME  →  cname.vercel-dns.com
```

## DNS recipes

Copy-paste starting points for the most common setups. Replace the placeholders with your own values, and add the same name as a custom domain on your host when it asks for it.

| Where it's hosted | Type | Value | Notes |
|---|:-:|---|---|
| **Vercel** | `CNAME` | `cname.vercel-dns.com` | Add `yourname.trydomain.dev` under *Project → Settings → Domains*. |
| **Cloudflare Pages** | `CNAME` | `<project>.pages.dev` | Add the custom domain in your Pages project first. |
| **GitHub Pages** | `CNAME` | `<user>.github.io` | Set the custom domain in *Settings → Pages* (or a `CNAME` file in the repo). |
| **Netlify** | `CNAME` | `<site>.netlify.app` | Add it under *Domain management*. |
| **VPS / your own server** | `A` / `AAAA` | `203.0.113.10` / `2001:db8::10` | Your server's public IPv4 / IPv6. |
| **Email (e.g. Resend)** | `TXT` + `MX` | Values from your provider | Paste the SPF/DKIM `TXT` records and the `MX` record your email provider shows you. |

> [!TIP]
> Running something locally? Point your name at a tunnel (Cloudflare Tunnel, ngrok and friends) with the `CNAME` the tunnel gives you, and share a real URL instead of `localhost:3000`.

## Built for

- **Vibecoding.** You built it with an AI in an afternoon; give it a name you can send to people.
- **Testing and staging.** A stable hostname for webhooks, OAuth callbacks and previews.
- **Side projects and demos.** Portfolios, hackathon entries, landing pages, bots.
- **Learning DNS.** Real records on real infrastructure, without risking a domain you paid for.

## Fair use

To keep names available and the service clean:

- **1 free name per account**, at least **5 characters** long.
- **Email verification** and **Cloudflare Turnstile** protect sign-ups from bots and abuse.
- Phishing, malware, spam and other abuse get names removed.

## Coming with Pro

Pro is on the way, with **short and premium names** and **more subdomains per account**. The free name stays free.

## FAQ

<details>
<summary><strong>Is it really free?</strong></summary>
<br>
Yes. Every account gets one free subdomain (5+ characters) on <code>trydomain.dev</code>. Pro, when it launches, adds short/premium names and more subdomains; it doesn't take anything away from the free tier.
</details>

<details>
<summary><strong>What can I host on it?</strong></summary>
<br>
Anything legal that you'd put on a normal domain: websites, web apps, APIs, docs, portfolios, bots and email. You manage <code>A</code>, <code>AAAA</code>, <code>CNAME</code>, <code>TXT</code> and <code>MX</code> records, so it works with Vercel, Cloudflare Pages, Netlify, GitHub Pages, a VPS or a tunnel.
</details>

<details>
<summary><strong>Can I move my name to another host later?</strong></summary>
<br>
Yes, that's the point. Change the record and your name follows your project. No migration, no new URL to share.
</details>

<details>
<summary><strong>What's the abuse policy?</strong></summary>
<br>
No phishing, malware, spam, impersonation or illegal content. Names used for abuse are removed. To report one, email <a href="mailto:abuse@trydomain.dev">abuse@trydomain.dev</a>.
</details>

<details>
<summary><strong>I need help. Who do I talk to?</strong></summary>
<br>
Email <a href="mailto:support@trydomain.dev">support@trydomain.dev</a>.
</details>

<details>
<summary><strong>Is the code open source?</strong></summary>
<br>
No. trydomain is a closed-source hosted service. This repository is its public home on GitHub: docs, recipes and updates.
</details>

## Status

**Beta.** Things work and are getting better every week. Feedback is welcome at [support@trydomain.dev](mailto:support@trydomain.dev).

---

<div align="center">
  <a href="https://trydomain.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/isotype-white.svg">
      <img alt="trydomain" src=".github/assets/isotype.svg" width="40">
    </picture>
  </a>
  <br><br>
  <a href="https://trydomain.dev"><strong>trydomain.dev</strong></a> · <a href="mailto:support@trydomain.dev">support</a> · <a href="mailto:abuse@trydomain.dev">abuse</a>
  <br>
  <sub>Made by <a href="https://github.com/rblez">@rblez</a></sub>
</div>
