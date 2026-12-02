---
title: Connect your website
description: How EEATClean reads your website, the user agent and IP addresses to allow in Cloudflare, Sucuri, Wordfence or your host, and what each connection message means.
---

# Connect your website

EEATClean reads your public pages, like a visitor would. Most websites work at once. Some security settings, however, block automated readers. This page explains how EEATClean reads your site, how to let it in, and what each message means.

## How EEATClean finds your articles

EEATClean looks for your articles in this order:

1. **WordPress**: the public listing of your posts, when your site runs on WordPress.
2. **Your sitemap**: the `Sitemap:` lines of your `robots.txt`, then the usual addresses: `/wp-sitemap.xml`, `/sitemap_index.xml` and `/sitemap.xml`.

If the WordPress listing fails or is slow to answer, EEATClean switches to your sitemap automatically. You don't need to do anything.

Then, for each analysis, it opens the article page and reads its main text. It leaves out menus, sidebars, comments and footers.

## Who reads your website

EEATClean uses this identity:

| What | Value |
| --- | --- |
| Name (user agent) | `Mozilla/5.0 (compatible; EEATClean/1.0; editorial content audit)` |
| Short name, used when a host refuses the first one | `EEATClean/1.0 (+https://eeatclean.com)` |
| IP address (IPv4) | `144.126.155.22` |
| IP address (IPv6) | `2605:a140:2321:1447::1` |

EEATClean only reads. It never posts a form, logs in, leaves a comment or changes anything on your website.

## Allow EEATClean in your firewall

Firewalls and security plugins sometimes refuse unknown readers. When EEATClean recognizes the protection that answered, it names it in the message.

To fix it, allow the IP addresses above in your protection. Keep your protection turned on: you only add an exception for EEATClean.

### Cloudflare

1. In your Cloudflare dashboard, open **Security**, then **WAF**, then **Tools**.
2. Under **IP Access Rules**, enter `144.126.155.22`, choose **Allow** and apply it to your website.
3. Do the same for `2605:a140:2321:1447::1`.

Cloudflare explains these rules in its [IP Access rules guide](https://developers.cloudflare.com/waf/tools/ip-access-rules/).

### Sucuri

Add the two addresses to the allowlist of your Sucuri website firewall. See the [Sucuri documentation](https://docs.sucuri.net/).

### Wordfence

In WordPress, open **Wordfence**, then **Firewall**, then **All Firewall Options**. Add the two addresses to **Allowlisted IP addresses that bypass all rules**, then save. See the [Wordfence help center](https://www.wordfence.com/help/).

### SiteGround and other hosts

Some hosts filter automated readers on their own servers. You can't change this filter yourself: their support adds the exception.

On SiteGround, the filter often answers automated readers with an error such as **502 Bad Gateway**, while your site opens normally for visitors. EEATClean then retries on its own with its short name, which SiteGround usually accepts. If every page still fails, EEATClean shows **SiteGround is probably blocking our reader**.

1. Open the SiteGround Client Area and contact support, by chat or ticket.
2. Ask them to allow EEATClean on your website. In EEATClean, **Copy the message for SiteGround support** gives you a ready-to-send request with the addresses above.
3. Once they confirm, go back to EEATClean and click **I've done it, check again**.

For other hosts, send the same request to their support. See also the [SiteGround knowledge base](https://www.siteground.com/kb/).

### Another protection

Send the table above to your webmaster or your host, and ask them to allow these addresses.

Once it's done, go back to EEATClean and click **Check again**.

## robots.txt

EEATClean reads your website because you asked for its analysis. It isn't a crawler exploring the web. For this reason, the crawling rules of your `robots.txt` don't apply to it.

EEATClean still reads the `Sitemap:` lines of the file to find your articles. Real protections, such as a firewall, a challenge page or a login, still stop it.

## Connection messages

| Message | What it means | What to do |
| --- | --- | --- |
| We could not find your articles | No sitemap or WordPress listing was found. | Enter the address of your sitemap, usually `yoursite.com/sitemap.xml`. |
| Article access needs checking | A protection answered instead of your articles. | Allow EEATClean as described above, then check again. |
| Your articles require a login | Your articles are behind a login. | EEATClean analyzes public pages only. |
| This address leads somewhere else | The address redirects to another website, or keeps redirecting. | Enter the final address of your website. |
| This address cannot be checked | The address isn't a public HTTPS website. | Enter the public HTTPS address of your website. |
| Your website is limiting requests | Your server asked EEATClean to slow down. | Wait a few minutes, then try again. During an import, EEATClean retries on its own. |
| We could not connect to your website | Your server didn't answer. | Check the address. If your site opens normally for you, contact us. |
| Your website's security certificate is not valid | The HTTPS certificate doesn't match your address, or has expired. Browsers warn your visitors too. | Ask your host to install a valid SSL certificate, such as a free Let's Encrypt one. **Copy the message for my host** gives you a ready-to-send request. |
| SiteGround is probably blocking our reader | SiteGround answered EEATClean with an error (502 or 504) on every page. | Ask SiteGround support to allow EEATClean, as described [above](#siteground-and-other-hosts). |
| Your website answered with an error | Your server returned an error (5xx) on your home page. | Often temporary. Try again in a few minutes. If visitors see the error too, contact your host. |
| We could not read this sitemap | The sitemap address you entered lists no article. | Open it in your browser to check it, or try another sitemap, such as `/sitemap_index.xml` or `/wp-sitemap.xml`. |

!!! note "Not ready now?"
    When your site can't be read yet, you can ask EEATClean to check it once a day for 7 days and to email you when access works.

If nothing here helps, email [contact@eeatclean.com](mailto:contact@eeatclean.com) with the address of your website. We'll look at the cause with you.
