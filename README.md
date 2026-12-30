# ACME-DNS-NC
Simple helper script for various [Let's Encrypt][1] clients.
Developed for [GetSSL][2] and [ACME.sh][3], tested at Debian and Ubuntu.

## Initial setup
Download or clone the archive and extract it to a new folder.

netcup provides two DNS systems with separate APIs and credentials. Copy the
example config file(s) you need to your home directory and insert your API
credentials. Don't forget to check file permissions! (recommended: 0600)

| DNS system | Config file          | Required credentials                      |
|------------|----------------------|-------------------------------------------|
| CloudDNS   | `~/.nc-clouddns.ini` | API key                                   |
| Legacy DNS | `~/.nc-ccp.ini`      | Customer ID, API password, legacy API key |

With both files in place, the API is selected automatically for each domain.
The legacy API will be shut down by netcup in the future.

Requirements: PHP 5.6 or newer with JSON module. CloudDNS needs the OpenSSL
module, legacy DNS needs the SOAP module.

Note: After removal of the legacy API (expected in 2027/2028), PHP 8.2 or newer
will be required.

Run it for the first time:

```bash
# Add the TXT record _acme-challenge.example.com with value "test":
./scripts/acme-dns-nc "example.com" "test"

# Check your nameserver: (wait some time)
dig TXT "_acme-challenge.example.com" +short

# Delete the TXT record _acme-challenge.example.com:
./scripts/acme-dns-nc --del "example.com"
```

Take a look at the wiki for more examples.

## Bugs? Feedback?
Open a new issue or drop me a line at cs@fnx.li! :-)

Important: This project is **not** affiliated with netcup GmbH!

## Important links...
* [Bugtracker](https://github.com/froonix/acme-dns-nc/issues)
* [Wiki pages](https://github.com/froonix/acme-dns-nc/wiki)
* [netcup Domains (DE)](https://www.netcup.de/bestellen/domainangebote.php?ref=13994)
* [netcup Domains (EN)](https://www.netcup.eu/bestellen/domainangebote.php?ref=13994)
* [netcup API (CloudDNS)](https://www.netcup.com/en/helpcenter/documentation/netcup-api)
* [netcup CCP-DNS-API (legacy)](https://www.netcup-wiki.de/wiki/DNS_API)
* [Let's Encrypt](https://letsencrypt.org/)

[1]: https://letsencrypt.org/docs/client-options/
[2]: https://github.com/srvrco/getssl
[3]: https://github.com/Neilpang/acme.sh
