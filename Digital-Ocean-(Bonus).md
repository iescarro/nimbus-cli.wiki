# 🌩️ Configuring Nimbus-CLI with DigitalOcean DNS

If you’ve purchased your domain from Namecheap and you want to use DigitalOcean’s DNS for your Nimbus-CLI deployments, follow these simple steps.

## 🪄 Step 1: Get DigitalOcean’s Custom Nameservers

Log in to your DigitalOcean dashboard

Go to Networking → Domains, and you’ll see the list of nameservers DigitalOcean uses:

```
ns1.digitalocean.com
ns2.digitalocean.com
ns3.digitalocean.com
```

## 🌐 Step 2: Configure Custom DNS on Namecheap

* Go to your Namecheap Domain List
* Click Manage next to your domain.
* Under the Nameservers section, select Custom DNS.
* Enter the three DigitalOcean nameservers:

```
ns1.digitalocean.com
ns2.digitalocean.com
ns3.digitalocean.com
```

* Click Save ✅

## ⏳ Step 3: Wait for DNS Propagation

Propagation may take anywhere between 30 minutes to 24 hours depending on your domain registrar and ISP.
You can check propagation status using tools like whatsmydns.net

## 🚀 Step 4: Done!

Once the propagation is complete, your domain is now managed by DigitalOcean DNS.

Nimbus-CLI can now automatically configure records for your app deployments.

## 🖼️ Example

Here’s an example of the Custom DNS configuration in Namecheap:

<img width="655" height="211" alt="Namecheap Custom DNS Example" src="https://github.com/user-attachments/assets/c13e8890-fb4e-4c92-b491-4b0a4aaa5506" />