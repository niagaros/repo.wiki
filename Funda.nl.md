# Funda testing report

This report presents the results of the testing process conducted for Funda. The objective of these tests is to evaluate the security of the website. 
The testing process includes various methods where we will be focussing on the OWASP TOP10. Any defects or weaknesses identified during testing will be reported on this page. The findings outlined in this report will help guide future improvements and optimizations.


Writer: Robin van Dijk

Date: [23-9-2024]

Version:[0.1]
## Process
- [Tools](#tools)
- [Testing](#testing)
- [Findings](#Findings)

# Tools
[ToolsDetails](https://github.com/niagaros/repo/wiki/Testing%E2%80%90Template)

Tools used for testing:
Burpsuite
Dirbuster



# Testing

## Possible weakpoints:

### Cross-Site Inclusion
Exploitation: Since the schema does not prevent including external URLs (outside the domain or subdomain of the main website), an attacker could exploit this by including URLs from other websites within the sitemap.

Impact:\
Crawl Diversion: This could confuse search engines, leading to a diversion of crawl resources to other websites, causing inefficient crawling and delayed indexing of the intended content.\
Potential Backlink Abuse: It could also be exploited to create backlinks to malicious or unrelated external sites in an attempt to boost SEO for those sites or to spread phishing/malware links.

# Findings

### Robots.txt
This file instructs search engine crawlers (bots) on which parts of the site should or should not be indexed.\
![image](https://github.com/user-attachments/assets/95c313bd-a5dd-4760-877c-2f4c71f1b652)

### Sitemap

The <url> element contains information about a specific URL that should be crawled. It's defined as a complex type (tUrl), which consists of a sequence of sub-elements:\
loc (Location): The full URL of the page.\
lastmod (Last Modified Date): The last time the page was updated.\
changefreq (Change Frequency): How often the page’s content is expected to change (e.g., daily, monthly).\
priority: The priority of the page relative to other pages on the site (between 0.0 and 1.0).

### Security Applications
Akamai EdgeSuite (CDN) Block
Akamai's infrastructure often includes automated security measures that can block traffic for various reasons, such as:

Suspicious activity: If the system detects unusual patterns, high request rates, or potential malicious behavior (even if it's unintentional), it might block the request.\
Geolocation restrictions: The website could be restricted based on your IP address location, meaning certain regions or countries are blocked.\
IP Blacklisting: Your IP address might be part of a blocklist, either because of prior suspicious activity or part of a general restriction.\
User-agent Blocking: The browser or application you're using may have a blocked user-agent string.


AWS:\
status.funda.nl is using AWS Elastic Load Balancer (ELB), pointing to aws-elb-002-1424903907.eu-west-1.elb.amazonaws.com. This means part of the infrastructure, like their status page, is hosted on AWS.

Cloudflare:\
Some subdomains (e.g., cf.funda.nl, transform-image.cf.funda.nl, video.cf.funda.nl) are using Cloudflare (2606:4700:3035::ac43:c098, 104.21.36.111).


### Encryption
[Subject Public Key Info:](https://crt.sh/?spkisha256=c2759f6f2be362ca8c92e9f55ff9adc45c66e6d2b6308019bfe3ecffafa68042)
            Public Key Algorithm: rsaEncryption
                RSA Public-Key: (4096 bit)

### Providers

brand.funda.nl points to Frontify.
jobs.funda.nl uses Recruitee for their job listings.
