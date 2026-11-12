# BNGlookup wiki

A short guide to every tool in BNGlookup: what it does, how it works, what it
checks, and what the result looks like. For installation and configuration, see
the main [README](https://github.com/BANAANGA/BNGlookup/blob/main/README.md).

> Screenshots were made with test domains such as `webtest.test` and sample
> data; your results will show your own domains.

## Start page

| Page | In one sentence |
| --- | --- |
| [Landing page](landing-page) | A simple start page that runs all public tools at once, with fixes, sharing, PDF and comparison. |

## DNS and domains

| Tool | In one sentence |
| --- | --- |
| [Auto lookup](auto-lookup) | Recognizes a domain, IP or MAC address and runs the right lookup. |
| [DNS lookup](dns-lookup) | Queries any record type through an encrypted DNS resolver. |
| [DNSSEC check](dnssec) | Checks whether a domain is signed and validates correctly. |
| [Reverse lookup](reverse-lookup) | Finds the host name and owner of an IP address. |
| [Whois](whois) | Shows who registered a domain or IP and when it expires. |
| [Dig](dig) | Runs a real `dig` command for raw DNS output. |
| [Propagation](propagation) | Shows whether a DNS change has reached the big resolvers. |
| [IPv6 readiness](ipv6) | Checks whether the website, mail and name servers work over IPv6. |
| [ASN](asn) | Shows which network announces an IP, and its other ranges. |
| [Magic scan](magic-scan) | One-click overview of a whole domain. |

## Email

| Tool | In one sentence |
| --- | --- |
| [Email check](email-check) | Reviews MX, STARTTLS, SPF, DKIM, DMARC, MTA-STS, TLS-RPT and BIMI. |
| [Mail server check](mail-server) | Tests mail servers on port 25: open relay, TLS, reverse DNS. |
| [Header analyzer](header-analyzer) | Explains how a received message was delivered and authenticated. |
| [DMARC reports](dmarc-reports) | Summarizes DMARC aggregate reports in your browser. |
| [TLS reports](tls-reports) | Summarizes SMTP TLS reports (TLS-RPT) in your browser. |
| [Record builder](record-builder) | Builds SPF, DMARC, MTA-STS, TLS-RPT and BIMI records. |
| [SPF flattener](spf-flattener) | Rewrites SPF as IP ranges to stay under 10 lookups. |

## Web and TLS

| Tool | In one sentence |
| --- | --- |
| [Web check](web-check) | Grades a site's HTTPS, redirects and security headers. |
| [Privacy check](privacy) | Shows trackers, third parties and cookies set before consent. |
| [SSLscan and TLS grade](sslscan) | Tests a server's TLS and grades it like SSL Labs. |
| [Website previews](website-previews) | Safe live views of sites, loaded through the server. |

## Security

| Tool | In one sentence |
| --- | --- |
| [DNS health](dns-health) | Checks name servers for delegation errors, open transfers and open recursion. |
| [Subdomain discovery](subdomains) | Finds subdomains in certificate logs and common names, with takeover checks. |
| [Reputation](reputation) | Asks security services and threat lists whether a site is malicious. |
| [Lookalike domains](lookalike-domains) | Finds registered typo and look-alike domains. |
| [Blocklists](blocklists) | Checks spam and abuse blocklists. |
| [Subdomain takeover](subdomain-takeover) | Finds subdomains pointing to unclaimed cloud resources. |

## Network

| Tool | In one sentence |
| --- | --- |
| [Ping](ping) | Checks whether a host is up, with optional live monitoring. |
| [Traceroute](traceroute) | Shows the route to one or more hosts. |
| [Ping scan](ping-scan) | Pings every address in a list or network. |
| [Port scan](port-scan) | Checks which TCP ports are open on a host. |
| [Bulk port scan](bulk-port-scan) | Checks one port across many addresses. |
| [Nmap](nmap) | Bounded Nmap scans of an approved host. |
| [MAC lookup](mac-lookup) | Identifies the vendor and likely device of a MAC address. |
| [IP calculator](ip-calculator) | Subnet calculator for IPv4 and IPv6. |

## Productivity

| Tool | In one sentence |
| --- | --- |
| [Bulk check](bulk-check) | Checks up to 50 domains at once, with CSV export. |
| [Monitors](monitors) | Scheduled checks with email alerts and DNS change history. |
| [History](history) | View, re-run and compare your recent lookups. |
| [Share links](share-links) | Share a result with anyone for 30 days. |
| [Print and PDF](print) | Print a result or save it as a PDF. |
| [Scan from your browser](bookmarklet) | A bookmark and address-bar search that scan the site you are on. |

## Account and administration

| Page | In one sentence |
| --- | --- |
| [Two-factor login](two-factor) | Adds an authenticator code to your login. |
| [Passkeys and single sign-on](passkeys-and-sso) | Sign in with a passkey or your identity provider. |
| [API tokens](api-tokens) | Use the tools from scripts. |
| [Dashboard](dashboard) | Server status, activity and insights for administrators. |
| [Site files](site-files) | Publish robots.txt, security.txt and humans.txt for this site. |
| [Backup and public limits](backup) | Back up and restore all data; limit and block public use. |

## Who can use what

Each tool can be set by an administrator to **Public**, **Logged-in users** or
**Administrators**. Each page lists its default. Scanning tools (Magic scan, port
scans, ping scan, multi traceroute, Nmap, bulk check) are for administrators by
default and always require a login. See
[Accounts and access](https://github.com/BANAANGA/BNGlookup/blob/main/README.md#accounts-and-access) in the README.
