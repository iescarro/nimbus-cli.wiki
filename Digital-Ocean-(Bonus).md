# 🌩️ Configure Domain using DigitalOcean DNS

## 🪩 Step 1 — Add Your Domain

* Go to DigitalOcean → Networking → Domains
* Click Add Domain and enter your domain name:

```
yourdomain.com
```

* Select your Droplet (if available) so DigitalOcean can auto-assign the IP.
* Click Add Domain

## ⚙️ Step 2 — Create DNS Records

In the domain’s DNS settings, add the following:

| Type | Hostname | Value (your Droplet IP) | TTL |
|------|----------|-------------------------|-----|
| A | @ | your_droplet_ip | 3600 |
| A | www | your_droplet_ip | 3600 |

This points both `yourdomain.com` and `www.yourdomain.com` to your server.

## 🌐 Step 3 — Update Nameservers in Namecheap

* Go to your Namecheap Domain List → Manage → Nameservers
* Select Custom DNS and enter:

```
ns1.digitalocean.com
ns2.digitalocean.com
ns3.digitalocean.com
```

<img width="655" height="211" alt="Namecheap Custom DNS Example" src="https://github.com/user-attachments/assets/c13e8890-fb4e-4c92-b491-4b0a4aaa5506" />

* Click Save

## ⏳ Step 4 — Wait for Propagation

Propagation may take from 30 minutes up to 24 hours.

You can check status at https://www.whatsmydns.net

## ✅ Step 5 — Verify

Once DNS propagation is complete, visiting

```
http://yourdomain.com
```

should load your site from the Droplet.

You can also verify from your terminal:

```
dig yourdomain.com +short
```

It should return your Droplet IP.

## 🔒 (Optional) Add SSL with Certbot

If you’re using Apache:

```
sudo certbot --apache -d yourdomain.com -d www.yourdomain.com
```

This automatically installs HTTPS and redirects all traffic securely.

## 🧠 Quick Notes

Make sure Apache has the correct ServerName and ServerAlias:

```
ServerName yourdomain.com
ServerAlias www.yourdomain.com
```

Test your Apache config:

```
sudo apache2ctl configtest
```

Look for Syntax OK

Site enablement 

```
sudo a2ensite yourdomain.conf && sudo a2ensite yourdomain.com-le-ssl.conf
```

Reload Apache after every change:

```
sudo systemctl reload apache2
```
