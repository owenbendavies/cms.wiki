Cloudflare provides a web proxy offering caching and a firewall.

1. Go to https://www.cloudflare.com/
1. Add site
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