+++
title = "Lucinda Kindred Art"
date = 2024-03-01
client_type = "visual artist"
site_type = "new"
live_url = "https://lucindakindredart.com"
case_study = false
weight = 30
description = "A portfolio site for artist Lucinda Kindred: one site at lucindakindredart.com, free to host, with her second domain redirecting to it over HTTPS."
+++

Lucinda Kindred's portfolio lives at [lucindakindredart.com](https://lucindakindredart.com). She also owns cindykindredart.com, after the name she goes by, and it sends visitors to the same site, so either address finds the work.

The site went up in 2024. It's a static build hosted free on GitHub Pages, so there's no monthly bill for hosting, and Arts-Link looks after both domains.

In 2026 the second domain's redirect turned out to work only over plain HTTP: browsers that try HTTPS first showed an error. I moved both domains' DNS to Cloudflare and replaced the old forwarding with a permanent redirect that works over HTTPS and keeps the path, so old links still land on the right page.
