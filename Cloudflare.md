Cloudflare provides a web proxy offering caching and a firewall.

* Website: https://www.cloudflare.com/

## Instructions

* Add site but **DO NOT** change DNS servers until SSL certificate is created (under Crypto) which can take 24 hours on free account!
* Set up DNS entries
* In DNS
  * Enable DNSSEC
* In Crypto
  * For SSL select full
  * Always use HTTPS turn on
* In Page Rules
  * Create new page rule
    * url = `example.com/*`
    * setting = Forwarding URL
    * status code = 301
    * destination url = `https://www.example.com/$1`