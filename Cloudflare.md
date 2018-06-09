Cloudflare provides a web proxy offering caching and a firewall.

* Website: https://www.cloudflare.com/

## Instructions

1. Add site
1. Set up DNS entries
1. In Dashboard, advanced, pause the website until SSL certificate is created (under Crypto) which can take 24 hours on free account
1. In DNS
    1. Enable DNSSEC
1. In Crypto
    1. For SSL select full
    1. Always use HTTPS turn on
    1. Enable HSTS
        1. Enable HSTS = On
        1. Max Age Header = 12 months
        1. Apply HSTS policy to subdomains  = On
        1. Preload = On
        1. No-Sniff Header = On
1. In Page Rules
    1. Create new page rule
    1. url = `example.com/*`
    1. setting = Forwarding URL
    1. status code = 301
    1. destination url = `https://www.example.com/$1`