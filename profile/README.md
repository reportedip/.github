# reportedIP

**Community-driven IP reputation service, made in Germany.**

[reportedip.com](https://reportedip.com) · [Check an IP address](https://reportedip.com/ip-check/) · [Documentation](https://reportedip.com/docs/) · `1@reportedip.com`

---

reportedIP collects reports of attacking IP addresses from WordPress sites, Linux servers and honeypots, gives each address a score from 0 to 100 and offers the result as a REST API, a blacklist and a DNS zone. Servers are located in Germany and the EU.

## Repositories

| Repository | What it is | License |
|---|---|---|
| [**reportedip-hive**](https://github.com/reportedip/reportedip-hive) | WordPress security plugin with 16 attack sensors, a web application firewall and two-factor login by app, passkey or email (SMS from Pro). Works without an account. | GPL-2.0-or-later |
| [**reportedip-malware-scanner**](https://github.com/reportedip/reportedip-malware-scanner) | Malware scanner for WordPress. Checks files and database on your own server. | GPL-2.0-or-later |
| [**honeypot-server**](https://github.com/reportedip/honeypot-server) | PHP honeypot that emulates WordPress, Drupal and Joomla. 40 analyzers send detections to the reportedIP API. | BSL 1.1 |
| [**reportedip-blacklist**](https://github.com/reportedip/reportedip-blacklist) | Daily snapshot of the community blacklist. New addresses appear 48 hours after their first report, live data comes from the API. | CC BY 4.0 |

More products, including the [Linux agent](https://reportedip.com/products/linux-agent/) and the [DNSBL zone](https://reportedip.com/products/dnsbl-zone/): [reportedip.com/products](https://reportedip.com/products/)

## How it works

1. **Collect:** WordPress sites, servers and honeypots report addresses that attack them, sorted into [63 threat categories](https://reportedip.com/docs/api/threat-categories/).
2. **Score:** The [confidence score](https://reportedip.com/docs/api/confidence-score/) rises with the number of reports, independent reporters, recency and severity. A report counts half as much after 30 days.
3. **Block:** Query the [API](https://reportedip.com/docs/api/), load the [blacklist](https://reportedip.com/docs/blocking/blacklist/) into your firewall, or install [Hive](https://reportedip.com/products/wordpress-plugin/) on your WordPress site.

## Take part

- **Run a honeypot:** the [setup guide](https://reportedip.com/docs/integrations/honeypot-server/) covers installation and the API key.
- **Your address is listed?** Use the [delisting form](https://reportedip.com/docs/support/ip-delisting/) or write to `abuse@reportedip.com`.
- **Use our numbers:** the [threat reports](https://reportedip.com/reports/) are free to cite under CC BY 4.0.

Bug reports and pull requests are welcome in every public repository.

## Who is behind it

[Patrick Schlesinger](https://reportedip.com/patrick-schlesinger/) ([LinkedIn](https://www.linkedin.com/in/contex/)) develops reportedIP with his agency [CMS ADMINS](https://www.cms-admins.de/) in Munich.
